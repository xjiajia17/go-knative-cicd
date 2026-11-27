# Prometheus 知识文档

基于本项目集群（minikube + kube-prometheus-stack）实测整理，所有结论均有对应验证命令。

---

## 一、监控栈总览

### 1.1 Helm Release

```bash
helm list -n monitoring
# NAME  NAMESPACE   REVISION  STATUS    CHART                          APP VERSION
# kps   monitoring  2         deployed  kube-prometheus-stack-93.4.0   v0.95.2
```

| 项 | 值 |
|---|---|
| chart | `kube-prometheus-stack-93.4.0` |
| 仓库 | `prometheus-community`（官方）https://prometheus-community.github.io/helm-charts |
| 源码 | https://github.com/prometheus-community/helm-charts |
| 上游 | https://github.com/prometheus-operator/kube-prometheus |
| License | Apache-2.0 |
| 实际 Prometheus 版本 | v3.16.0 |

**这是官方 chart**，不是第三方魔改版。

### 1.2 实际运行的 Pod（monitoring 命名空间）

| Pod | 类型 | 作用 |
|---|---|---|
| `kps-kube-prometheus-stack-operator` | Deployment | 监控栈大脑，watch CRD → 生成抓取配置 |
| `prometheus-kps-kube-prometheus-stack-prometheus-0` | StatefulSet | 抓取引擎 + 时序数据库 |
| `kps-kube-state-metrics` | Deployment | K8s 对象状态转指标 |
| `kps-prometheus-node-exporter` | DaemonSet | 节点 OS 级指标 |
| `kps-grafana` | Deployment（3 容器） | 可视化；含 `download-dashboards` sidecar 自动加载看板 |

### 1.3 核心 CRD（chart 安装时创建，共 10 个）

| CRD | 作用 | 本项目是否使用 |
|---|---|---|
| `prometheuses.monitoring.coreos.com` | 定义 Prometheus 实例 | ✅ |
| `servicemonitors.monitoring.coreos.com` | 声明抓哪些 Service | ✅ 8 个（系统级） |
| `podmonitors.monitoring.coreos.com` | 声明抓哪些 Pod | ✅ 1 个（go-demo） |
| `prometheusrules.monitoring.coreos.com` | 告警规则 | ⚪ 未定义 |
| `alertmanagers.monitoring.coreos.com` | AlertManager 实例 | ⚪ 未部署 |
| `alertmanagerconfigs.monitoring.coreos.com` | 告警路由 | ⚪ 未定义 |
| `probes` / `scrapeconfigs` / `prometheusagents` / `thanosrulers` | 高级能力 | ❌ 未用 |

---

## 二、四个核心概念

### 2.1 Pull 模型（不是 Push）

Prometheus **主动** HTTP GET 目标端的 `/metrics`。

```
Pull（Prometheus）:  Prometheus ──GET /metrics──→ 应用
Push（StatsD/OTel）: 应用 ──推──→ Collector ──→ 存储
```

| | Pull | Push |
|---|---|---|
| 目标发现 | 服务发现自动 | 需应用配置 |
| 存活判断 | 天然知道（抓不到就 down） | 不知道 |
| 短生命周期任务 | 不友好 | 友好 |

本项目使用 Pull：Prometheus 每 15s 抓一次 `http://<pod-ip>:8080/metrics`。

### 2.2 四种指标类型

| 类型 | 特性 | 本项目例子 |
|---|---|---|
| Counter | 只增不减 | `demo_http_requests_total` |
| Gauge | 可增可减 / 瞬时值 | `demo_build_info`（恒为 1，信息在标签） |
| Histogram | 服务端算分桶，可算 P50/P95/P99 | `demo_http_request_duration_seconds` |
| Summary | 客户端算分位 | 未使用 |

对应源码 [internal/metrics/metrics.go](../internal/metrics/metrics.go)：

