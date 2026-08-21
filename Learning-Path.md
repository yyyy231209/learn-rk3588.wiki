# 学习路径

本页列出六篇教程的内容、前置关系，以及代码和文档所在位置。

## 六篇内容

| 编号 | 主题 | 内容 | 对应示例 | 教程文档 |
| ---- | ---- | ---- | ---- | ---- |
| 01 | OpenCV | 用开源视觉库读写、处理图像，建立「图像 = 像素内存块」的直觉 | `examples/01_opencv/` | `docs/01-opencv.md` |
| 02 | V4L2 | 用 Linux 视频框架从摄像头采集原始帧（YUV），掌握 mmap 零拷贝 | `examples/02_v4l2/` | `docs/02-v4l2.md` |
| 03 | MPP 解码 | 用 VPU 硬解 MJPEG 码流成 NV12 帧，理解 put packet / get frame 异步流水线 | `examples/03_mpp_decode/` | `docs/03-mpp-decode.md` |
| 04 | MPP 编码 | 解码的镜像：把 NV12 帧硬编成 H.264 码流 | `examples/04_mpp_encode/` | `docs/04-mpp-encode.md` |
| 05 | OpenCL | 用 Mali GPU 做通用并行计算，用 `clImportMemoryARM` 导入 DMA-BUF 实现零拷贝 | `examples/05_opencl/` | `docs/05-opencl.md` |
| 06 | NPU / RKNN | 在 6 TOPS NPU 上运行 YOLOv8 推理，组合采集、GPU 处理和 NPU 推理 | `examples/06_npu_rknn/` | `docs/06-npu-rknn.md` |

## 前置关系

建议按 **01 → 02 → 03 → 04 → 05 → 06** 顺序学习：

```
01 OpenCV      ── 先建立「图像就是一坨内存数据」的直觉
      │
02 V4L2        ── 学会从摄像头拿到原始帧（YUV 格式）
      │
03 MPP 解码    ── 理解视频 = 压缩的帧序列，学会硬解
      │
04 MPP 编码    ── 解码反过来，学会硬编（码流怎么来的）
      │
05 OpenCL      ── 换一种「并行」思路，用 GPU 做计算
      │
06 NPU / RKNN  ── 上 AI 推理，把前面学的串成完整应用
```

| 示例 | 前置 | 说明 |
| ---- | ---- | ---- |
| 01 OpenCV | C 基础 | 能看懂变量、函数、结构体、指针 |
| 02 V4L2 | 01 | 需要「图像是内存块」的直觉 |
| 03 MPP 解码 | 02 | 需要理解 YUV 原始帧 |
| 04 MPP 编码 | 03 | 编码是解码的镜像 |
| 05 OpenCL | C 基础（可先读 01 / 02 理解 DMA-BUF） | 各篇相对独立 |
| 06 NPU RKNN | 05（可选） | 组合采集、处理与推理链路 |

## 每篇示例与文档链接

| 示例 | 代码入口 | 教程 | 难度 |
| ---- | ---- | ---- | ---- |
| 01 | `examples/01_opencv/` | `docs/01-opencv.md` | 基础 |
| 02 | `examples/02_v4l2/` | `docs/02-v4l2.md` | 基础 |
| 03 | `examples/03_mpp_decode/` | `docs/03-mpp-decode.md` | 中级 |
| 04 | `examples/04_mpp_encode/` | `docs/04-mpp-encode.md` | 中级 |
| 05 | `examples/05_opencl/` | `docs/05-opencl.md` | 进阶 |
| 06 | `examples/06_npu_rknn/` | `docs/06-npu-rknn.md` | 进阶 |

每个示例目录都包含一份 `README`，记录该示例的编译命令、运行命令和常见问题，可与教程文档配合阅读。

## 延伸阅读

完成六个示例后，可继续阅读 `docs/best-practices.md`。该文档集中说明 dma-heap 内存分配、零拷贝流水线、缓冲池和异步事件驱动。

**回首页**：[Home](Home)
