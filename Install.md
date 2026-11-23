# 首次安装

从一台有 Docker 的主机开始，最后得到一份保存在宿主机上的训练结果。以下命令在**宿主机的同一个 Bash 会话**执行；分次执行的 AI 请保留变量的实际值。仿真命令通过 `docker exec` 在容器内运行。

## 1. 确认环境和目标镜像

运行 `docker version`，确认能看到 Server，再运行 `docker info --format '{{.OSType}}/{{.Architecture}}'`。当前发布面向 Linux x86_64（amd64）。若无法连接 Docker，先解决服务或访问权限。拉取需要网络，示例运行可以断网。

本页是公开 Wiki 的镜像版本入口。下列值对应平台已发布的预览镜像，可匿名拉取。按 digest 拉取会固定到这次发布；“更新已有环境”也以这里的目标为准。发布维护者在新镜像公开后，按正式发布记录一并更新下面三项。

```bash
REF=ghcr.io/zhanlumodelsim/simplatform:0.1.0-preview.1
DIGEST=sha256:2ac074a1611dca6d1d30f0bd49d7c4501ea0a87208e23cfa9e0e61ffc4934821
PLATFORM=linux/amd64
IMAGE="${REF%:*}@$DIGEST"
docker pull --platform "$PLATFORM" "$IMAGE"
```

拉取成功后继续。用户要求固定其他版本时，使用该发布对应的镜像引用、digest 和架构。

## 2. 创建容器

```bash
NAME=sim-demo
ROOT=/sim-workspace/sim-platform
docker ps -a --format '{{.Names}}  {{.Image}}  {{.Status}}'
```

若已有自己的 SIMPlatform 环境，请走[更新已有环境](https://github.com/ZhanluModelSim/sim-workspace/wiki/Update)。需要独立体验时，给 `NAME` 选一个未占用的名字。确认名称后启动具名容器：

```bash
docker run -d --name "$NAME" --platform "$PLATFORM" --pull never \
  --network none --entrypoint bash "$IMAGE" -lc 'exec sleep infinity'
docker exec -w "$ROOT" "$NAME" sim-platform --help
```

按 [AI 技能](https://github.com/ZhanluModelSim/sim-workspace/wiki/AI-Skills)检查这个容器有没有配套技能。旧镜像缺少技能时，记录这个状态，继续运行下面的 CLI 示例。

## 3. 运行并取出第一份结果

以下命令用于**新容器**。已有结果的容器请保留原输出，使用新容器做示例验证。

```bash
docker exec -w "$ROOT" "$NAME" sim-platform train examples/training/single.toml --validate &&
docker exec -w "$ROOT" "$NAME" sim-platform train examples/training/single.toml
```

预检通过后才会开始仿真。首次训练可能在容器内编译扩展。若执行失败，查看终端输出和容器中的 `/sim-workspace/sim-platform/runs/training/task.log`。成功后把结果导出到新建的宿主机目录，并检查统计文件：

```bash
OUT=$(mktemp -d "$PWD/sim-results.XXXXXX") &&
docker cp "$NAME:$ROOT/runs/training/." "$OUT/" &&
test -s "$OUT/l1/default/statistics/training.json" &&
printf '训练结果保存在 %s\n' "$OUT"
```

打开 `$OUT/l1/default/statistics/training.json`，读取时延、吞吐、静态显存和 `results.prediction_coverage`。有 miss 或 fail 时，在汇报数值的同时注明覆盖缺口；这些节点可按零耗时保留在依赖图中。示例使用 DeepSeek-V4 smoketest 和示例硬件，静态显存是预算值。

交付时给用户 `REF`、`DIGEST`、`NAME`、技能检查结果和 `OUT` 的绝对路径。下次可用 `docker exec -it 容器名 bash` 进入，已停止的容器先用 `docker start 容器名`。输入实际容器名即可。
