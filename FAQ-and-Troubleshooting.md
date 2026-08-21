# 常见问题与排查 · Wiki

> FAQ & Troubleshooting — camera nodes, build errors, MJPEG/pixel formats, OpenCL linking, and RKNN inference errors.

## 📷 摄像头节点 Camera Nodes

| 现象 | 原因 | 解决 |
| ---- | ---- | ---- |
| `open` 返回 -1，`Permission denied` | 当前用户不在 `video` 组 | `sudo usermod -aG video $USER` 后重新登录 |
| `open` 返回 -1，设备不存在 | 摄像头没接好 / 节点名不对 | `v4l2-ctl --list-devices` 确认节点；MIPI 相机检查排线 |
| 设置 1280×720 后实际不是 | 驱动不支持，被裁剪 | 读回 `fmt.fmt.pix.width/height`，或用 `--list-formats-ext` 看支持列表 |
| 采几帧就停了 | 忘了 QBUF 还帧，队列耗尽 | 每个 `VIDIOC_DQBUF` 后必须对应一个 `VIDIOC_QBUF` |
| 帧率上不去 / 卡顿 | buffer 太少，流水线断流 | 增大 buffer 数（4→8），处理逻辑尽快还帧 |

排查顺序：先 `v4l2-ctl --list-devices` 找到正确节点 → 再 `--list-formats-ext` 看支持格式 → 最后确认权限。

## 🔧 编译报错 Build Errors

| 现象 | 原因 | 解决 |
| ---- | ---- | ---- |
| `fatal error: opencv2/opencv.hpp: No such file` | 缺 OpenCV 开发头文件 | `sudo apt install libopencv-dev` |
| 链接报 `undefined reference`（OpenCV） | 没链 OpenCV 库 | 用 `pkg-config --libs opencv4` 带链接参数 |
| 编译找不到 `rk_mpi.h` | 缺 MPP 开发头文件 | 安装 / 源码编译 rockchip-mpp 的 dev 包 |
| 链接找不到 `mpp_create` | 缺 MPP 库 | 链接 `-lrockchip_mpp` |
| 链接报缺 `clImportMemoryARM` | 链到通用 ICD loader（ocl-icd），不是 Mali 驱动库 | 链 `libmali-x11/libOpenCL.so.1`（SONAME `libmali.so.1`） |
| 链接报缺 `rknn_api` 相关符号 | 缺 RKNN Runtime | 安装 `librknnrt`，链接 `-lrknnrt` |

> 通用判断：报 `No such file` 是缺头文件（装 dev 包）；报 `undefined reference` 是缺库（补 `-l` 或 `pkg-config` 链接参数）。

## 🎞️ MJPEG 与像素格式 MJPEG & Pixel Formats

| 现象 | 原因 | 解决 |
| ---- | ---- | ---- |
| 取到的帧是绿的 / 花的 | 像素格式不匹配 | 确认 `pixelformat` 与实际一致，预览时 `-pixel_format` 写对 |
| 保存的 `.jpg` 打不开 | 实际采集格式不是 MJPG | 看启动日志的「实际格式」，或强制换 YUYV / NV12 |
| 解码画面「斜着 / 错位」 | 忽略了 stride（行步长） | 用 `mpp_frame_get_hor_stride`，按行拷贝有效宽度 |
| 解码输出花屏 | 像素格式假设错误（NV12 vs YUYV） | 确认 `MPP_FMT_YUV420SP`（NV12）与预览参数一致 |
| 编码画面斜 / 花 | 输入帧 stride 与编码配置不一致 | `prep:hor_stride` 与实际数据一致，UV 平面偏移算对 |
| 编码输出码流不完整 | 没发 EOS，尾部码流没吐出来 | 喂带 EOS 的空帧，继续取 packet 到空 |

> NV12 是「Y 平面 + 交错 UV 平面」，UV 每行是 `width` 字节；用 ffplay 预览时写 `-pixel_format nv12`，尺寸用程序打印的实际宽高。

## 🖥️ OpenCL 链接 OpenCL Linking

| 现象 | 原因 | 解决 |
| ---- | ---- | ---- |
| `clGetPlatformIDs` 返回 0 个平台 | Mali 驱动未加载 / 缺 OpenCL 实现 | `clinfo` 排查，确认镜像带 GPU 驱动 |
| 程序能跑但非常慢 | 选到了 CPU 设备 | 获取设备时指定 `CL_DEVICE_TYPE_GPU` |
| 链接 / 运行报缺 `clImportMemoryARM` | 链到通用 ICD loader，不是 Mali 驱动库 | 必须链 `libmali-x11/libOpenCL.so.1`；`clImportMemoryARM` 是 ARM 私有扩展，只有 Mali 驱动库才有 |
| `clImportMemoryARM` 返回 `CL_INVALID_VALUE` | 属性或 fd 参数写错 | 属性含 `CL_IMPORT_TYPE_DMA_BUF_ARM`；fd 传 `&fd`（指针） |
| `clBuildProgram` 失败无输出 | 没打印编译日志 | `clGetProgramBuildInfo` 取 `CL_PROGRAM_BUILD_LOG` |
| 结果没变化 | 忘了 `clFinish` 同步 | GPU 完成后才读结果，或加事件同步 |

> 示例 05 的 `CMakeLists.txt` 已优先查找 `libmali-x11` 下的 `libOpenCL.so.1` 并设 RPATH，找不到才回退通用 OpenCL——板端运行务必走 Mali 库。

## 🧠 RKNN 推理报错 RKNN Inference Errors

| 现象 | 原因 | 解决 |
| ---- | ---- | ---- |
| `rknn_init` 返回负数 | 模型损坏 / 与 runtime 版本不匹配 | 用配套版本 RKNN-Toolkit2 重新转换，确认针对 rk3588 |
| 输入不是 NHWC 报错 | 模型布局不对 | 用 RKNN-Toolkit2 默认布局重新导出 |
| 检测结果全错 / 全丢 | 预处理与训练时不一致 | 核对 RGB 顺序、640×640 尺寸、mean/std 与转换脚本一致 |
| 输出反量化不对 | 忘了 scale / zero_point | `(q - zp) * scale` 反量化 |
| 结果框偏了 | 后处理忘了乘 stride / 缩放系数 | DFL 偏移 × stride 才是原图坐标；缩放过的图要按比例映射回原图 |
| 推理慢 / 没提速 | 走了 CPU 回退 / 非量化模型 | `rknn_set_core_mask` 指定 NPU 核心；确认 INT8 量化 |
| 内存相关崩溃 | 输入尺寸与模型不符 | 用 `rknn_query` 返回的 `dims` 作为唯一真值 |

> 记住分界：**NPU 只负责算特征图，把特征图还原成检测框（阈值、NMS、坐标还原）是 CPU 后处理的活**——报「没检测到」先查后处理，再查预处理。

**回首页**：[Home](Home)
