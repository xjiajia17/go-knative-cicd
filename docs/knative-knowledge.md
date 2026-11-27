# Knative 知识文档

基于本项目集群（minikube + Istio）整理的 Knative Serving 核心知识。

---

## 一、GitHub Actions 触发机制

### 触发条件（`.github/workflows/release.yaml`）

```yaml
on:
  push:
    branches: [main]
    paths-ignore:
      - "deploy/kustomization.yaml"
      - "**.md"
  workflow_dispatch:
```

- **自动触发**：代码推送到 `main` 分支
- **手动触发**：GitHub UI 点击 "Run workflow"
- **不触发**：修改 `deploy/kustomization.yaml` 或 `.md` 文件

### 防无限循环设计

Workflow 的 `bump-tag` job 会修改 `kustomization.yaml` 并推回 main，通过两道保险防止循环触发：

1. `paths-ignore` 忽略 `deploy/kustomization.yaml` 的变更
2. `GITHUB_TOKEN` 推送代码时 GitHub 默认不触发新 workflow

### 完整发布流程

```
代码推送到 main
    → GitHub Actions 触发
        → build-push: 编译 + 推送镜像到华为云 SWR
            → bump-tag: sed 修改 kustomization.yaml 的 newTag
                → github-actions[bot] 提交并推送回 main
                    → Argo CD 轮询检测到差异 → 自动同步到集群
```

### kustomization.yaml 的修改者

由 workflow 自身的 `bump-tag` job 修改，提交者是 `github-actions[bot]`：

```bash
sed -i "s|newTag: .*|newTag: v0.1.0-abc1234|" deploy/kustomization.yaml
git commit -am "chore(release): v0.1.0-abc1234"
git push
```

---

## 二、Knative 组件架构（对比 K8s）

### 集群实际 Pod（`knative-serving` 命名空间）

| Pod | 副本数 | 层级 |
|---|---|---|
| controller | 1 | 控制面 |
| autoscaler | 1 | 控制面 |
| activator | 1 | 控制面 |
| webhook | 1 | 控制面 |
| net-istio-controller | 1 | 网络层 |
| net-istio-webhook | 1 | 网络层 |

### 控制面（类比 K8s Master）

| Knative 组件 | 类比 K8s 组件 | 作用 |
|---|---|---|
| **controller** | kube-controller-manager | 核心大脑。监听 CRD（Service/Route/Revision），自动创建底层 Deployment、Service、Ingress 等原生资源 |
| **webhook** | Admission 插件 | 准入控制器。资源写入 etcd 前做校验和默认值注入 |
| **autoscaler (KPA)** | HPA | Knative 特有弹性伸缩器。基于并发请求数（非 CPU）决定副本数，支持缩容到 0 |
| **activator** | 无直接对应 | 冷启动缓冲。Pod 数为 0 时接收请求，触发扩容，缓存请求等新 Pod 就绪后转发 |

### 网络层（类比 K8s Node 上的 kube-proxy）

| Knative 组件 | 类比 K8s 组件 | 作用 |
|---|---|---|
| **net-istio-controller** | Ingress Controller | 把 Knative 路由规则翻译成 Istio VirtualService/Gateway |
| **net-istio-webhook** | 同上（准入侧） | 校验 Knative 生成的路由配置 |
| **queue-proxy** | 无（sidecar 注入） | 每个业务 Pod 里的 sidecar 容器：收集并发指标、限流、优雅关闭、健康检查 |

### 请求链路

```
用户请求 → Istio Gateway → VirtualService → activator（如果缩零）
                                                ↓
                                          queue-proxy → 业务容器
```

---

## 三、Activator 缩零处理机制

### 核心行为：hold 请求，不报错

副本为 0 时，Activator 收到请求的处理流程：

1. **保持 TCP 连接**（不返回任何内容）
2. **向 autoscaler 上报**"有请求等待"，触发扩容
3. **轮询新 Pod** 的 queue-proxy health check
4. **Pod 就绪后转发**缓存的请求，原样返回响应

### 各阶段客户端感知

| 阶段 | Activator 行为 | 客户端感知 |
|---|---|---|
| 收到请求 | 挂起连接，不响应 | 请求在"转圈"，无错误 |
| 通知 autoscaler | 发送扩容信号 | 无 |
| 等待 Pod 就绪 | 轮询 health check | 延迟增加（冷启动） |
| Pod 就绪 | 转发请求 | 收到正常 HTTP 响应 |
| 超时（默认 300s） | Pod 一直没起来 | 返回 **503 Service Unavailable** |

