# 快速开始 · Wiki

> Quick Start — from unboxing your RK3588 board to running all six examples in order.

## 📦 拿到板子后第一步 First Steps

拿到一块 RK3588 开发板后，按下面四步把环境跑起来：

| 步骤 | 做什么 | 说明 |
| ---- | ---- | ---- |
| 1. 烧录系统 | 给板子写入 Debian / Ubuntu 镜像（Rockchip 官方或板卡厂商提供的 SDK 镜像） | 内核自带 RK3588 系列驱动 |
| 2. 联网 | 接网线或配 Wi-Fi，保证板子能上网 | 安装依赖需要网络 |
| 3. SSH 登录 | 从电脑 `ssh <用户名>@<板子IP>` 登录 | 之后的命令都在板子上执行 |
| 4. 确认硬件 | 插好 MIPI CSI 或 USB 摄像头（示例 02 需要） | 跑 GPU / NPU 示例建议加散热片或风扇 |

> 没有板子也能先跑示例 01（OpenCV）练手；02 / 03 / 04 / 05 / 06 依赖 RK3588 板端硬件（V4L2 摄像头、VPU、Mali GPU 的 `clImportMemoryARM`、NPU）。

## 📥 克隆仓库 Clone the Repository

在工作机或板子上克隆仓库并进入目录：

```bash
git clone https://github.com/yyyy231209/learn-rk3588.git
cd learn-rk3588
```

> 仓库结构：`docs/` 是中文教程，`examples/` 是可编译示例，两者按编号一一对应。

## 🚀 构建并运行示例 01 Build & Run Example 01

示例 01 只用 OpenCV，依赖最少，是验证环境是否就绪的最快方式：

```bash
# 1. 安装依赖
sudo apt update
sudo apt install -y build-essential cmake pkg-config libopencv-dev
pkg-config --modversion opencv4   # 输出 4.x.y 即成功

# 2. 编译
cd examples/01_opencv
mkdir -p build && cd build
cmake ..
make -j$(nproc)

# 3. 运行：先生成测试图，再处理它
./opencv_demo --make-sample sample.jpg
./opencv_demo sample.jpg
```

运行后在当前目录生成四张结果图，用 `scp` 拉到电脑查看：

```bash
# 在电脑上执行
scp <用户名>@<板子IP>:/path/to/output_img_edge.jpg .
```

生成的文件：`output_img_gray.jpg`（灰度）、`output_img_blur.jpg`（高斯模糊）、`output_img_edge.jpg`（Canny 边缘检测）、`output_img_annotated.jpg`（画框标注）。

## 🗺️ 按顺序学完 6 个示例 Working Through the Six Examples

建议严格按 **01 → 06** 顺序，每一篇都「读文档 → 编译 → 运行 → 改参数玩一玩」：

| 顺序 | 示例 | 可执行文件 | 一句话验收 |
| ---- | ---- | ---- | ---- |
| 01 | OpenCV 图像处理 | `opencv_demo` | 读出 `output_img_*.jpg` |
| 02 | V4L2 摄像头采集 | `v4l2_capture` | 采出 `frame_0000.jpg` … |
| 03 | MPP 硬解码 | `mpp_decode` | `test.jpg` → `out.yuv`（NV12） |
| 04 | MPP 硬编码 | `mpp_encode_demo` | `*.yuv` → `output.h264` |
| 05 | OpenCL 并行计算 | `opencl_demo` | 输出 `output.yuv` 变亮且灰度 |
| 06 | NPU RKNN 推理 | `rknn_demo` | 打印检测框、类别与置信度 |

六个示例的构建流程完全一致（进入示例目录 → `cmake ..` → `make -j$(nproc)`），差异只在依赖与运行参数。逐篇的依赖与安装命令见 [Environment-Setup](Environment-Setup)，学习顺序与前置关系见 [Learning-Path](Learning-Path)，报错先查 [FAQ-and-Troubleshooting](FAQ-and-Troubleshooting)。

**回首页**：[Home](Home)
