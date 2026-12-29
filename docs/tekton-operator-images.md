# Tekton Operator 镜像列表

对应 Chart：`tekton-operator`

| 项 | 值 |
| --- | --- |
| Chart | [tektoncd/operator](https://github.com/tektoncd/operator)（Tekton 官方仓库 `charts/tekton-operator`） |
| Chart 版本 | **0.82.0**（仓库文件：`charts/tekton-operator-0.82.0.tgz`；Pixiu 同版本重打修订包） |
| appVersion | **v0.82.0** |
| 来源 | [tektoncd/operator GitHub Releases](https://github.com/tektoncd/operator/releases/tag/tekton-operator-0.82.0) 官方最新稳定 chart |
| Pixiu 默认调整 | 所有镜像（含下游 Tekton Pipelines v1.18.0 组件）替换为华为云 SWR mirror（`swr.cn-north-4.myhuaweicloud.com/pixiu-public/`，保留上游命名空间）；所有镜像引用只用 tag、**移除上游清单内置的 `@sha256` digest 固定**；`kubernetesMinVersion` 下调至 v1.28.0 以适配目标集群；默认 `controllers: "tektonconfig,tektonpipeline"`、`operator.autoInstallComponents: false`，chart 内置 `profile: lite` TektonConfig（仅 Pipelines），安装即用 |

## 默认会拉取的镜像

### Operator 自身镜像（Chart 渲染，4 个）

| 组件 | 原生镜像 | mirror 镜像 | 说明 |
| --- | --- | --- | --- |
| Operator | `ghcr.io/tektoncd/operator/operator-303303c315a48490ba6517859ef65b77:v0.82.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/operator-303303c315a48490ba6517859ef65b77:v0.82.0` | k8s 版本 operator 控制器 |
| Webhook | `ghcr.io/tektoncd/operator/webhook-f2bb711aa8f0c0892856a4cbf6d9ddd8:v0.82.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/webhook-f2bb711aa8f0c0892856a4cbf6d9ddd8:v0.82.0` | operator webhook |
| Webhook Proxy | `ghcr.io/tektoncd/operator/proxy-webhook-f6167da7bc41b96a27c5529f850e63d1:v0.82.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/proxy-webhook-f6167da7bc41b96a27c5529f850e63d1:v0.82.0` | `IMAGE_PIPELINES_PROXY` 注入 |
| Pruner (tkn) | `ghcr.io/tektoncd/plumbing/tkn:v20240913-fb9957bd48` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/tkn:v20240913-fb9957bd48` | `IMAGE_JOB_PRUNER_TKN` 注入 |

### 下游 Tekton Pipelines v1.18.0 镜像（operator 运行时安装，10 个）

operator v0.82.0 内置 Tekton Pipelines v1.18.0 发布清单，其中镜像原生地址带 `:v1.18.0@sha256:...` digest 固定。chart 通过 `operator.additionalEnvs` 内置下列 `IMAGE_PIPELINES_*` 逐镜像环境变量，将其统一覆盖为 SWR 的 **tag 引用（无 `@sha256`）**：

| 组件 / 容器或参数 | operator 环境变量 | 原生镜像（tag） | mirror 镜像（Chart 实际使用） |
| --- | --- | --- | --- |
| `tekton-pipelines-controller` 容器 | `IMAGE_PIPELINES_TEKTON_PIPELINES_CONTROLLER` | `ghcr.io/tektoncd/pipeline/controller-10a3e32792f33651396d02b6855a6e36:v1.18.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/controller-10a3e32792f33651396d02b6855a6e36:v1.18.0` |
| `tekton-pipelines-webhook` 容器 | `IMAGE_PIPELINES_WEBHOOK` | `ghcr.io/tektoncd/pipeline/webhook-d4749e605405422fd87700164e31b2d1:v1.18.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/webhook-d4749e605405422fd87700164e31b2d1:v1.18.0` |
| `tekton-events-controller` 容器 | `IMAGE_PIPELINES_TEKTON_EVENTS_CONTROLLER` | `ghcr.io/tektoncd/pipeline/events-a9042f7efb0cbade2a868a1ee5ddd52c:v1.18.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/events-a9042f7efb0cbade2a868a1ee5ddd52c:v1.18.0` |
| `tekton-pipelines-remote-resolvers` 容器 | `IMAGE_PIPELINES_CONTROLLER` | `ghcr.io/tektoncd/pipeline/resolvers-ff86b24f130c42b88983d3c13993056d:v1.18.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/resolvers-ff86b24f130c42b88983d3c13993056d:v1.18.0` |
| 参数 `-entrypoint-image` | `IMAGE_PIPELINES_ARG__ENTRYPOINT_IMAGE` | `ghcr.io/tektoncd/pipeline/entrypoint-bff0a22da108bc2f16c818c97641a296:v1.18.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/entrypoint-bff0a22da108bc2f16c818c97641a296:v1.18.0` |
| 参数 `-nop-image` | `IMAGE_PIPELINES_ARG__NOP_IMAGE` | `ghcr.io/tektoncd/pipeline/nop-8eac7c133edad5df719dc37b36b62482:v1.18.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/nop-8eac7c133edad5df719dc37b36b62482:v1.18.0` |
| 参数 `-sidecarlogresults-image` | `IMAGE_PIPELINES_ARG__SIDECARLOGRESULTS_IMAGE` | `ghcr.io/tektoncd/pipeline/sidecarlogresults-7501c6a20d741631510a448b48ab098f:v1.18.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/sidecarlogresults-7501c6a20d741631510a448b48ab098f:v1.18.0` |
| 参数 `-workingdirinit-image` | `IMAGE_PIPELINES_ARG__WORKINGDIRINIT_IMAGE` | `ghcr.io/tektoncd/pipeline/workingdirinit-0c558922ec6a1b739e550e349f2d5fc1:v1.18.0` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/workingdirinit-0c558922ec6a1b739e550e349f2d5fc1:v1.18.0` |
| 参数 `-shell-image` | `IMAGE_PIPELINES_ARG__SHELL_IMAGE` | `cgr.dev/chainguard/busybox:latest`（上游 release 按 digest 固定 `sha256:19f02276…`） | `crpi-0ecikjs9ylb2hqyo.cn-hangzhou.personal.cr.aliyuncs.com/pixiu-public/pixiu-shell:v2.0.2-beta.4` |
| 参数 `-shell-image-win` | `IMAGE_PIPELINES_ARG__SHELL_IMAGE_WIN` | `mcr.microsoft.com/powershell:nanoserver` | `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/powershell:nanoserver`（仅 Windows 节点使用，Linux 集群不会拉取） |

> - `IMAGE_PIPELINES_*` 变量名规则与 operator 一致：容器镜像为 `<容器名大写、- 转 _>`，启动参数为 `ARG__<参数名去 - 大写、- 转 _>`。
> - `TEKTON_REGISTRY_OVERRIDE`（chart `registry`）仍保留为 `swr.cn-north-4.myhuaweicloud.com/pixiu-public` 作为兜底：已在该前缀下的镜像不会被二次改写；未在表中覆盖的新增镜像仍会被改写为 SWR 前缀。
> - 修改 `IMAGE_PIPELINES_*` 环境变量不会自动刷新已生成的 `TektonInstallerSet`：全新安装直接生效；**已有安装升级 chart 后需手动刷新**（如 `kubectl delete tektoninstallerset <name>`，operator 会按新 env 重新生成），详见 tektoncd/operator AirGapImageConfiguration 文档。

## 原生镜像

上游原始镜像地址，可直接批量 pull 后重新 tag / push 到私有仓库：

```text
ghcr.io/tektoncd/operator/operator-303303c315a48490ba6517859ef65b77:v0.82.0
ghcr.io/tektoncd/operator/webhook-f2bb711aa8f0c0892856a4cbf6d9ddd8:v0.82.0
ghcr.io/tektoncd/operator/proxy-webhook-f6167da7bc41b96a27c5529f850e63d1:v0.82.0
ghcr.io/tektoncd/plumbing/tkn:v20240913-fb9957bd48
```

下游 Tekton Pipelines v1.18.0 原生镜像：

```text
ghcr.io/tektoncd/pipeline/controller-10a3e32792f33651396d02b6855a6e36:v1.18.0
ghcr.io/tektoncd/pipeline/webhook-d4749e605405422fd87700164e31b2d1:v1.18.0
ghcr.io/tektoncd/pipeline/events-a9042f7efb0cbade2a868a1ee5ddd52c:v1.18.0
ghcr.io/tektoncd/pipeline/resolvers-ff86b24f130c42b88983d3c13993056d:v1.18.0
ghcr.io/tektoncd/pipeline/entrypoint-bff0a22da108bc2f16c818c97641a296:v1.18.0
ghcr.io/tektoncd/pipeline/nop-8eac7c133edad5df719dc37b36b62482:v1.18.0
ghcr.io/tektoncd/pipeline/sidecarlogresults-7501c6a20d741631510a448b48ab098f:v1.18.0
ghcr.io/tektoncd/pipeline/workingdirinit-0c558922ec6a1b739e550e349f2d5fc1:v1.18.0
cgr.dev/chainguard/busybox:latest
mcr.microsoft.com/powershell:nanoserver
```

## 离线 / 私有仓库建议

1. 将上面 4 个 operator 镜像 push 到 `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/` 对应路径，tag 保持不变；tkn 使用语义 tag `v20240913-fb9957bd48`（其内容与官方 chart 原锁定的 digest `sha256:233de6c8...` 完全一致）；
2. 按 `controllers` 启用的组件，同步 Tekton 下游镜像到 SWR，路径规则为统一扁平到 `swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/<name>:<tag>`（不带上游 `pipeline/`、`chainguard/` 等命名空间段）；当前 `controllers: "tektonconfig,tektonpipeline"`（chart 内置 `profile: lite` TektonConfig，仅安装 Pipelines），需同步上表 10 个 Pipelines 镜像（Linux 集群可跳过 `powershell:nanoserver`）：
   - Tekton 组件：`swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/<name>:v1.18.0`（上游原生地址仍为 `ghcr.io/tektoncd/pipeline/<name>:v1.18.0`）；
   - Shell 镜像：`crpi-0ecikjs9ylb2hqyo.cn-hangzhou.personal.cr.aliyuncs.com/pixiu-public/pixiu-shell:v2.0.2-beta.4`（上游 `cgr.dev/chainguard/busybox:latest`）、`swr.cn-north-4.myhuaweicloud.com/pixiu-public/tektoncd/powershell:nanoserver`（上游 `mcr.microsoft.com/powershell:nanoserver`）；
3. Chart 包内 chart 自身镜像与 `IMAGE_PIPELINES_*` 变量均已指向 SWR 且为 tag 引用（无 `@sha256`），`helm template` 渲染验证全部指向 SWR；
4. 若集群无 Tekton CRD，需保持 `installCRDs: true`（首次安装），否则 webhook 会因 CRD 未就绪而 CrashLoop。

## 备注

- `kubernetesMinVersion` 默认为 v1.34.0（该 operator 版本 vendored 的 knative/pkg 最低要求），Pixiu 包下调为 v1.28.0 以适配 1.28.x 集群；生产集群若版本 ≥1.34 可按需调回。
- `installCRDs` 本包已内置为 true（首次安装自动装 CRD，避免 webhook CrashLoop）；卸载 chart 时会级联删除所有 Tekton 资源，需谨慎。
- 上游 release 清单里下游镜像均为 `:tag@sha256:<digest>` 多架构索引引用；本包通过 `IMAGE_PIPELINES_*` 覆盖为 tag-only 的 SWR 地址，因此同步到 SWR 时只需保证对应 tag 内容与上游一致即可，无需保留多架构索引 digest。
