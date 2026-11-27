# Argo CD 知识文档

基于本项目集群实测整理。版本 v3.6.1，命名空间 `argocd`，管理 `demo` 命名空间的 `go-demo`。

---

## 一、核心定位

**Argo CD 是一个"以 Git 为 etcd"的 Kubernetes 控制器。**

| 维度 | K8s | Argo CD |
|---|---|---|
| 期望状态存哪 | etcd | **Git 仓库** |
| 谁做调谐 | kube-controller-manager | **application-controller** |
| 谁做渲染 | 无（直接 apply） | **repo-server**（跑 kustomize / helm） |
| API 入口 | kube-apiserver | **argocd-server** |
| 怎么声明意图 | `kubectl apply` | **`git push`** |

K8s 是"让集群向 etcd 中的期望状态收敛"，Argo CD 是"让集群向 Git 中的期望状态收敛"。这是 GitOps 的本质。

---

## 二、组件架构（对比 K8s）

### 2.1 实际 Pod（7 个）

```bash
kubectl get pods -n argocd
```

| Pod | 类型 | 层级 |
|---|---|---|
| `argocd-application-controller-0` | StatefulSet | 控制面 |
| `argocd-server` | Deployment | 控制面 |
| `argocd-repo-server` | Deployment | 控制面 |
| `argocd-redis` | Deployment | 支撑 |
| `argocd-dex-server` | Deployment | 支撑 |
| `argocd-applicationset-controller` | Deployment | 支撑 |
| `argocd-notifications-controller` | Deployment | 支撑 |

### 2.2 控制面（类比 K8s Master）

| 组件 | 类比 | 作用 |
|---|---|---|
| **argocd-server** | kube-apiserver | API 入口 + Web UI + CLI 后端。`argocd app get` 或点 UI 都打到它 |
| **argocd-application-controller** | kube-controller-manager | **核心调谐器**。持续对比"Git 期望状态 vs 集群实际状态"，有差异就同步。是 StatefulSet |
| **argocd-repo-server** | 无直接对应（GitOps 特有） | **渲染引擎**。克隆 Git、跑 `kustomize build` / `helm template`，产出最终 manifest |

### 2.3 支撑组件

| 组件 | 类比 | 作用 | 必需？ |
|---|---|---|---|
| **argocd-redis** | etcd（缓存层） | 缓存 Application 状态、repo 元数据，减少重复计算 | ✅ 必需 |
| **argocd-dex-server** | OIDC 认证 | SSO 单点登录（GitHub / Google / LDAP） | ⚪ 可选 |
| **argocd-applicationset-controller** | 无 | 从一个模板批量生成多个 Application（多集群 / 多环境） | ⚪ 可选 |
| **argocd-notifications-controller** | 无 | 同步成功/失败时发 Slack / 邮件 / Webhook | ⚪ 可选 |

---

## 三、核心 CRD

```bash
kubectl get crd | grep argo
```

| CRD | 作用 | 类比 |
|---|---|---|
| `applications.argoproj.io` | 一个应用的期望状态定义 | 类似 Deployment，声明式 |
| `appprojects.argoproj.io` | 项目组，权限与资源白名单边界 | 类似 Namespace + RBAC |
| `applicationsets.argoproj.io` | Application 的生成模板 | 类似 Deployment 生成 ReplicaSet |

---

## 四、本项目 Application 逐字段解析

定义在 [argocd/application.yaml](../argocd/application.yaml)：

```yaml
spec:
  project: default
  source:
    repoURL: https://github.com/xjiajia17/go-knative-cicd.git
    targetRevision: main
    path: deploy
  destination:
    server: https://kubernetes.default.svc
    namespace: demo
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  ignoreDifferences:
    - group: serving.knative.dev
      kind: Service
      jsonPointers:
        - /spec/traffic
```

| 字段 | 作用 | 为什么这么配 |
|---|---|---|
| `path: deploy` | 指定渲染目录 | Argo 用内置 kustomize 渲染 `deploy/kustomization.yaml` |
| `targetRevision: main` | 跟踪分支 | 只认 main 的提交 |
| `prune: true` | Git 删了 → 集群也删 | 防止残留孤儿资源 |
| `selfHeal: true` | 有人手改集群 → 自动改回 | 防止绕过 GitOps |
| `CreateNamespace=true` | 命名空间不存在时自动建 | `deploy/namespace.yaml` 已定义，双保险 |
| `retry` | 失败重试 5 次，指数退避 | 处理短暂的 API 冲突 |
| `finalizers` | 删 Application 时级联删资源 | 清理时不留垃圾 |
| `ignoreDifferences: /spec/traffic` | 忽略 Knative 自动填的流量字段 | 否则永远 OutOfSync，与 controller 互相覆盖 |

**`ignoreDifferences` 是 Knative + Argo 组合的关键配置**：Knative controller 会自动给 Service 填 `spec.traffic`（默认 100% 给最新 Revision），这不是 Git 里的内容。不忽略的话 Argo 会一直认为有差异。

---

## 五、同步机制

### 5.1 触发方式

| 方式 | 说明 |
|---|---|
| **轮询** | application-controller 默认每 3 分钟拉一次 Git |
| **Webhook** | 配 GitHub webhook 可秒级触发（本项目未配） |
| **手动** | UI 点 Sync 或 `argocd app sync` |
| **自动** | `syncPolicy.automated` 检测到差异直接同步 |