```go
RequestsTotal = promauto.NewCounterVec(prometheus.CounterOpts{
    Name: "demo_http_requests_total",
}, []string{"method", "path", "status"})

RequestDuration = promauto.NewHistogramVec(prometheus.HistogramOpts{
    Name:    "demo_http_request_duration_seconds",
    Buckets: []float64{0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5},
}, []string{"method", "path"})

BuildInfo = promauto.NewGaugeVec(prometheus.GaugeOpts{
    Name: "demo_build_info",
}, []string{"version", "commit"})
```

### 2.3 数据模型与标签基数

```
demo_http_requests_total{method="GET", path="/", status="200", pod="go-demo-00009-..."}
       ↑ 指标名                          ↑ 标签（维度）
```

**每个唯一标签组合 = 一条独立时间序列**。标签基数（cardinality）越大，存储和查询越慢。

项目里的防护（[metrics.go](../internal/metrics/metrics.go)）：

- `knownPaths` 白名单：`path` 只允许 `/`、`/healthz`，其余归到 `other`
- `skippedPaths`：`/metrics` 和 `/healthz` 不计数，避免 Prometheus 抓取淹没业务数据

### 2.4 服务发现：ServiceMonitor vs PodMonitor

| | ServiceMonitor | PodMonitor |
|---|---|---|
| selector 匹配对象 | **Service 的标签** | **Pod 的标签** |
| 抓取地址 | Service 的 Endpoints | Pod IP 直连 |
| 中间是否需要 Service | 需要 | 不需要 |
| 适用场景 | Service 名稳定 | Pod 名频繁变化（如 Knative） |

---

## 三、完整调谐链路（6 个阶段）

### 阶段 0：Helm 安装

chart 一次性创建：10 个 CRD + operator + Prometheus CR + Grafana + kube-state-metrics + node-exporter。

**Prometheus CR 是 Helm 直接创建的，不是 operator 创建的**：

```bash
kubectl get prometheus kps-kube-prometheus-stack-prometheus -n monitoring \
  -o jsonpath='{.metadata.annotations.meta\.helm\.sh/release-name}'
# 输出：kps
```

### 阶段 1：Operator 调谐 Prometheus CR → StatefulSet

| 资源 | 名字 | 创建者 |
|---|---|---|
| StatefulSet | `prometheus-kps-...-prometheus` | operator |
| Pod | `prometheus-kps-...-prometheus-0` | StatefulSet |
| Service（headless） | `prometheus-operated` | operator |

```bash
kubectl get statefulset -n monitoring
```

### 阶段 2：ServiceMonitor / PodMonitor → 生成抓取配置

**Monitor 本身不会变成 Pod**，它的作用是触发 operator 重新编译配置。

operator 把所有 Monitor 编译成**一个 Secret**：

```bash
kubectl get secret prometheus-kps-kube-prometheus-stack-prometheus -n monitoring
# key: prometheus.yaml.gz（gzip 压缩）
```

解码查看：

```bash
kubectl get secret prometheus-kps-kube-prometheus-stack-prometheus -n monitoring \
  -o jsonpath='{.data.prometheus\.yaml\.gz}' | base64 -d | gunzip
```

实测共 **11 个 scrape_configs**。以 go-demo 为例，PodMonitor 被翻译成：

```yaml
job_name: podMonitor/demo/go-demo/0      # 命名规则：podMonitor/<ns>/<name>/<idx>
metrics_path: /metrics
kubernetes_sd_configs:
- role: pod
  namespaces: {names: [demo]}
relabel_configs:
- action: keep
  source_labels: [__meta_kubernetes_pod_label_serving_knative_dev_service]
  regex: (go-demo);true                  # ← PodMonitor 的 selector
- action: keep
  source_labels: [__meta_kubernetes_pod_container_port_name]
  regex: user-port                       # ← PodMonitor 的 port 字段
```

ServiceMonitor 的命名规则是 `serviceMonitor/<ns>/<name>/<idx>`。

### 阶段 3：配置挂载 → 热加载

