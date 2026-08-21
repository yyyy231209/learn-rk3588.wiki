# 环境准备 · Wiki

> Environment Setup — board requirements, system image, and the dependency table for every example.

## 🖥️ 开发板要求 Board Requirements

| 类别 | 要求 | 说明 |
| ---- | ---- | ---- |
| 主控 | RK3588 开发板（任意板卡厂商均可） | 内置 4×A76 + 4×A55 CPU、Mali-G610 GPU、6 TOPS NPU、8K VPU |
| 摄像头 | MIPI CSI 或 USB（UVC）摄像头 | 示例 02 必需；MIPI 画质与性能更优 |
| 散热 | 散热片 / 风扇 | 跑 05（GPU）、06（NPU）建议加装 |
| 网络 | 有线 / Wi-Fi | 装依赖、SSH 登录需要 |

## 💿 系统镜像 System Image

推荐使用 **Debian / Ubuntu 系统**（Rockchip 官方或板卡厂商提供的 SDK 镜像），内核必须带 RK3588 系列驱动，尤其要包含：

- 摄像头相关 V4L2 驱动与 ISP 驱动；
- VPU 编解码单元（MPP 依赖）；
- Mali GPU 驱动（OpenCL 依赖）；
- NPU 驱动（RKNN 依赖）。

烧录完成后用 `uname -a` 确认是 aarch64 内核，`lscpu` 能看到 8 核 ARM。

## 📋 各示例依赖总表 Dependency Table

| 示例 | 依赖 | 用途 | 安装方式 |
| ---- | ---- | ---- | ---- |
| 01 OpenCV | `build-essential`、`cmake`、`pkg-config`、`libopencv-dev` | 编译 + 图像处理 | `apt` |
| 02 V4L2 | 内核 V4L2 头文件（自带）、`v4l-utils` | 摄像头采集 + 调试 | `apt` |
| 03 MPP 解码 | `rockchip-mpp`（`rk_mpi.h` + `librockchip_mpp`） | 硬件解码（VPU） | 镜像自带 / 源码编译 |
| 04 MPP 编码 | `rockchip-mpp` + `ffmpeg` | 硬件编码 + 生成/校验测试流 | `apt` + MPP |
| 05 OpenCL | Mali 驱动（`libmali-x11/libOpenCL.so.1`）、`opencl-headers`、`clinfo` | GPU 并行计算 | 镜像自带 + `apt` |
| 06 NPU RKNN | RKNN Runtime（`librknnrt.so` + `rknn_api.h`） | NPU 推理 | 官方 SDK deb 包 |

## 🛠️ 安装命令 Install Commands

### 基础编译工具链（示例 01/03/04 通用）

```bash
sudo apt update
sudo apt install -y build-essential cmake pkg-config
```

### OpenCV（示例 01）

```bash
sudo apt install -y libopencv-dev
pkg-config --modversion opencv4   # 输出 4.x.y 即成功
```

### V4L2（示例 02）

```bash
sudo apt install -y v4l-utils
v4l2-ctl --list-devices                     # 列出摄像头节点
v4l2-ctl -d /dev/video0 --list-formats-ext  # 查看支持的格式/分辨率
```

### rockchip-mpp（示例 03 / 04）

MPP 在 Rockchip 官方镜像里通常自带，先验证头文件：

```bash
ls /usr/include/rockchip/rk_mpi.h
```

若不存在，则从 Rockchip 官方 MPP 源码编译安装（见各示例 README）。示例 04 额外装 `ffmpeg` 用于生成 / 校验测试流：

```bash
sudo apt install -y ffmpeg
```

### Mali OpenCL（示例 05）

驱动随镜像自带，补装 Khronos 头文件与查看工具：

```bash
sudo apt install -y opencl-headers clinfo
clinfo                       # 应列出 Mali GPU 的 OpenCL 平台与设备
ldconfig -p | grep OpenCL    # 确认 libOpenCL.so 存在
```

> 板端必须链接 `libmali-x11` 下的 `libOpenCL.so.1`（SONAME `libmali.so.1`）才能拿到 `clImportMemoryARM`；链到通用 ICD loader 会在运行时报缺符号，详见 [FAQ-and-Troubleshooting](FAQ-and-Troubleshooting)。

### librknnrt（示例 06）

RKNN Runtime 随 Rockchip 官方 SDK 提供：

```bash
sudo dpkg -i librknnrt_*.deb   # 版本号按实际 SDK 填写
ls /usr/lib/librknnrt.so       # 确认运行时库存在
```

> 模型转换还需在 PC 上装 RKNN-Toolkit2：`pip install rknn-toolkit2`，转换命令见 `docs/06-npu-rknn.md` 的「环境准备（PC 端：转换模型）」小节。

**回首页**：[Home](Home)
