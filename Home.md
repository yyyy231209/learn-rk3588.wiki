# RK3588 开发教程 · Wiki

> **Learn RK3588 — 从零到一的嵌入式 AI 视觉开发教程**
> OpenCV / V4L2 / MPP 编解码 / Mali GPU OpenCL / NPU RKNN，六个可运行示例。

---

## 📑 本 Wiki 导航 / Wiki Navigation

| 页面 | 内容 |
|---|---|
| [📚 学习路径 Learning-Path](Learning-Path) | 六篇教程讲什么、依赖关系、代码与文档位置 |
| [🚀 快速开始 Quick-Start](Quick-Start) | 从开箱 RK3588 到按顺序跑通六个示例 |
| [🖥️ 环境准备 Environment-Setup](Environment-Setup) | 板卡要求、系统镜像、每个示例的依赖表 |
| [❓ 常见问题与排查 FAQ-and-Troubleshooting](FAQ-and-Troubleshooting) | 摄像头节点、编译报错、像素格式、OpenCL 链接、RKNN 推理错误 |

> 内容以仓库 `docs/` 教程与 `examples/` 示例代码为准。

---

## 这是什么 / What This Is

一套面向**小白友好**的 RK3588 开发教程：每个知识点配一篇图文教程 + 一个可独立编译运行的示例代码，从「读懂每一行代码」出发，真正让需要的人照着做就能复现。

| 编号 | 主题 | 示例目录 |
|---|---|---|
| 01 | OpenCV 图像处理 | `examples/01_opencv` |
| 02 | V4L2 摄像头采集 | `examples/02_v4l2` |
| 03 | MPP 硬解（MJPEG） | `examples/03_mpp_decode` |
| 04 | MPP 硬编（H.264） | `examples/04_mpp_encode` |
| 05 | Mali GPU OpenCL | `examples/05_opencl` |
| 06 | NPU RKNN 推理 | `examples/06_npu_rknn` |

---

## 学习路径 / Learning Path

1. **入门**：`docs/01-opencv.md` → `docs/02-v4l2.md`，先把「图像从哪来」走通。
2. **编解码**：`docs/03-mpp-decode.md` → `docs/04-mpp-encode.md`，理解 VPU 硬解硬编。
3. **GPU/NPU**：`docs/05-opencl.md` → `docs/06-npu-rknn.md`，进入硬件加速核心。
4. **进阶**：`docs/best-practices.md`（零拷贝、性能、踩坑合集）。

---

## 快速开始 / Quick Start

以仓库 `README.md` 为准，示例均可在板端独立编译：

```bash
cd examples/01_opencv
mkdir -p build && cd build && cmake .. && make -j
```

---

## 许可 / License

MIT。代码与文档可自由学习、复刻、修改，欢迎提交 Issue / PR。
