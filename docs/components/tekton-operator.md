# Tekton Operator（tekton-operator）

> 分类：CI/CD　|　用途：以 Operator 方式在 Kubernetes 上安装、升级并管理 Tekton 全家族组件（Pipelines / Triggers / Chains / Results / Dashboard 等），为 Pixiu 提供云原生 CI/CD 能力。

| 项 | 值 |
| --- | --- |
| Chart | [tektoncd/operator](https://github.com/tektoncd/operator) |
| 仓库版本 | **0.82.0**（`charts/tekton-operator-0.82.0.tgz`，Pixiu 同版本重打修订包） |
| appVersion | **v0.82.0** |
| 来源 | tektoncd/operator GitHub Releases 官方最新稳定 chart |
| 镜像清单 | [tekton-operator-images.md](../tekton-operator-images.md) |

## 版本

| Chart 版本 | appVersion | Chart 包 | 适用说明 |
|---|---|---|---|
| 0.82.0 | v0.82.0 | `charts/tekton-operator-0.82.0.tgz` | 官方最新稳定版；`kubernetesMinVersion` 下调至 v1.28.0 适配 Pixiu 1.28.x 集群；**安装即用**：默认 `controllers: "tektonconfig,tektonpipeline"`、`operator.autoInstallComponents: false`，CRD 固定在 `crds/`，由 wait-webhook 前置 hook 等待 webhook 就绪后通过 post-install hook 创建最小 TektonConfig（profile=lite，仅 Pipelines；关闭未使用的 resolver/CustomTask/StepAction/CloudEvents 与 NetworkPolicy）；命名空间资源显式写入 `metadata.namespace: {{ .Release.Namespace }}`；下游镜像统一 SWR 且移除 `@sha256` 固定；默认 targetNamespace 为 `pixiu-devops` |

## 镜像

- Operator 自身 4 个镜像（operator / webhook / proxy-webhook / tkn）指向华为云 SWR mirror（`swr.cn-north-4.myhuaweicloud.com/pixiu-public/`，保留上游组织命名空间）。
- 下游 Tekton Pipelines v1.18.0（operator v0.82.0 内置版本）的 10 个镜像（4 个组件 + 4 个启动参数镜像 + shell / shell-win）通过 `operator.additionalEnvs` 内置的 `IMAGE_PIPELINES_*` 环境变量统一覆盖为 pixiu 镜像地址，并**去掉上游 release 清单内置的 `@sha256` digest 固定，改为 tag 引用**（`v1.18.0` / `pixiu-shell:v2.0.2-beta.4` / `powershell:nanoserver`）。
- `TEKTON_REGISTRY_OVERRIDE`（chart `registry` 值）保留同一 SWR 前缀作为兜底：已在 SWR 前缀下的镜像不再被二次改写。
- 完整镜像清单、环境变量映射与同步路径见 [tekton-operator-images.md](../tekton-operator-images.md)。

### 内置最小安装配置（默认值）

```yaml
installCRDs: true                                 # 仅控制 OpenShift 分支 CRD；Kubernetes CRD 固定在 crds/
tektonConfig:
  create: true                                    # chart 创建 TektonConfig CR（profile=lite，仅 Pipelines）
operator.autoInstallComponents: false             # 关闭 operator 自动创建默认 TektonConfig（profile=all 会长期 NotReady）
operator.defaultTargetNamespace: "pixiu-devops"   # 下游 Tekton 组件安装命名空间（写入 TektonConfig.spec.targetNamespace）
controllers: "tektonconfig,tektonpipeline"        # 只装 Pipelines；tektonconfig 必须包含，否则不会创建 TektonConfig/TektonPipeline CR
registry: "swr.cn-north-4.myhuaweicloud.com/pixiu-public"
operator.additionalEnvs:
  - name: TEKTON_REGISTRY_OVERRIDE
    value: "swr.cn-north-4.myhuaweicloud.com/pixiu-public"
  # 另内置 10 个 IMAGE_PIPELINES_* 逐镜像变量，将 Tekton Pipelines v1.18.0 下游镜像
  # 固定为 SWR tag 引用（无 @sha256），完整列表见 tekton-operator-images.md
# chart 内置 TektonConfig（post-install hook 创建）中固化：
#   profile: lite；禁用 trigger/chain/result/pruner/kueue/manualApproval/PAC/shipwright 等非 Pipelines 组件
#   networkPolicy.disabled: true
#   pipeline.enable-{bundles,cluster,git,hub}-resolver / enable-custom-tasks / enable-step-actions / send-cloudevents-for-runs: false
```

> Pixiu CI/CD 仅使用 `tekton.dev/v1` 的 Pipeline / PipelineRun（Pipeline 内联 `taskSpec.steps`，无 Task 引用 / resolver / Triggers / Chains / Dashboard / Results 等），上述关闭项均为 Pixiu 未使用的能力，避免开启多余能力面与 NetworkPolicy 副作用。
> 注意：`tekton-pipelines-remote-resolvers`、`tekton-events-controller`、`tekton-operator-proxy-webhook` 三个 Deployment 由 Tekton Operator / Pipelines 的 installer set **无条件下发**（无法通过 TektonConfig/TektonPipeline 关闭；resolver/CloudEvents 能力开关关闭后它们仅空转，其中 proxy-webhook 未配置代理时不改写 Pod）。

> chart 的 `templates/tektonconfig.yaml` 以 **post-install Helm hook** 创建 TektonConfig CR `config`：`profile: lite`，并显式禁用 Trigger / Chain / Result / Pruner / Kueue / ManualApproval / Pipelines-as-Code 等非 Pipelines 组件，与 `controllers: "tektonconfig,tektonpipeline"` 匹配，安装完成后 `TektonConfig/config` 为 Ready。
> 15 个 Kubernetes CRD 放在 `crds/` 下（Helm 创建任何模板前先安装 CRD 并失效 discovery 缓存），因此 TektonConfig kind 立即可识别，不再有 `no matches for kind "TektonConfig"`（含 hook 删除策略构建阶段）的问题；Helm 卸载也不会删除 `crds/` 中的 CRD，避免 CRD 卡 Terminating 与级联清理已安装的 Tekton 资源。
> TektonConfig 仍以 `post-install` hook（weight 0）创建，仅注册 `post-install`，升级不会删除/重建 TektonConfig，避免级联清理已安装的 Tekton 组件与用户 Pipeline/Task；其前置 `post-install` hook（weight -1，`templates/wait-webhook.yaml`）会先等待 webhook Service 443 可连，规避 webhook Pod 未就绪时 admission 以 `connection refused` 拒绝 TektonConfig 的竞态（探测镜像由 `tektonConfig.waitWebhook.image` 指定，默认 pixiu-shell 镜像，无需额外 API 权限）。
> 如需安装全量组件，设置 `tektonConfig.create=false` 并自行创建 TektonConfig（同时把 `controllers` 改为 `""` 或显式列出所需控制器，并同步对应下游镜像）。

## 部署前置条件

- Kubernetes 1.28 或更高；集群具备 cluster-admin 权限以安装 CRD 与 RBAC。
- 命名空间：Operator 随 Helm release 装入所选 namespace（示例为 `pixiu-devops`）；chart 内命名空间级资源均已显式写入 `metadata.namespace: {{ .Release.Namespace }}`，避免部分旧版 Helm 客户端在模板未写 namespace 时回退到 `default` 的问题。下游 Tekton Pipelines 组件由 `operator.defaultTargetNamespace` 指定，默认 `pixiu-devops`（写入 chart 创建的 `TektonConfig` CR 的 `spec.targetNamespace`，CR 已存在后再改该值不生效，需删除重建 CR）。
- Kubernetes CRD 由 `crds/` 目录在安装前自动创建（无需额外指定），且卸载时不会被 Helm 删除；`installCRDs` 仅控制 `openshift.enabled=true` 时的 OpenShift 分支 CRD。
- 默认只安装 Pipelines（`controllers: tektonconfig,tektonpipeline` + chart 内置 `profile: lite` TektonConfig），需要 Triggers/Dashboard 等时调整 `controllers` 与 TektonConfig（见上）。
- SWR 中需预先同步 operator 镜像及其下游 Tekton Pipelines 镜像，详见镜像清单；下游 10 个镜像（含 shell `pixiu-shell:v2.0.2-beta.4` / `powershell:nanoserver`），组件镜像统一使用扁平路径 `pixiu-public/tektoncd/<name>:<tag>`（不带上游 `pipeline/`、`chainguard/` 等命名空间段），shell 镜像为 `pixiu-public/pixiu-shell:v2.0.2-beta.4`。
- 已有安装升级 chart 后，若 `IMAGE_PIPELINES_*` 环境变量有变化，需手动刷新 TektonInstallerSet（如 `kubectl delete tektoninstallerset <name>`，operator 会按新环境变量重建）；全新安装无需处理。
- 旧版（`autoInstallComponents: true`、TektonConfig 由 operator 自动创建且无 Helm 归属注解）升级到本修订包前，需先 `kubectl delete tektonconfig config` 并等待其被 operator 回收，否则 Helm 无法接管已存在的 TektonConfig CR。

## 安装示例

```bash
# 默认即安装即用：crds/ 预装 CRD / controllers=tektonconfig,tektonpipeline /
# wait-webhook 等待 webhook 就绪后由 post-install hook 创建 profile=lite TektonConfig / SWR 镜像已内置
# Operator 随 Helm release 装入 pixiu-devops，下游 Tekton 组件 targetNamespace 也为 pixiu-devops
helm install tekton-operator charts/tekton-operator-0.82.0.tgz \
  -n pixiu-devops --create-namespace
```

## 验证方式

- `kubectl get pods -n pixiu-devops`：operator / webhook / operator-proxy-webhook / pipelines-controller / pipelines-webhook / events-controller / remote-resolvers 均 Running 且 Ready；
- `kubectl get tektonconfig config -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'` 输出 `True`；
- `kubectl get tektonpipelines` 中 `pipeline` 为 Ready；
- 在 `pixiu-devops` 创建 Task / PipelineRun 可正常调度执行。

## 常见问题

### 重装报 CRD 归属冲突

现象：安装报 `CustomResourceDefinition "tektonconfigs.operator.tekton.dev" ... invalid ownership metadata; key "meta.helm.sh/release-namespace" must equal "<ns>": current value is "default"`。

原因：旧安装（如装在 `default` 命名空间）卸载不彻底，CRD 残留且 Helm 归属注解指向旧命名空间；或旧卸载时 TektonConfig CR 的 finalizer 未被移除导致 CRD 卡在 Terminating。

处理：

```bash
# 1) 若 tektonconfigs CRD 卡 Terminating：先移除 stuck TektonConfig 的 finalizer，等待 CRD 删除完成
kubectl patch tektonconfig config --type=merge -p '{"metadata":{"finalizers":[]}}'
# 若 tektoninstallersets CRD 卡 Terminating：清理残留 TektonInstallerSet 的 finalizer
kubectl patch tektoninstallerset <name> --type=merge -p '{"metadata":{"finalizers":[]}}'
kubectl get crd | grep operator.tekton.dev   # 等待 Terminating 的 CRD 消失

# 2) 若仅 CRD 残留且归属注解指向旧命名空间：改注解为本 release 所在命名空间
kubectl annotate crd tektonconfigs.operator.tekton.dev tektoninstallersets.operator.tekton.dev \
  tektonpipelines.operator.tekton.dev \
  meta.helm.sh/release-namespace=pixiu-devops --overwrite

# 3) 重新在应用商店/helm 安装（失败记录可直接重试）
```

### TektonConfig 长期 NotReady（TektonTrigger / OpenShiftPipelinesAsCode）

现象：`TektonConfig/config` 报 `Components not in ready state: TektonTrigger`（或 `OpenShiftPipelinesAsCode`）。

原因：只启用了 Pipelines 控制器（`controllers: tektonpipeline`），但 TektonConfig 仍按默认 profile=all 期望安装 Triggers 等组件。本修订包已通过 chart 内置 `profile: lite` TektonConfig 规避；如自行创建了全量 TektonConfig，请将 `spec.profile` 调为 `lite` 并显式禁用其余组件（trigger/chain/result/pruner/kueue/manualApproval/platforms.kubernetes.pipelinesAsCode 等）。

## 备注

- Operator 采用 knative leader election，`operator.replicas` 设为 ≥2 可运行主备（避免重复写入）；
- Kubernetes CRD 位于 `crds/`，Helm 卸载不会删除它们，因此不会因 CRD 卡 Terminating 或级联删除导致重装失败；
- **卸载注意**：TektonConfig 由 post-install hook 创建、不在 release manifest 中，且带有 `tektonconfigs.operator.tekton.dev` finalizer；TektonInstallerSet 同样带 finalizer，均需 operator（存活时）处理。卸载前请先执行并等待完成：
  ```bash
  kubectl delete tektonconfig config
  kubectl delete tektoninstallerset --all
  ```
  再通过应用商店/helm 卸载；若已卡住，按上文「常见问题」移除对应 CR 的 finalizer；
- 与 Pixiu 已上架的 kube-prometheus-stack 配套：设置 `service.createServiceMonitor=true` 后由 Prometheus Operator 抓取 webhook 指标；
- Tekton Pipelines 下游镜像引用已改为 tag-only：SWR 同步时按 tag 维护即可（无需保留上游多架构索引 digest），但需保证 tag 内容与对应上游版本一致。
