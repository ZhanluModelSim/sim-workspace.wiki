# 首次安装

从一台有 Docker 的主机开始，最后得到一份保存在宿主机上的训练结果。以下命令在**宿主机的同一个 Bash 会话**执行；分次执行的 AI 请保留变量的实际值。仿真命令通过 `docker exec` 在容器内运行。

## 1. 确认环境和目标镜像

运行 `docker version`，确认能看到 Server，再运行 `docker info --format '{{.OSType}}/{{.Architecture}}'`。当前发布面向 Linux x86_64（amd64）。若无法连接 Docker，先解决服务或访问权限。拉取需要网络，示例运行可以断网。

推荐使用公开的 `0.1.0` 镜像，可匿名拉取，内含训练、芯片和拓扑的配套 AI 技能。[GitHub Packages 镜像页](https://github.com/orgs/ZhanluModelSim/packages/container/package/simplatform)

```bash
VERSION=0.1.0
```

在同一会话运行下面的命令，按已核验的 digest 获取镜像。要复现旧版，可先将 `VERSION` 设为 `0.1.0-preview.1`。

```bash
resolve_image() {
  if [[ "$VERSION" == 0.1.0 ]]; then
    REF=ghcr.io/zhanlumodelsim/simplatform:0.1.0
    DIGEST=sha256:71b486671a0a4d7a46acc4b952024168a607c5011d05a4b948f7df41b0456617
    PLATFORM=linux/amd64
  elif [[ "$VERSION" == 0.1.0-preview.1 ]]; then
    REF=ghcr.io/zhanlumodelsim/simplatform:0.1.0-preview.1
    DIGEST=sha256:2ac074a1611dca6d1d30f0bd49d7c4501ea0a87208e23cfa9e0e61ffc4934821
    PLATFORM=linux/amd64
  else
    local record
    record=$(curl -fsSL "https://github.com/ZhanluModelSim/sim-platform/releases/download/$VERSION/publication.json") &&
    REF=$(jq -er --arg v "$VERSION" 'select(.tag == $v) | .reference | select(. == ("ghcr.io/zhanlumodelsim/simplatform:" + $v))' <<<"$record") &&
    DIGEST=$(jq -er '.digest | select(test("^sha256:[0-9a-f]{64}$"))' <<<"$record") &&
    PLATFORM=$(jq -er '.platform | strings | select(length > 0)' <<<"$record") || return 1
  fi
  IMAGE="${REF%:*}@$DIGEST"
}
resolve_image && {
  if [[ "$(docker image inspect --format '{{.Os}}/{{.Architecture}}' "$IMAGE" 2>/dev/null)" == "$PLATFORM" ]]; then
    printf '本机已有推荐镜像 %s (%s)\n' "$IMAGE" "$PLATFORM"
  else
    docker pull --platform "$PLATFORM" "$IMAGE"
  fi
}
```

本地命中完整仓库名、digest 和架构，或拉取成功后，继续创建容器。如果本机缺少镜像且拉取报 `context deadline exceeded`，请检查 Docker 服务访问 GHCR 的网络、DNS 和代理，恢复后重跑本节。宿主终端能打开 GitHub 或 GHCR 时，Docker 服务仍可能使用不同的网络配置。用户要求固定其他版本时，使用该发布对应的镜像引用、digest 和架构。

## 2. 创建容器

```bash
NAME=sim-demo
ROOT=/sim-workspace/sim-platform
docker ps -a --format '{{.Names}}  {{.Image}}  {{.Status}}'
```

若已有自己的 SIMPlatform 环境，请走[更新已有环境](https://github.com/ZhanluModelSim/sim-workspace/wiki/Update)。需要独立体验时，给 `NAME` 选一个未占用的名字。确认名称后启动具名容器：

```bash
docker run -d --name "$NAME" --platform "$PLATFORM" --pull never \
  --network none "$IMAGE" bash -c 'exec sleep infinity'
docker exec -w "$ROOT" "$NAME" bash /opt/sim-release/entrypoint.sh sim-platform --help
```

按 [AI 技能](https://github.com/ZhanluModelSim/sim-workspace/wiki/AI-Skills)检查这个容器有没有配套技能。旧镜像缺少技能时，记录这个状态，继续运行下面的 CLI 示例。

## 3. 运行并取出第一份结果

以下命令用于**新容器**。已有结果的容器请保留原输出，使用新容器做示例验证。

```bash
docker exec -w "$ROOT" "$NAME" bash /opt/sim-release/entrypoint.sh sim-platform train examples/training/single.toml --validate &&
docker exec -w "$ROOT" "$NAME" bash /opt/sim-release/entrypoint.sh sim-platform train examples/training/single.toml
```

预检通过后才会开始仿真。首次训练可能在容器内编译扩展。若执行失败，查看终端输出和容器中的 `/sim-workspace/sim-platform/runs/training/task.log`。成功后把结果导出到新建的宿主机目录，并检查统计文件：

```bash
OUT=$(mktemp -d "$PWD/sim-results.XXXXXX") &&
docker cp "$NAME:$ROOT/runs/training/." "$OUT/" &&
test -s "$OUT/l1/default/statistics/training.json" &&
printf '训练结果保存在 %s\n' "$OUT"
```

打开 `$OUT/l1/default/statistics/training.json`，读取时延、吞吐、静态显存和 `results.prediction_coverage`。有 miss 或 fail 时，在汇报数值的同时注明覆盖缺口；这些节点可按零耗时保留在依赖图中。示例使用 DeepSeek-V4 smoketest 和示例硬件，静态显存是预算值。

交付时给用户 `REF`、`DIGEST`、`NAME`、技能检查结果和 `OUT` 的绝对路径。下次可用 `docker exec -it 容器名 bash /opt/sim-release/entrypoint.sh bash` 进入，已停止的容器先用 `docker start 容器名`。输入实际容器名即可。
