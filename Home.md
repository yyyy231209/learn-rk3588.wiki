# RK3588 开发教程

本仓库用六个可运行示例介绍 OpenCV、V4L2、MPP 编解码、Mali GPU OpenCL 和 NPU RKNN。

---

## 页面导航

| 页面 | 内容 |
|---|---|
| [学习路径](Learning-Path) | 六篇教程的内容、依赖关系、代码与文档位置 |
| [快速开始](Quick-Start) | 六个示例的构建与运行顺序 |
| [环境准备](Environment-Setup) | 板卡要求、系统镜像、每个示例的依赖表与安装命令 |
| [常见问题与排查](FAQ-and-Troubleshooting) | 摄像头节点、编译报错、像素格式、OpenCL 链接、RKNN 推理错误 |

> 内容以仓库 `docs/` 教程与 `examples/` 示例代码为准。

---

## 仓库内容

RK3588 嵌入式 AI 开发教程：每个主题配一篇教程文档（`docs/`）和一套可独立编译运行的示例代码（`examples/`），两者按编号一一对应。

| 编号 | 主题 | 示例目录 |
|---|---|---|
| 01 | OpenCV 图像处理 | `examples/01_opencv` |
| 02 | V4L2 摄像头采集 | `examples/02_v4l2` |
| 03 | MPP 硬解（MJPEG） | `examples/03_mpp_decode` |
| 04 | MPP 硬编（H.264） | `examples/04_mpp_encode` |
| 05 | Mali GPU OpenCL | `examples/05_opencl` |
| 06 | NPU RKNN 推理 | `examples/06_npu_rknn` |

---

## 学习路径

1. 图像与采集：`docs/01-opencv.md` → `docs/02-v4l2.md`，说明图像处理和摄像头帧采集。
2. 编解码：`docs/03-mpp-decode.md` → `docs/04-mpp-encode.md`，说明 VPU 硬件解码和编码。
3. GPU/NPU：`docs/05-opencl.md` → `docs/06-npu-rknn.md`，学习 GPU 与 NPU 接口。
4. 工程实践：`docs/best-practices.md`（常见问题与性能实践）。

---

## 快速开始

以仓库 `README.md` 为准，示例均可在板端独立编译：

```bash
cd examples/01_opencv
mkdir -p build && cd build && cmake .. && make -j
```

---

## 许可

MIT。代码与文档可在许可证范围内学习、复刻和修改；问题与变更可通过 Issue 或 PR 提交。
