# 更新已有环境

拉取镜像不会改变现有容器。切换新版时会从新镜像创建容器，旧容器可写层中的文件仍在旧容器里，新容器不会自动继承。若已是推荐镜像，继续使用原容器即可。以下命令在宿主机 Bash 执行，可从任何目录开始。

## 1. 找到用户正在使用的环境

```bash
docker ps -a --format '{{.Names}}  {{.Image}}  {{.Status}}'
```

结合容器名、镜像和工作目录识别已有环境。若有多个可能的工作容器，请用户指定。将下面的 `sim-demo` 改成实际名称：

```bash
OLD=sim-demo
docker inspect "$OLD" --format '原镜像={{.Config.Image}} 工作目录={{.Config.WorkingDir}} 状态={{.State.Status}}'
docker inspect "$OLD" --format '{{range .Mounts}}{{println .Type .Name .Source "->" .Destination "rw=" .RW}}{{end}}'
OLD_ID=$(docker inspect --format '{{.Image}}' "$OLD")
docker image inspect --format '{{json .RepoDigests}}' "$OLD_ID"
docker diff "$OLD"
```

挂载列表说明哪些数据在宿主机或卷里；`docker diff` 帮助找到容器可写层里的改动。两处都要检查，尤其是自定义 TOML、chip／topo、修改过的源码和历史结果。没有旧容器时转到[首次安装](https://github.com/ZhanluModelSim/sim-workspace/wiki/Install)。

## 2. 比较目标版本

按[首次安装第 1 节](https://github.com/ZhanluModelSim/sim-workspace/wiki/Install)拉取推荐镜像。将下面的 `IMAGE` 设为刚拉取的完整镜像名，然后用临时容器比较新旧环境实际选用的架构镜像。这样，从原 x86_64 单架构标签切换到共享标签时，也能识别出相同的 x86_64 镜像。

```bash
IMAGE=ghcr.io/zhanlumodelsim/simplatform:0.1.0
image_identity() {
  local digest
  digest=$(docker container inspect --format '{{with .ImageManifestDescriptor}}{{.Digest}}{{end}}' "$1" 2>/dev/null)
  if [[ -n "$digest" ]]; then
    printf '%s\n' "$digest"
  else
    docker container inspect --format '{{.Image}}' "$1"
  fi
}
PROBE=$(docker create --pull never "$IMAGE") && {
  OLD_IMAGE=$(image_identity "$OLD") && TARGET_IMAGE=$(image_identity "$PROBE") &&
    printf '现有容器的镜像 %s\n目标镜像       %s\n' "$OLD_IMAGE" "$TARGET_IMAGE"
  docker rm "$PROBE" >/dev/null
}
```

两者相同时，现有容器已使用目标镜像。保留容器内的修改，按需做[技能检查](https://github.com/ZhanluModelSim/sim-workspace/wiki/AI-Skills)，报告“已是目标镜像”和原结果位置即可。容器里的手动修改可以与基础镜像同时存在。

## 3. 有新版时，先决定哪些数据要带过去

按第 1 节的挂载和改动清单，向用户说明发现了什么、原件在哪里、准备如何处理。用户已指定迁移范围时按该范围执行；范围不明确时，集中确认哪些任务要在新版继续、哪些历史结果要归档或继续读取。等待确认期间，可用独立容器和镜像自带示例验证新版。

| 旧环境中的内容 | 切换新版时怎么处理 |
| --- | --- |
| 任务 TOML、chip／topo、脚本和继续任务所需的快照 | 成套复制选中的文件，保留相对目录关系；核对绝对路径与输出目录，再用新版 CLI 预检。 |
| 已完成任务的结果、日志、Trace | 默认保留原件。仅需留档时导出到宿主机；需要在新版查看或重评时，只带入选中的运行目录或快照，给新任务使用独立输出目录。 |
| 已导出的宿主机文件、bind mount 或 Docker 卷 | 宿主机文件和卷仍在原处。需要新版访问时，在创建新容器时显式挂载对应宿主路径或原卷名及容器目标路径。验证时历史输入用只读挂载，需要写入的配置或结果用独立副本。 |
| 旧容器内改过的源码、加装的包、改过的技能 | 留存差异和版本，按需适配。整目录覆盖新版平台源码或 Python 环境会破坏新版的配套关系。宿主 AI 的技能留在宿主机，按新版镜像单独核对。 |

## 4. 验证新版和用户任务

1. 选一个新目录保存新版结果，按[首次安装第 2、3 节](https://github.com/ZhanluModelSim/sim-workspace/wiki/Install)建容器并跑通示例，把命令中的 `--name sim-demo` 换成未占用的名字，例如 `--name sim-demo-next`。保持新容器运行，在另一个宿主机终端执行下面的迁移命令。
2. 例如用户选中的完整案例位于旧容器 `/work/my-case/`，可用下面的命令先备份到宿主机，再导入新容器。核对实际源目录、配置名、目标目录及所有引用；若旧任务仍在写入文件，等写入完成后再复制。

```bash
OLD=sim-demo        # 换成第 1 节选定的旧容器名
NAME=sim-demo-next   # 换成刚创建的新容器名
ROOT=/sim-workspace/sim-platform
SAVE=$(mktemp -d "$PWD/sim-migration.XXXXXX") &&
docker cp "$OLD:/work/my-case" "$SAVE/my-case" &&
docker exec "$NAME" test ! -e /sim-user-case &&
docker cp "$SAVE/my-case" "$NAME:/sim-user-case" &&
docker exec -w /sim-workspace/sim-platform "$NAME" bash /opt/sim-release/entrypoint.sh sim-platform train /sim-user-case/task.toml --validate
```

核对已选文件在目标位置可读；对要归档的历史结果比较文件清单、大小或校验和。区分“镜像示例跑通”和“用户配置预检通过”，只有实际运行了用户任务才报告其运行结果。交付时列出新旧容器、备份目录、已迁移项目、仍在旧环境中的数据及新版技能状态。清理旧容器或卷须由用户另行确认。

若新版验证失败，保留新容器用于诊断，继续使用原容器和原结果。通过本 Wiki 创建的旧容器可以用 `docker start "$OLD"` 后接 `docker exec -it "$OLD" bash /opt/sim-release/entrypoint.sh bash` 再进入；其他方式创建的容器沿用原启动方法。
