# Tekton Operator（tekton-operator）

> 分类：CI/CD　|　用途：以 Operator 方式在 Kubernetes 上安装、升级并管理 Tekton 全家族组件（Pipelines / Triggers / Chains / Results / Dashboard 等），为 Pixiu 提供云原生 CI/CD 能力。

| 项 | 值 |
| --- | --- |
| Chart | [tektoncd/operator](https://github.com/tektoncd/operator) |
| 仓库版本 | **0.82.0**（`charts/tekton-operator-0.82.0.tgz`） |
| appVersion | **v0.82.0** |
| 来源 | tektoncd/operator GitHub Releases 官方最新稳定 chart |
| 镜像清单 | [tekton-operator-images.md](../tekton-operator-images.md) |

## 版本

| Chart 版本 | appVersion | Chart 包 | 适用说明 |
|---|---|---|---|
| 0.82.0 | v0.82.0 | `charts/tekton-operator-0.82.0.tgz` | 官方最新稳定版；`kubernetesMinVersion` 下调至 v1.28.0 适配 Pixiu 1.28.x 集群；内置最小安装配置（只装 Pipelines）；下游镜像统一 SWR 且移除 `@sha256` 固定；默认 targetNamespace 为 `pixiu-devops` |

## 镜像

- Operator 自身 4 个镜像（operator / webhook / proxy-webhook / tkn）指向华为云 SWR mirror（`swr.cn-north-4.myhuaweicloud.com/pixiu-public/`，保留上游组织命名空间）。
- 下游 Tekton Pipelines v1.18.0（operator v0.82.0 内置版本）的 10 个镜像（4 个组件 + 4 个启动参数镜像 + shell / shell-win）通过 `operator.additionalEnvs` 内置的 `IMAGE_PIPELINES_*` 环境变量统一覆盖为 SWR 地址，并**去掉上游 release 清单内置的 `@sha256` digest 固定，改为 tag 引用**（`v1.18.0` / `busybox:latest` / `powershell:nanoserver`）。
- `TEKTON_REGISTRY_OVERRIDE`（chart `registry` 值）保留同一 SWR 前缀作为兜底：已在 SWR 前缀下的镜像不再被二次改写。
- 完整镜像清单、环境变量映射与同步路径见 [tekton-operator-images.md](../tekton-operator-images.md)。

### 内置最小安装配置（默认值）

```yaml
installCRDs: true                 # 首次安装自动装 CRD，避免 webhook CrashLoop
operator.autoInstallComponents: true
operator.defaultTargetNamespace: "pixiu-devops"  # 下游 Tekton 组件安装命名空间（Pixiu 默认）
controllers: "tektonpipeline"     # 只装 Pipelines，不装 Dashboard/Triggers/Chains 等
registry: "swr.cn-north-4.myhuaweicloud.com/pixiu-public"
operator.additionalEnvs:
  - name: TEKTON_REGISTRY_OVERRIDE
    value: "swr.cn-north-4.myhuaweicloud.com/pixiu-public"
  # 另内置 10 个 IMAGE_PIPELINES_* 逐镜像变量，将 Tekton Pipelines v1.18.0 下游镜像
  # 固定为 SWR tag 引用（无 @sha256），完整列表见 tekton-operator-images.md
```

> 如需安装全量组件，把 `controllers` 改为 `""`（flavor 默认：common + tektondashboard）或显式列出所需控制器。

## 部署前置条件

- Kubernetes 1.28 或更高；集群具备 cluster-admin 权限以安装 CRD 与 RBAC。
- 命名空间：Operator 随 Helm release 装入所选 namespace（示例为 `pixiu-devops`）；下游 Tekton Pipelines 组件由 `operator.defaultTargetNamespace` 指定，默认 `pixiu-devops`（首次安装写入 `TektonConfig` CR 的 `spec.targetNamespace`，CR 已存在后再改该值不生效）。
- CRD 由内置默认 `installCRDs: true` 自动安装，无需额外指定。
- 默认只安装 Pipelines（`controllers: tektonpipeline`），需要 Triggers/Dashboard 等时调整 `controllers`。
- SWR 中需预先同步 operator 镜像及其下游 Tekton Pipelines 镜像，详见镜像清单；下游 10 个镜像（含 shell `busybox:latest` / `powershell:nanoserver`）统一使用扁平路径 `pixiu-public/tektoncd/<name>:<tag>`（不带上游 `pipeline/`、`chainguard/` 等命名空间段）。
- 已有安装升级 chart 后，若 `IMAGE_PIPELINES_*` 环境变量有变化，需手动刷新 TektonInstallerSet（如 `kubectl delete tektoninstallerset <name>`，operator 会按新环境变量重建）；全新安装无需处理。

## 安装示例

```bash
# 默认即为最小安装（installCRDs=true / controllers=tektonpipeline / SWR 镜像已内置）
# Operator 随 Helm release 装入 pixiu-devops，下游 Tekton 组件默认 targetNamespace 也为 pixiu-devops
helm install tekton-operator charts/tekton-operator-0.82.0.tgz \
  -n pixiu-devops --create-namespace
```

## 验证方式

`kubectl get pods -n pixiu-devops` 中 operator / webhook / webhook-proxy 均为 Running；`kubectl get tektonconfig` 出现 `config` 实例且状态 Ready；创建 TaskRun / PipelineRun 可正常调度执行。

## 备注

- Operator 采用 knative leader election，`operator.replicas` 设为 ≥2 可运行主备（避免重复写入）；
- `installCRDs: true` 在卸载 chart 时会级联删除所有 Tekton 资源，卸载前请先备份；
- 与 Pixiu 已上架的 kube-prometheus-stack 配套：设置 `service.createServiceMonitor=true` 后由 Prometheus Operator 抓取 webhook 指标；
- Tekton Pipelines 下游镜像引用已改为 tag-only：SWR 同步时按 tag 维护即可（无需保留上游多架构索引 digest），但需保证 tag 内容与对应上游版本一致。