### 为什么客户端不会看到错误

Istio VirtualService 在副本为 0 时把流量路由到 **activator 的 K8s Service**（而非空后端列表）。Activator 本质是一个**透明反向代理**：

```go
func (a *Activator) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    // 1. 报告：这个 revision 有请求
    a.reporter.ReportRequest(revisionName)

    // 2. 等待就绪 Pod
    dest, err := a.throttler.Wait(r.Context(), revisionName)
    if err != nil {
        // 3. 超时 → 503
        w.WriteHeader(503)
        return
    }

    // 4. 转发请求
    a.proxy.ServeHTTP(w, r, dest)
}
```

### 冷启动延迟组成

| 环节 | 耗时 |
|---|---|
| autoscaler 决策 | ~2s（KPA 稳定窗口） |
| K8s 调度 Pod | ~1-2s |
| 拉镜像 + 启动容器 | 取决于镜像大小 |
| queue-proxy 就绪 | ~1s |
| **总计** | 通常 **3-10s**（镜像已缓存时） |

### 验证命令

```bash
# 查看 Knative Service 副本数
kubectl get ksvc -A

# 观察 activator 日志（缩零后发请求）
kubectl logs -n knative-serving deploy/activator -f
```

日志关键字：
- `"request received for revision xxx, scaling from 0"`
- `"revision xxx is ready, forwarding request"`

---

## 四、并发控制（concurrency）

```yaml
concurrency:
  group: release
  cancel-in-progress: false
```

- `group: release`：同一时间只跑一条发布流水线，避免两次提交互相覆盖 tag
- `cancel-in-progress: false`：新触发排队等待，不取消正在运行的流水线

---

## 五、ksvc 的从属链（不是直接控制 Deployment）

`ksvc`（Knative Service）是**顶层入口资源**，不是 Deployment 的直接控制器。中间隔了 Configuration 和 Revision 两层。

### 完整从属链（ownerReferences）

```
Service:go-demo (ksvc)          ← 你写的入口
    ↓ 拥有
Configuration:go-demo           ← controller 生成
    ↓ 拥有
Revision:go-demo-00009          ← controller 生成
    ↓ 拥有 (controller: true)   ← Deployment 的直接控制者在这一层
Deployment:go-demo-00009-deployment
```

### 两路分支

ksvc 创建后，controller 展开成两条链：

```
                    ┌─ Configuration ─ Revision ─┬─ Deployment（工作负载）
ksvc (Service) ─────┤                            └─ KPA（autoscaler 配置）
                    │
                    └─ Route ──┬─ Service（K8s 原生 Service）
                               └─ Istio VirtualService（路由规则）
```

### 类比 K8s

```
Knative:  ksvc (你写) → Configuration → Revision → Deployment
K8s:      Deployment (你写) → ReplicaSet → Pod
```

---

## 六、Revision 生成规则

### 核心规则

**只要 `spec.template` 发生变化，就会生成新的 Revision。**

### 会生成新 Revision 的变化

| 改动位置 | 例子 | 生成新 Revision？ |
|---|---|---|
| `spec.template.spec.containers[*].image` | 换镜像 | ✅ 是 |
| `spec.template.spec.containers[*].env` | 改环境变量 | ✅ 是 |
| `spec.template.spec.containers[*].resources` | 改 CPU/内存 | ✅ 是 |
| `spec.template.spec.containerConcurrency` | 改并发度 | ✅ 是 |
| `spec.template.metadata.annotations` | 改 autoscaling 注解 | ✅ 是 |
| `spec.template.spec.volumes` | 加挂载卷 | ✅ 是 |

### 不会生成新 Revision 的变化

| 改动位置 | 例子 | 生成新 Revision？ |
|---|---|---|
| `spec.traffic` | 调整流量分配比例（灰度） | ❌ 否，只更新 Route |
| Service 顶层 metadata | 改 Service 自己的 labels | ❌ 否 |
| Route 配置 | 改域名映射 | ❌ 否 |

### 集群真实证据

`go-demo` 有 9 个 revision，前 3 个镜像完全相同（`b306f49`），但因为 `env TARGET` 不同，每个都生成了新 revision：

| Revision | 镜像 | env TARGET | 变化 |
|---|---|---|---|
| 00001 | `b306f49` | `Go-Knative-CICD` | 初始创建 |
| 00002 | `b306f49` | `GitOps-Verified` | env 变了 → 新 revision |
| 00003 | `b306f49` | `Auto-Poll-OK` | env 又变了 → 新 revision |
| 00004 | `ed931b8` | `Auto-Poll-OK` | 镜像变了 → 新 revision |

