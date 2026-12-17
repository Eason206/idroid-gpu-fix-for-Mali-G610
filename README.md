# iDroid GPU Fix for Mali-G610

让 iDroid 在 **Redmi Note 13 Pro+（23090RA98C / zircon，MediaTek MT6886，Mali-G610 MC4）** 上通过 Mesa PanVK + Mali kbase 正常使用 GPU 的修复集合。

> 状态（2026-12-17，v0.10 更新 + 相册绿色修复）：已同步上游 **v0.10（`e8f8d3c`）** 的 App、内核、fwprep、相机与 reims-vgpu 修复，修复触屏和显示，并修复 **Photos 打开全尺寸相机照片变绿**的问题；GPU 渲染、壁纸、滑动/切换、触屏、相机取景与拍照基本可用。剩余主要问题仍是**性能偏卡**；此外 v0.10 新增的 12 个 metal2vulkan 补丁会导致本机 PanVK 在画面重建/触控后死锁，当前构建**暂时保留 v0.10 之前的 metal2vulkan 补丁系列并额外加入 1 个相册颜色修复补丁**（详见下文与 `docs/BUILD-NOTES.md`）。

## 当前构建

- iDroid：`0.10-3-g23e53d6`（上游 `v0.10` `e8f8d3c` + 本地 `b0c44ba`、`0cc1e74`、`23e53d6`）
- versionCode：`964`
- 已签名 APK：`/Users/eason/idroid/out/iDroid-0.10-mali-g610-panvk-signed.apk`
- APK SHA-256：
  `2748b10c4862adc859bf80780782291c70b66efc285f29b8eb4633df2452c334`
- PanVK 驱动：MineGraph `Mesa.26.3.0-panvk.8`，本地重建并打修复补丁
- `libvulkan_panfrost.so` SHA-256：
  `d5186ae9a22046ce892a30f6785c8043216e08f5f2396e6e9af17208496b8a71`
- `reims-graphics.bundle` SHA-256：
  `6ec0f3c7fbf4a9bb191c6855c168da2abe31ff2c7e3e8b4d134721a57477e22f`
- `ISP.mediacapture` SHA-256：
  `15c8fd670e8010f111ce1074bc93c4c0a1848f9f20144bbbca9e8bd1a7e330ad`

最新 GitHub Release：<https://github.com/Eason206/idroid-gpu-fix-for-Mali-G610/releases/tag/v0.10-3-g23e53d6-mali-g610>

完整构建记录、验证日志摘要与历史版本哈希见 [`docs/BUILD-NOTES.md`](docs/BUILD-NOTES.md)。

## 已修复内容

1. **MediaTek gralloc fd 选择错误（v0.9 黑屏）**
   - 单平面 `AHardwareBuffer` 的 gralloc handle 中 `fd[0]` 是 `gralloc_extra` 元数据，真正 dma-buf 在后面。
   - 修复 `u_gralloc_fallback.c` 用 `largest_handle_fd(raw)` 选择真实 dma-buf，避免 `KBASE_IOCTL_MEM_IMPORT failed` 和黑屏。
   - 见 `patches/mesa-panvk8-idroid-fixes.patch`。

2. **kbase 上错误启用 DRM syncobj payload copy（present 失败）**
   - `panvk_vX_device.c` 在 kbase（`/dev/mali0`，CPU `vk_sync`）上不再设置 `copy_sync_payloads`，让 Android present 走 `QueueSubmit2` + `GetSemaphoreFdKHR(SYNC_FD)`。
   - 见 `patches/mesa-panvk8-idroid-fixes.patch`。

3. **libdrm stub 的 `drmIoctl` 返回 -1（cache 同步失败 / 红黑闪屏）**
   - `src/libdrm_stub.c` 让 `drmIoctl` 调用真实 `ioctl()`（EINTR 重试），`KBASE_IOCTL_MEM_SYNC` 才能真正完成。
   - 见 `src/libdrm_stub.c`。

4. **过渡闪烁 / 红黑残影（v0.9 → main 同步）**
   - 旧 v0.9 显示栈在滑动、切换 App 时会出现红/黑/绿蒙版残影和旧帧残影。
   - 基于上游 main 的 `reims-vgpu` / `metal2vulkan` 修复了 in-place attachment read 排序、Liquid Glass 动态渲染、memoryless writeback 等；复测无红黑残影。

5. **v0.10 同步（App / 内核 / fwprep / 相机 / reims-vgpu）**
   - 同步上游 `v0.10`（`e8f8d3c`）的 40 个新提交：设置界面刷新、多语言翻译、内核/启动热路径与内存开销优化、相机 NV12/VGA/VideoToolbox 与取景延迟优化、`cameracaptured` viewport transform selector 支持等。
   - **重要回避**：v0.10 新增的 12 个 metal2vulkan GPU 补丁在 PanVK/Mali-G610 上会导致 surface 重建/触控后 GPU 死锁（日志：`surface N: a CPU lock goes on with a command buffer that writes it not complete after 5 s`；画面停在最后一帧，看起来正常但触控无效）。本构建保留 `8ada3d5` 的 metal2vulkan 补丁系列（58 个补丁），只升级其余组件；另在 `23e53d6` 加入第 59 个相册颜色修复补丁。复测触控正常、无 CPU lock 死锁。