### 5.2 三种状态

| 状态 | 含义 |
|---|---|
| `Synced` | Git 渲染结果 == 集群实际状态 |
| `OutOfSync` | 有差异，等待同步 |
| `Unknown` | 渲染失败（仓库不可达 / YAML 语法错） |

| 健康状态 | 含义 |
|---|---|
| `Healthy` | 所有资源就绪（Knative Service Ready=True） |
| `Progressing` | 正在部署 |
| `Degraded` | 有资源异常 |
| `Missing` | Git 里有、集群里没有 |

### 5.3 完整调谐链路

```
git push 到 main
    ↓
application-controller 轮询（默认 3 分钟）
    ↓
通知 repo-server 渲染 deploy/
    ↓
repo-server：clone → kustomize build（替换 newTag）→ 输出 manifest
    ↓
application-controller 做三路 diff：
       Git 渲染结果 vs 集群 live（剔除 ignoreDifferences）
    ↓
有差异 → 按 syncPolicy.automated 执行 apply
    ↓
Knative controller 收到新的 spec.template → 新 Revision → 新 Pod
```

注意：Argo **只负责把 YAML 落到集群**，后面的 Revision / Pod / 流量切换全是 Knative controller 干的。

---

## 六、状态验证命令

```bash
# 全局状态
kubectl get application -n argocd
# NAME      SYNC STATUS   HEALTH STATUS
# go-demo   Synced        Healthy

# 详细状态（sync / health / 最后同步时间）
kubectl get application go-demo -n argocd -o jsonpath='{"sync: "}{.status.sync.status}{"\nhealth: "}{.status.health.status}{"\nlast-synced: "}{.status.reconciledAt}{"\n"}'

# 对比的 Git commit
kubectl get application go-demo -n argocd -o jsonpath='{.status.sync.revision}'

# 它管理了哪些资源
kubectl get application go-demo -n argocd -o jsonpath='{range .status.resources[*]}{.kind}{" "}{.name}{"\n"}{end}'
# ConfigMap go-demo-dashboard
# Namespace demo
# PodMonitor go-demo
# Service go-demo

# 渲染出的 manifest（不经集群，直接问 Argo）
kubectl get application go-demo -n argocd -o jsonpath='{.status.resources[?(@.kind=="Service")]}'
```

用 argocd CLI：

```bash
argocd app get go-demo
argocd app diff go-demo    # 查看差异
argocd app sync go-demo    # 手动同步
argocd app history go-demo # 同步历史
```

---

## 七、与 CI 的分工

本项目是 **CI + GitOps** 两段式：

```
GitHub Actions（CI）              Argo CD（CD）
─────────────────                ─────────────
编译 Go 二进制                    监听 Git
构建镜像 → 推 SWR                 渲染 kustomize
回写 kustomization.yaml 的 tag     diff 集群状态
commit + push                     apply 到集群
```

关键设计：**CI 不直接操作集群**，只改 Git。这样集群没有任何入站网络要求，Argo 主动拉取即可。

而 CI 回写提交用 `GITHUB_TOKEN`，且 `paths-ignore` 排除了 `deploy/kustomization.yaml`，避免流水线自触发死循环。

---

## 八、常见坑

| 坑 | 现象 | 原因 / 解法 |
|---|---|---|
| 永远 OutOfSync | Knative Service 反复显示差异 | controller 自动填 `spec.traffic`，需 `ignoreDifferences` |
| 无限循环同步 | Argo 和 controller 互相覆盖 | 同上 |
| 渲染失败 | `Unknown` 状态 | repo-server 拉不到仓库 / kustomize 报错，看 `kubectl logs deploy/argocd-repo-server` |
| 手动改动被还原 | `kubectl edit` 后过几分钟复原 | `selfHeal: true` 生效，属预期行为 |
| 资源删了又回来 | 手动 delete 后重建 | Git 里还存在，`prune` 只删 Git 中已移除的 |
| 私仓拉不到 | `repository not accessible` | 需配置 repo 凭据 Secret |
| 同步了但没生效 | 状态 Synced 但服务没变 | 检查是否只改了 `.md` 等不影响资源的文件 |

---

## 九、命令速查

| 目的 | 命令 |
|---|---|
| 所有应用状态 | `kubectl get application -A` |
| 单个应用详情 | `kubectl get application <name> -n argocd -o yaml` |
| 同步状态 | `kubectl get app <name> -n argocd -o jsonpath='{.status.sync.status}'` |
| 最后同步时间 | `kubectl get app <name> -n argocd -o jsonpath='{.status.reconciledAt}'` |
| repo-server 日志 | `kubectl logs -n argocd deploy/argocd-repo-server` |
| controller 日志 | `kubectl logs -n argocd statefulset/argocd-application-controller` |
| UI 访问 | `kubectl port-forward -n argocd svc/argocd-server 8080:443` |
| 初始密码 | `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' \| base64 -d` |

---

## 十、一句话总结

**Argo CD = 一个"以 Git 为 etcd"的 K8s 控制器**：application-controller 是它的大脑（做 diff 与调谐），repo-server 是它的翻译官（渲染 kustomize/helm），argocd-server 是它的门面（API/UI）。它只负责把 Git 里的 YAML 落到集群，业务层面的滚动、缩容、流量切换由 Knative controller 继续完成。
