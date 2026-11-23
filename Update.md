# 更新已有环境

保留现有容器，先判断是否已有目标镜像。确有新版时，在单独的容器里跑通示例，再带入用户自己的配置。以下命令在宿主机 Bash 执行，可从任何目录开始。

## 1. 找到用户正在使用的环境

```bash
docker ps -a --format '{{.Names}}  {{.Image}}  {{.Status}}'
```

结合容器名、镜像和工作目录识别已有环境。若有多个可能的工作容器，请用户指定。将下面的 `sim-demo` 改成实际名称：

```bash
OLD=sim-demo
docker inspect "$OLD" --format '原镜像={{.Config.Image}} 工作目录={{.Config.WorkingDir}} 状态={{.State.Status}}'
docker inspect "$OLD" --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
OLD_ID=$(docker inspect --format '{{.Image}}' "$OLD")
docker image inspect --format '{{json .RepoDigests}}' "$OLD_ID"
docker diff "$OLD"
```

挂载列表说明哪些数据在宿主机或卷里；`docker diff` 帮助找到容器可写层里的改动。两处都要检查，尤其是自定义 TOML、chip／topo、修改过的源码和历史结果。没有旧容器时转到[首次安装](https://github.com/ZhanluModelSim/sim-workspace/wiki/Install)。

## 2. 比较目标版本

执行[首次安装第 1 节](https://github.com/ZhanluModelSim/sim-workspace/wiki/Install)取得 Wiki 推荐的版本，按 digest 复用本机镜像或拉取缺少的镜像，沿用该节的 `REF`、`DIGEST`、`PLATFORM` 和 `IMAGE`。在同一 Docker 主机上比较两个**镜像 ID**：

```bash
TARGET_ID=$(docker image inspect --format '{{.Id}}' "$IMAGE")
printf '现有容器的镜像 %s\n目标镜像       %s\n' "$OLD_ID" "$TARGET_ID"
```

两者相同时，现有容器已使用目标镜像。保留容器内的修改，按需做[技能检查](https://github.com/ZhanluModelSim/sim-workspace/wiki/AI-Skills)，报告“已是目标镜像”和原结果位置即可。容器里的手动修改可以与基础镜像同时存在。

## 3. 在新容器验证并迁移

1. 选一个未占用的新名字，例如 `sim-demo-next`。照[首次安装第 2、3 节](https://github.com/ZhanluModelSim/sim-workspace/wiki/Install)执行，将其中的 `NAME=sim-demo` 替换为新名称。先用镜像自带配置运行，保留导出的独立结果目录。
2. 对照挂载列表和旧容器的改动，找出用户实际使用的文件。保留旧容器、挂载和技能副本。需要迁移的配置先复制到新目录，连同相对引用的硬件文件按原目录关系放好。新容器的测试输出使用独立目录。历史结果可以留在原处，或用 `docker cp` 单独归档。
3. 例如用户配置实际位于旧容器的 `/work/my-case/`，可用下面的命令迁移到新容器。执行前核对源目录、配置名、输出位置和所有路径引用，并确认目标目录尚未使用：

```bash
SAVE=$(mktemp -d "$PWD/sim-migration.XXXXXX") &&
docker cp "$OLD:/work/my-case" "$SAVE/my-case" &&
docker cp "$SAVE/my-case" "$NAME:/tmp/my-case" &&
docker exec -w /sim-workspace/sim-platform "$NAME" bash /opt/sim-release/entrypoint.sh sim-platform train /tmp/my-case/task.toml --validate
```

旧容器里修改过的源码另存并列出差异，按需适配新版。保留旧配置预检结果以及[新容器的技能检查结果](https://github.com/ZhanluModelSim/sim-workspace/wiki/AI-Skills)。报告新旧容器名、目标版本及 digest、示例结果目录、迁移的文件和仍需处理的差异。

若新版验证失败，保留新容器用于诊断，继续使用原容器和原结果。通过本 Wiki 创建的旧容器可以用 `docker start "$OLD"` 后接 `docker exec -it "$OLD" bash /opt/sim-release/entrypoint.sh bash` 再进入；其他方式创建的容器沿用原启动方法。