```bash
kubectl get statefulset prometheus-kps-kube-prometheus-stack-prometheus -n monitoring \
  -o jsonpath='{range .spec.template.spec.volumes[*]}{.name}{" → secret="}{.secret.secretName}{"\n"}{end}'
# config → secret=prometheus-kps-kube-prometheus-stack-prometheus
```

Secret 更新 → kubelet 同步 → Prometheus 检测文件变化 → **自动 reload，无需重启**。

```bash
kubectl logs prometheus-kps-...-prometheus-0 -n monitoring -c prometheus | grep -i reload
```

### 阶段 4：抓取与验证

```bash
kubectl port-forward -n monitoring svc/kps-kube-prometheus-stack-prometheus 9090:9090
```

```bash
# 看 target 是否 up
curl -s localhost:9090/api/v1/targets | python3 -c "
import json,sys
for t in json.load(sys.stdin)['data']['activeTargets']:
    if t['labels'].get('job')=='podMonitor/demo/go-demo/0':
        print(t['scrapeUrl'], t['health'], t['lastScrape'])"
# http://10.244.0.29:8080/metrics up ...

# 查指标值
curl -s "localhost:9090/api/v1/query?query=demo_http_requests_total"
# {"metric":{"method":"GET","path":"/","status":"200"},"value":[...,"1"]}

curl -s "localhost:9090/api/v1/query?query=demo_build_info"
# version=v0.1.0 commit=225b24e = 1
```

抓取走的是 **Pod IP 直连**，不经过 Service。

### 阶段 5：Grafana 展示

Grafana 不直接读 Pod，只调 Prometheus HTTP API。

```bash
# 数据源（chart 自动配置）
kubectl get configmap -n monitoring kps-grafana-datasources -o yaml | grep url
# url: http://prometheus-operated:9090

# dashboard 自动加载：sidecar 扫描带 grafana_dashboard=1 标签的 ConfigMap
kubectl get configmap -n monitoring -l grafana_dashboard=1
# go-demo-dashboard  ← 项目里的 [grafana-dashboard.yaml](../deploy/grafana-dashboard.yaml)

# 确认 sidecar 存在（grafana pod 有 3 个容器）
kubectl get pod -n monitoring -l app.kubernetes.io/name=grafana \
  -o jsonpath='{.items[0].spec.containers[*].name}'
# grafana download-dashboards sidecar
```

访问：

```bash
kubectl port-forward -n monitoring svc/kps-grafana 3000:80
# http://localhost:3000，搜索 "Go Demo / CI-CD"
```

### 链路图

```
helm install kps
  ├─→ 10 个 CRD
  ├─→ operator Deployment
  ├─→ Prometheus CR（owner = Helm）
  └─→ Grafana / kube-state-metrics / node-exporter

kubectl apply podmonitor.yaml
  ↓
operator watch 到 PodMonitor
  ↓
更新 Secret prometheus.yaml.gz
  ↓ kubelet 同步挂载
Prometheus 热加载
  ↓ kubernetes_sd_configs 发现 Pod + relabel 过滤
HTTP GET http://<pod-ip>:8080/metrics（15s）
  ↓ 写入 TSDB
Grafana sidecar 加载 dashboard ConfigMap
  ↓ 查询 prometheus-operated:9090
浏览器出图
```

---

## 四、ServiceMonitor 的三层解析（以 coredns 为例）

初学者最容易困惑：ServiceMonitor 的 selector 看起来"和 Pod 标签对不上"。

```
ServiceMonitor.spec.selector.matchLabels
  = {app: kube-prometheus-stack-coredns, release: kps}
       ↓ 选中的不是 Pod，是 Service
Service: kps-kube-prometheus-stack-coredns（chart 自建的"影子 Service"）
  labels: {app: kube-prometheus-stack-coredns, release: kps}
  ports:  http-metrics → 9153
       ↓ 这个 Service 的 selector 才指向真实 Pod
Service.spec.selector = {k8s-app: kube-dns}
       ↓
Pod: coredns-558f5766d5-5zrlw  labels: {k8s-app: kube-dns}
       ↓ Endpoints 解析
10.244.0.4:9153
```

