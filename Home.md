# SIMPlatform 使用指南

用发布镜像运行大模型训练与推理仿真，得到时延、吞吐、静态显存预算和算子统计。源码、Python 包和示例都在镜像里。准备一台能运行 Linux 容器的 x86_64 或 ARM64 Docker 主机即可，无需克隆仓库、下载模型权重或准备 NPU。

| 我想做什么 | 从哪里开始 |
| --- | --- |
| 第一次用，拿到第一份训练结果 | [首次安装](https://github.com/ZhanluModelSim/sim-workspace/wiki/Install) |
| 已有环境，检查新版并保留原来的工作 | [更新已有环境](https://github.com/ZhanluModelSim/sim-workspace/wiki/Update) |
| 给自己的 AI 安装、更新或检查统一的 `sim-platform` 技能 | [AI 技能](https://github.com/ZhanluModelSim/sim-workspace/wiki/AI-Skills) |

## 把这一句发给 AI

**首次安装**

> 请根据 https://github.com/ZhanluModelSim/sim-workspace/wiki/Home 帮我安装并准备好 SIMPlatform，检查配套 AI 技能，跑通最小训练示例，告诉我结果在哪里。

**检查更新**

> 请根据 https://github.com/ZhanluModelSim/sim-workspace/wiki/Home 帮我更新 SIMPlatform，保留我的配置、结果和本地修改。告诉我是否有新版、技能是否可用，以及下次如何继续使用。

收到安装请求的 AI 请执行“首次安装”页，收到更新请求请从“更新已有环境”页识别旧容器。两页都给出了运行和验收步骤。完成后报告实际镜像版本及 digest、容器名、技能状态和结果位置；若某一步受阻，说明已完成的部分和具体原因。首次体验使用示例硬件，结果用于了解流程。
