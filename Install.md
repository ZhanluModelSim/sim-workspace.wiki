# 首次安装

在装好 Docker 的电脑上，按下面三步跑通第一个训练仿真。示例使用镜像自带的模型配置，无需下载模型权重或准备 NPU。

## 1. 拉取镜像

在电脑的终端运行。x86_64 和 ARM64（包括 Apple Silicon Mac）使用同一条命令，Docker 会自动选择架构。

```bash
docker pull ghcr.io/zhanlumodelsim/simplatform:0.1.0
```

## 2. 启动容器

在准备保存结果的目录运行下面的命令。它会创建名为 `sim-demo` 的容器并打开容器终端，把运行结果保存到电脑当前目录的 `sim-results` 文件夹。

```bash
docker run -it --name sim-demo --network host \
  -v "$PWD/sim-results:/sim-workspace/sim-platform/runs" \
  ghcr.io/zhanlumodelsim/simplatform:0.1.0 bash
```

## 3. 运行训练示例

在刚打开的**容器终端**运行以下命令。

```bash
sim-platform train examples/training/single.toml
```

完成后，在电脑上打开 `sim-results/training/l1/default/statistics/training.json`，即可查看仿真时延、吞吐和显存预算。

在容器中输入 `exit` 可退出。下次在电脑终端运行 `docker start -ai sim-demo` 即可回到这个容器。
