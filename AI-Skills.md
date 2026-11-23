# 为 AI 准备 SIMPlatform 技能

用户使用一个技能 `sim-platform`。其中 **train** 用于训练选参、预检和结果比较，**chip** 用于芯片建模，**topo** 用于网络拓扑建模。技能安装在 AI 客户端运行的一侧；仿真、硬件校验和配套 Python 脚本在 SIMPlatform 容器中执行。

## 1. 检查发布镜像里的配套技能

在宿主机 Bash 中，将 `NAME` 设为安装或更新时选定的**运行中**容器名，然后执行：

```bash
SKILL=/sim-workspace/sim-platform/.agents/skills/sim-platform
docker exec "$NAME" sh -ec '
  cd "$1"
  for file in SKILL.md references/train.md references/chip.md references/topo.md scripts/training_options.py scripts/inspect_topology.py; do
    test -r "$file" || { echo "缺少 $file"; exit 1; }
  done
' sh "$SKILL"
```

若报告容器未启动或 Docker 不可用，先恢复容器访问再检查。若目录缺失，核对所用镜像版本。已发布的 `0.1.0-preview.1` 早于统一技能，该版用户可直接完成[最小训练示例](https://github.com/ZhanluModelSim/sim-workspace/wiki/Install)，技能状态记为“当前镜像未提供”。主线合入技能后，已发布镜像的内容仍固定在它自己的源码提交。要使用与镜像配套的统一技能，从[更新已有环境](https://github.com/ZhanluModelSim/sim-workspace/wiki/Update)检查是否有包含该目录的新发布。

## 2. 让自己的 AI 加载整个目录

**AI 在宿主机运行。** 先按当前客户端的技能发现方式选定项目级或用户级技能父目录，把它的绝对路径设为 `CLIENT_SKILLS_DIR`。选择的是 AI 客户端能读取的位置，用户无需下载源码。对通过上一节检查的容器执行：

```bash
: "${CLIENT_SKILLS_DIR:?请先设置本客户端的技能父目录}"
STAGE=$(mktemp -d) &&
docker cp "$NAME:$SKILL" "$STAGE/sim-platform" &&
mkdir -p "$CLIENT_SKILLS_DIR"
```

先检查 `$CLIENT_SKILLS_DIR/sim-platform`。首次安装且目标不存在时执行：

```bash
test ! -e "$CLIENT_SKILLS_DIR/sim-platform" &&
test ! -L "$CLIENT_SKILLS_DIR/sim-platform" &&
cp -R "$STAGE/sim-platform" "$CLIENT_SKILLS_DIR/"
```

更新已有技能时，用 `diff -ru "$CLIENT_SKILLS_DIR/sim-platform" "$STAGE/sim-platform"` 比较。内容相同可复用；有差异时先保留原目录副本，确认哪些是用户修改，再切换到配套版本。若客户端中还有历史技能，先验证统一入口，再由用户决定是否清理。

**AI 在容器里运行。** 优先检查客户端是否已经发现 `$SKILL/SKILL.md`；如需安装，把整个 `$SKILL` 目录复制到该客户端识别的技能父目录，已有副本沿用上述比较和保留步骤。支持显式读取文件的客户端也可直接加载这个路径。

## 3. 验证能发现、能执行

按客户端要求刷新或重开会话，让 AI 从其实际加载位置读出技能名、train／chip／topo 三个流程及两个脚本位置。若客户端只支持显式读取，报告加载路径即可。宿主 AI 可用以下命令，在容器内验证脚本入口：

```bash
docker exec -w /sim-workspace/sim-platform "$NAME" bash /opt/sim-release/entrypoint.sh python "$SKILL/scripts/training_options.py" --help &&
docker exec -w /sim-workspace/sim-platform "$NAME" bash /opt/sim-release/entrypoint.sh python "$SKILL/scripts/inspect_topology.py" --help
```

交付时写明容器名、技能来源、客户端加载位置和验证结果。之后用户可以直接说：“用 sim-platform 的 train 流程帮我比较两组训练配置”，或“按这份规格书建 chip，再按接线图建 topo”。