### 一句话总结

**Revision = ksvc 的 `spec.template` 的一次不可变快照**。任何影响 Pod 行为的变化都会产生新 Revision；只改流量分配（灰度）则不会。

---

## 七、kustomize 镜像替换机制

### 源文件 vs 渲染结果

`knative-service.yaml` 里写的是固定占位：

```yaml
image: swr.cn-southwest-2.myhuaweicloud.com/bendi/go-knative-cicd:v0.1.0
```

`kustomization.yaml` 里定义替换规则：

```yaml
images:
  - name: swr.cn-southwest-2.myhuaweicloud.com/bendi/go-knative-cicd
    newTag: v0.1.0-f9df3c9
```

kustomize 渲染时会把 `:v0.1.0` 替换成 `:v0.1.0-f9df3c9`。验证：

```bash
kubectl kustomize deploy/ | grep image:
# 输出：image: .../go-knative-cicd:v0.1.0-f9df3c9
```

### 完整发版链路

```
CI 构建新镜像 v0.1.0-abc1234
    ↓
sed 改 kustomization.yaml 的 newTag: v0.1.0-abc1234
    ↓
commit + push 到 main
    ↓
Argo CD 轮询发现变化，执行 kustomize build deploy/
    ↓
kustomize 读取 knative-service.yaml，匹配 images 规则，替换 tag
    ↓
渲染出最终 ksvc（image 是新 tag）
    ↓
对比集群 live 状态 → 不一致 → sync 更新
    ↓
Knative controller 发现 spec.template 变了 → 新 Revision
```

### 设计好处

- 业务 YAML 保持稳定，不会被 CI 频繁改动
- 版本号集中在一个地方，清晰可控
- Git diff 只显示"版本变了"，不污染其他配置

---

## 八、域名与外部访问

### 当前状态：只能集群内访问

ksvc 的 URL `go-demo.demo.example.com` 从集群外（甚至集群内 DNS）都访问不了，两个独立原因：

| 原因 | 说明 |
|---|---|
| **域名是占位符** | `config-domain` 只有 `_example` 注释块，没真实配置，回退到默认 `example.com`，DNS 不解析 |
| **网关没有外部 IP** | `istio-ingressgateway` 是 LoadBalancer 但 `EXTERNAL-IP: <pending>`，minikube 没云厂商 LB |

### 三种访问方式对比

| 方式 | 地址 | 是否可用 |
|---|---|---|
| 集群内 Service DNS | `go-demo.demo.svc.cluster.local` | ✅ 可用 |
| 集群内走网关 + Host 头 | 网关 ClusterIP + `Host: go-demo.demo.example.com` | ✅ 可用 |
| 集群外真实域名 | `http://go-demo.demo.example.com` | ❌ DNS 不解析 |
| 集群外 NodePort | `http://192.168.49.2:31807` | ❌ minikube 网络隔离 |

### 想从外部访问需要做的

```bash
# 方式 1：minikube tunnel + 配真实域名
minikube tunnel
kubectl edit configmap config-domain -n knative-serving
# 加一行：127.0.0.1.nip.io: ""

# 方式 2：port-forward（最简单）
kubectl port-forward -n istio-system svc/istio-ingressgateway 8080:80
curl -H "Host: go-demo.demo.example.com" http://localhost:8080
```

---

## 九、域名 + 入口配置地图

### 域名配置（决定 URL 长什么样）

| 想知道 | 看哪里 | 命令 |
|---|---|---|
| 域名后缀 | config-domain | `kubectl get cm config-domain -n knative-serving -o yaml` |
| URL 拼接规则 | config-network `domain-template` | 同上 grep `domain-template` |

当前 `domain-template` 值：`{{.Name}}.{{.Namespace}}.{{.Domain}}`

这解释了 `go-demo.demo.example.com` 怎么来的：

```
{{.Name}}=go-demo  .  {{.Namespace}}=demo  .  {{.Domain}}=example.com
```

### 入口配置（决定流量怎么进来）