6. **iOS 27.2 Camera 修复**
   - 上游 v0.10（`80d3073`）已补上 `setViewportTransformEnabled:`。
   - 本地补丁继续补齐 `RgfxRenderCommandEncoder` 的 `setAlphaTestReferenceValue:` 与单参数 `setPrimitiveRestartEnabled:`，并更新协议寄存器；解决 Camera / `cameracaptured` 的 `unrecognized selector` 崩溃。
   - 见 `patches/reims-vgpu-camera-alpha-test-primitive-rest.patch`（对应本地提交 `b0c44ba`）。
   - 相机 App 可打开，前后置取景可显示，快门可保存 JPEG。

7. **Photos 打开相机照片变绿（`0.10-3-g23e53d6` 修复）**
   - 现象：相机拍摄的 4:2:0 JPEG 在 Photos 图库缩略图正常，点开全尺寸后整块变成纯绿色 `(0,135,0)`；对应全部 YCbCr 码为 0 的转换结果。
   - 定位：在 Mali-G610 / PanVK 上，对两平面纹理的线性 luma 平面映像（位于 surface cache 缓冲区上、layout 为 `GENERAL`）使用 `OpImageFetch` 读取始终返回 0，而同一个 image view 用 sampler 采样（`OpImageSample*`）可以正确读出像素；`imageSize` 与底层 cache 缓冲区内容均正常。Photos 的合成器（backboardd `fixed_frag_lph_cph`，最近邻采样）走 `metal2vulkan` 的 `planes.rs` 最近邻路径，依赖 `OpImageFetch`，因此 luma/chroma 都读成 0，转换后全绿。
   - 修复：`metal2vulkan` 隐式 LOD 的两平面采样改为直接转换设备采样器已采出的 luma/chroma 平面采样值（`native` 与 chroma plane 的 sample），不再用 `OpImageFetch` 读 texel；非两平面纹理仍走原路径。最近邻路径的 chroma 取最近邻 texel（不再做精确 9/3/3/1 色度滤波）。
   - 对应源码提交 `23e53d6`，补丁存档：`patches/metal2vulkan-convert-implicit-two-plane-samples.patch`。
   - 验证（重装 APK + 干净重启）：`IMG_0004.JPG`（4080×3060 4:2:0）、`IMG_0005.JPG`（1764×1324 4:2:0）等全尺寸照片在 Photos 中颜色正常，缩略图/图库正常；触屏/返回/切换照片正常；`gpu-host.log` 中 `CPU lock=0`、`no copy=0`，无绘制 refusal。
   - 说明：根因是 Mali-G610 PanVK 对线性 image 的 `OpImageFetch` 行为；该修复也是规避方案，未改变 luma/chroma 内存布局和缓存同步逻辑。

## 已知问题

- **性能偏卡**：当前帧率/流畅度仍不理想（v0.10 的 App/内核优化已包含；GPU 侧 v0.10 补丁因死锁暂未合入），是下一步主要优化目标。
- **metal2vulkan v0.10 补丁暂时搁置**：12 个新补丁在本机 PanVK + Mali-G610 上触发 GPU 死锁，需要后续逐个定位/适配后再恢复。
- **相机高阶管线**：`cameracaptured` 仍会拒绝部分可选管线（如 `fragmentTransformYUV` 的 `RGB10_420_2P_PACKED` 格式、`StyleEngine::Apply`、`H13FastBayerProc` 的 33408B threadgroup 内存、`rwppCornerResponseShort` 等）；拍照/切换摄像头时偶发 capture graph 停止超时导致 `cameracaptured` 重启，基础取景与拍照可用。
- 未适配其它 Mali-G610 机型（不同 gralloc / kernel / 分辨率可能需要调整）。

## 目录

- `patches/mesa-panvk8-idroid-fixes.patch` — MineGraph PanVK 26.3.0-panvk.8 的 gralloc fd 与 kbase sync payload 修复
- `patches/reims-vgpu-camera-alpha-test-primitive-rest.patch` — iOS 27.2 Camera 剩余 render encoder SPI setter（alpha test 与单参数 primitive restart）修复
- `patches/metal2vulkan-convert-implicit-two-plane-samples.patch` — Mali-G610 / PanVK 两平面隐式采样改用设备平面采样值，修复 Photos 全尺寸照片变绿
- `src/libdrm_stub.c` — macOS 交叉编译 PanVK 用的 libdrm stub（含真实 `ioctl` 的 `drmIoctl`）
- `docs/BUILD-NOTES.md` — 完整构建/修复/验证记录（含 v0.9 与 v0.10 版本信息）
- `notices/` — Mesa / PanVK / kbase 相关许可与声明

## 许可与声明

- iDroid 及其 GPU 栈补丁遵循上游 iDroid 的 GPL-3.0-or-later 等许可；各补丁保留其原始来源与签署信息。
- PanVK 驱动来自 Mesa / MineGraph `panvk-Android` 的 `Mesa.26.3.0-panvk.8`，遵循 Mesa 的 MIT 等许可；相关声明见 `notices/`。
- 本仓库不包含 Apple 固件、系统库、共享缓存或任何专有固件内容。