验证命令：

```bash
# 1. ServiceMonitor 选 Service 的标签
kubectl get servicemonitor kps-kube-prometheus-stack-coredns -n monitoring \
  -o jsonpath='{.spec.selector.matchLabels}'

# 2. 影子 Service 的 selector（指向 Pod）
kubectl get svc kps-kube-prometheus-stack-coredns -n kube-system \
  -o jsonpath='{.spec.selector}'

# 3. 真实 Pod 标签
kubectl get pods -n kube-system -l k8s-app=kube-dns \
  -o jsonpath='{.items[0].metadata.labels}'

# 4. 最终抓取地址
kubectl get endpoints kps-kube-prometheus-stack-coredns -n kube-system
```

**为什么要影子 Service？** coredns 属于 kube-system 系统组件，chart 不该改它的 Service。于是自建一个标签可控的 Service，再让它指向同一批 Pod，这样 ServiceMonitor 可以精确匹配而不污染系统资源。

---

## 五、chart 是静态假设，不是动态发现

常见误解："chart 怎么知道我有 coredns？"

真相：**它不知道，是模板写死的**。

| 证据 | 说明 |
|---|---|
| ServiceMonitor 的 `ownerReferences` 为空 | 不是动态生成的，是 helm 模板直接 apply |
| 影子 Service 的 selector 写死 `k8s-app: kube-dns` | chart 作者基于标准集群约定硬编码 |
| etcd/scheduler/controller-manager **存在于集群但默认没有 ServiceMonitor** | 如果 chart 能发现，就不会漏掉它们 |

"创建"发生在安装时（静态模板），"匹配"发生在运行时（K8s Service 实时解析 Endpoints）。两件事分开，所以看起来像"它知道"。

假设不成立时（比如集群没有 coredns）：Endpoints 为空 → target 显示 down → **不报错**。

---

## 六、本项目未部署 / 未抓取的 target

### 6.1 被 values 主动关闭

```bash
helm get values kps -n monitoring
```

| 组件 | chart 默认 | 实际设置 | 结果 |
|---|---|---|---|
| alertmanager | true | **false** | 未部署 |
| kubeEtcd | true | **false** | 无 ServiceMonitor |
| kubeScheduler | true | **false** | 无 ServiceMonitor |
| kubeControllerManager | true | **false** | 无 ServiceMonitor |
| kubeProxy | true | **false** | 无 ServiceMonitor |
| thanosRuler | false | false | 未部署（默认就关） |
| kubeDns | false | 未设 | 默认关闭（已被 coreDns 取代） |
| prometheusOperator.admissionWebhooks | true | **false** | 有 operator，无 webhook |

### 6.2 组件存在但抓不到（minikube 特有）

```bash
kubectl get pods -n kube-system | grep -E "etcd|scheduler|controller-manager|proxy"
# etcd-minikube / kube-controller-manager-minikube / kube-scheduler-minikube / kube-proxy-xxx 都在跑
```

但它们只绑 loopback：

| 组件 | 实际监听参数 |
|---|---|
| etcd | `--listen-client-urls=https://127.0.0.1:2379`<br>`--listen-metrics-urls=http://127.0.0.1:2381` |
| kube-scheduler | `--bind-address=127.0.0.1` |
| kube-controller-manager | `--bind-address=127.0.0.1` |

Prometheus 跑在 Pod 里，抓不到节点 loopback 上的端口。**所以关闭这四项是正确决策**。另外 etcd 端口是 2381 而非 chart 默认的 2379，开了也对不上。

### 6.3 配置里有 job 但当前 0 target（动态、正常）