| 想知道 | 看哪里 | 命令 |
|---|---|---|
| 用哪个网关 | config-network `ingress-class` | `kubectl get cm config-network -n knative-serving -o yaml` |
| 流量分配 | Knative Route | `kubectl get route -n demo` |
| 路由规则 | Istio VirtualService | `kubectl get virtualservice -n demo -o yaml` |
| 网关选择器 | Istio Gateway | `kubectl get gateway.networking.istio.io -n knative-serving -o yaml` |
| 实际接流量 | 网关 Service | `kubectl get svc -n istio-system` |

### 完整入口链路

```
外部请求 go-demo.demo.example.com
    ↓ DNS（当前没配，解析不了）
istio-ingressgateway (LoadBalancer, EXTERNAL-IP pending)
    ↓ selector: istio=ingressgateway
knative-ingress-gateway (Istio Gateway 对象)
    ↓ 绑定
go-demo-ingress (VirtualService, host=*.example.com)
    ↓ route
go-demo-00009.demo.svc.cluster.local:80
    ↓
knative-local-gateway → activator → queue-proxy → 业务容器
```

### config-domain 的 selector 机制

`config-domain` 支持按 label 选择器分配域名，特异性越高优先级越高：

| 写法 | 作用 | 优先级 |
|---|---|---|
| `域名: ""` 或 `域名: \|` | 该域名对**所有路由**生效（兜底） | 低 |
| `域名: \|` + `selector` | 该域名**只给匹配 label 的路由**生效 | 高 |
| `svc.cluster.local` + selector | 匹配的服务**仅集群内可见** | 高 |

当前集群 `data:` 下只有 `_example` 注释块，**没有任何生效的域名规则**，所以 Knative 用内置默认 `example.com`。

---

## 十、网关选择：Knative 怎么知道用 Istio？

### 决定因素

两个东西共同决定：

| 配置 | 位置 | 当前值 |
|---|---|---|
| `ingress-class` | `config-network` ConfigMap | **未显式设置**（用内置默认） |
| `net-istio-controller` Pod | `knative-serving` 命名空间 | ✅ 已安装 |

内置默认就是 Istio（`config-network` 注释："If not specified, will use the Istio ingress"）。

### 可选网关

| 网关 | ingress-class | 特点 |
|---|---|---|
| **Istio**（当前） | `istio.ingress.networking.knative.dev` | 功能最全：ingress + mesh + mTLS + 流量治理，但最重 |
| **Kourier** | `kourier.ingress.networking.knative.dev` | Knative 官方轻量网关，专为 Knative 设计，资源占用小 |
| **Contour** | `contour.ingress.networking.knative.dev` | Envoy 生态，中等重量 |
| **Gateway API** | 新方向 | 基于 K8s 标准 Gateway API，未来主流 |

### 集群实际情况：Istio sidecar 以 native 模式运行

`go-demo` 的 Pod 实际容器结构：

```
containers:      user-container + queue-proxy
initContainers:  istio-init + istio-proxy   ← native sidecar 模式
```

Istio sidecar 以 **initContainer** 形式注入（K8s 1.28+ native sidecar 支持），所以：
- ✅ mTLS（Pod 间加密通信）
- ✅ 可观测性（trace/metrics 自动注入）
- ✅ 流量治理（fault injection、traffic split 等）

### 推荐

| 场景 | 推荐 | 理由 |
|---|---|---|
| **当前**（学习 + 演示 + 已装 Istio） | **继续用 Istio** | 已经跑通，sidecar 注入正常，切换成本高 |
| **纯 Serverless 无 mesh 需求** | **Kourier** | 资源占用小很多，minikube 单节点更友好 |
| **生产 + 需要 mTLS/observability** | **Istio** | mesh 能力不可替代 |
| **未来方向** | **Gateway API** | K8s 标准化，但目前生态还在成熟中 |

### 切换网关示例（实验用）

```bash
# 1. 装 Kourier
kubectl apply -f https://github.com/knative-sandbox/net-kourier/releases/latest/download/kourier.yaml

# 2. 改 ingress-class
kubectl patch configmap/config-network \
  -n knative-serving \
  --type merge \
  -p '{"data":{"ingress-class":"kourier.ingress.networking.knative.dev"}}'

# 3. 卸载 net-istio（可选）
kubectl delete deploy net-istio-controller net-istio-webhook -n knative-serving
```

---

## 十一、Argo CD 组件架构（对比 K8s）

### 集群实际 Pod（`argocd` 命名空间，版本 v3.6.1）

| Pod | 副本数 | 层级 |
|---|---|---|
| argocd-application-controller | 1（StatefulSet） | 控制面 |
| argocd-server | 1 | 控制面 |
| argocd-repo-server | 1 | 控制面 |
| argocd-redis | 1 | 支撑 |
| argocd-dex-server | 1 | 支撑 |
| argocd-applicationset-controller | 1 | 支撑 |
| argocd-notifications-controller | 1 | 支撑 |

### 控制面（类比 K8s Master）

| Argo CD 组件 | 类比 K8s | 作用 |
|---|---|---|
| **argocd-server** | kube-apiserver | API 入口 + Web UI + CLI 后端。`argocd app create` 或点 UI 按钮都打到它 |
| **argocd-application-controller** | kube-controller-manager | **核心调谐器**。不断对比 "Git 期望状态 vs 集群实际状态"，发现差异就同步。StatefulSet |
| **argocd-repo-server** | 无直接对应（GitOps 特有） | **渲染引擎**。克隆 Git 仓库、跑 `kustomize build`/`helm template`，把 manifest 渲染出来 |

**关键差异**：K8s 的"期望状态"存在 etcd，Argo CD 的"期望状态"存在 **Git**。这就是 GitOps 的本质。

### 支撑组件（类比 K8s 的 scheduler / admission / auth）

| Argo CD 组件 | 类比 K8s | 作用 | 必需？ |
|---|---|---|---|
| **argocd-redis** | etcd（缓存层面） | 缓存 Application 状态、repo 元数据，减少重复计算 | ✅ 必需 |
| **argocd-dex-server** | OIDC 认证 | SSO 单点登录（GitHub/Google OAuth）。用 token 登录就是它管的 | ⚪ 可选 |
| **argocd-applicationset-controller** | 无（批量场景） | 从一个模板批量生成多个 Application（多集群/多环境） | ⚪ 可选 |
| **argocd-notifications-controller** | 无（告警场景） | 同步成功/失败时发 Slack/邮件/Webhook | ⚪ 可选 |

### 核心 CRD

| CRD | 作用 | 类比 |
|---|---|---|
| **applications.argoproj.io** | 一个应用的期望状态定义 | 像 Deployment——声明式 |
| **appprojects.argoproj.io** | 项目组，权限/资源白名单边界 | 像 Namespace + RBAC |
| **applicationsets.argoproj.io** | Application 的生成模板 | 像 Deployment 生成 ReplicaSet |

### 同步流程

```
git push 到 main
    ↓
argocd-application-controller 轮询（默认 3 分钟）
    ↓
通知 argocd-repo-server：渲染 deploy/ 目录
    ↓
repo-server 克隆 Git + kustomize build → 得到最终 manifest
    ↓
application-controller 对比：Git 渲染结果 vs 集群 live 状态
    ↓
发现差异 → syncPolicy.automated 触发同步
    ↓
kubectl apply 到目标集群（demo 命名空间）
    ↓
Knative controller 接手 → 新 Revision → 新 Pod
```

### application.yaml 关键字段

| 字段 | 作用 |
|---|---|
| `path: deploy` | 指向 kustomization.yaml 所在目录 |
| `prune: true` | Git 是真相源，删了就真删 |
| `selfHeal: true` | 防止有人 `kubectl edit` 绕过 GitOps |
| `finalizers` | 删 Application 时级联删它管的集群资源 |
| `ignoreDifferences: /spec/traffic` | 忽略 Knative 自动填的流量字段，避免无限 OutOfSync |

### 一句话总结

| 维度 | K8s | Argo CD |
|---|---|---|
| 期望状态存哪 | etcd | **Git** |
| 谁做调谐 | kube-controller-manager | **application-controller** |
| 谁做渲染 | （无，直接 apply） | **repo-server**（跑 kustomize/helm） |
| API 入口 | kube-apiserver | **argocd-server** |
| 怎么声明意图 | kubectl apply | **git push** |

**Argo CD = 一个"以 Git 为 etcd"的 K8s 控制器**：application-controller 是它的大脑，repo-server 是它的翻译官，argocd-server 是它的门面。

---

## 十二、集群环境说明

- **K8s**：minikube（Apple Silicon，arm64）
- **网络层**：Istio（非 Kourier/Contour），sidecar 以 native initContainer 模式注入
- **Eventing**：未安装（无 `knative-eventing` 命名空间）
- **镜像仓库**：华为云 SWR（`swr.cn-southwest-2.myhuaweicloud.com`）
- **GitOps**：Argo CD 轮询 Git 仓库，检测 `kustomization.yaml` 变更后自动同步
- **域名**：默认 `example.com`（未配置真实域名，仅集群内可访问）