```bash
# 各 job 的 target 统计
curl -s localhost:9090/api/v1/targets | python3 -c "
import json,sys,collections
d=json.load(sys.stdin)['data']
act=collections.defaultdict(list)
for t in d.get('activeTargets',[]): act[t['labels'].get('job','?')].append(t['health'])
for j,v in sorted(act.items()): print(f'{j:<50} {len(v)} targets')"
```

实测：apiserver、coredns、kubelet(3)、prometheus(2)、kube-state-metrics、node-exporter、grafana 均 up；`podMonitor/demo/go-demo/0` 在缩零时消失。

go-demo 被 KPA 缩到 0 → Pod 不存在 → 服务发现列不出 target。发请求即可恢复：

```bash
kubectl exec deploy/ct -- curl -s -o /dev/null http://go-demo.demo.svc.cluster.local
```

### 6.4 droppedTargets 是什么

实测 `droppedTargets=115`，是被 relabel 过滤掉的目标（没有 `user-port` 端口的 Pod、非目标 Endpoints 等）。**属正常现象，说明 relabel 在工作**，不是错误。

---

## 七、常见坑

| 坑 | 现象 | 原因 / 解法 |
|---|---|---|
| 缩零断档 | Grafana 曲线有缺口 | go-demo 无 Pod 可抓，正常 |
| 端口名不匹配 | target down | PodMonitor 的 `port` 必须是 Pod 真实端口名；Knative 会把 `http1` 重命名为 `user-port` |
| 控制面抓不到 | etcd/scheduler down | minikube 绑 127.0.0.1，需改 bind-address 才能抓 |
| 标签基数爆炸 | 内存/查询变慢 | `path` 等标签必须白名单化 |
| `/metrics` 污染业务指标 | QPS 虚高 | 在中间件里跳过 `/metrics` 与 `/healthz` |
| ServiceMonitor 选不中 | target 0 个 | 它选的是 **Service** 标签，不是 Pod 标签 |
| 改 Monitor 不生效 | 配置未更新 | 检查 operator 是否正常、Secret 是否更新 |

---

## 八、命令速查

| 目的 | 命令 |
|---|---|
| chart 装了什么 | `helm list -A` / `helm get values kps -n monitoring` |
| 有哪些 Monitor | `kubectl get servicemonitor,podmonitor -A` |
| operator 生成的配置 | `kubectl get secret prometheus-kps-...-prometheus -n monitoring -o jsonpath='{.data.prometheus\.yaml\.gz}' \| base64 -d \| gunzip` |
| Prometheus CR 谁建的 | `kubectl get prometheus -n monitoring -o jsonpath='{.metadata.annotations}'` |
| target 状态 | `curl -s localhost:9090/api/v1/targets` |
| 跑 PromQL | `curl -s "localhost:9090/api/v1/query?query=<expr>"` |
| 已加载的看板 | `kubectl get cm -n monitoring -l grafana_dashboard=1` |
| Grafana UI | `kubectl port-forward -n monitoring svc/kps-grafana 3000:80` |

### 常用 PromQL

```promql
# QPS
sum(rate(demo_http_requests_total[1m])) by (path)

# 错误率
sum(rate(demo_http_requests_total{status=~"5.."}[5m]))
  / sum(rate(demo_http_requests_total[5m]))

# P95 延迟
histogram_quantile(0.95,
  sum(rate(demo_http_request_duration_seconds_bucket[5m])) by (le))

# 当前运行版本
demo_build_info
```

---

## 九、五个关键认知

1. **PodMonitor / ServiceMonitor 不抓数据**，它们只是给 operator 的输入，被编译进 `prometheus.yaml`
2. **Prometheus CR 由 Helm 创建**，operator 创建的是 StatefulSet（运行实例），两者不是一回事
3. **PodMonitor 抓 Pod IP 直连**，ServiceMonitor 经 Service Endpoints —— 这是两者本质区别
4. **改 Monitor 是热加载**，不重启 Prometheus
5. **Grafana 不读 Pod**，只调 Prometheus 的 HTTP API；看板通过 ConfigMap 标签 + sidecar 自动加载
