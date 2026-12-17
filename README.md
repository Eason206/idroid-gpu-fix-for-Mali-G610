# iDroid GPU Fix for Mali-G610

让 iDroid 在 **Redmi Note 13 Pro+（23090RA98C / zircon，MediaTek MT6886，Mali-G610 MC4）** 上通过 Mesa PanVK + Mali kbase 正常使用 GPU 的修复集合。

> 状态（2026-12-17）：GPU 渲染、壁纸、滑动/切换动画、相机取景与拍照基本可用；目前剩余的主要问题是**性能仍然偏卡**（正在继续优化），以及相机部分可选高阶管线尚未支持。欢迎 issue / PR。

## 已修复内容

这个仓库记录并分发当前可用的 Mali-G610 / PanVK 适配修复：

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

4. **同步上游 iDroid main（修复过渡闪烁/红黑残影）**
   - 旧 v0.9 显示栈在滑动、切换 App 时会出现红/黑/绿蒙版残影和旧帧残影。
   - 当前基于上游 main `8ada3d5`，并使用新版 reims-vgpu / metal2vulkan（包含 in-place attachment read 排序、Liquid Glass 动态渲染、PanVK 非一致性 host memory 导入等修复）。
   - 复测滑动、开设置、返回主屏、App 资源库等场景无红黑残影。

5. **iOS 27.2 Camera 修复**
   - `RgfxRenderCommandEncoder` 补充 `setViewportTransformEnabled:`、`setAlphaTestReferenceValue:` 和单参数 `setPrimitiveRestartEnabled:`，解决 Camera / cameracaptured 的 `unrecognized selector` 崩溃。
   - 见 `patches/reims-vgpu-camera-encoders-spi.patch`（对应当前 iDroid 分支本地提交 `d8ad456`）。
   - 相机 App 可打开，前后置取景可显示，快门可保存 JPEG。

## 当前构建

- iDroid：`0.9-215-gd8ad456`（上游 main `8ada3d5` + 本地 `d8ad456`）
- PanVK 驱动：MineGraph `Mesa.26.3.0-panvk.8`，本地重建并打上述修复补丁
- `libvulkan_panfrost.so` SHA-256：
  `d5186ae9a22046ce892a30f6785c8043216e08f5f2396e6e9af17208496b8a71`
- `reims-graphics.bundle` SHA-256：
  `5633db11ccf9299b068bee5558ea8fa76ebf34f1ecce6404a63a77de4b393c5a`

完整构建记录、验证日志摘要和安装包组件哈希见 [`docs/BUILD-NOTES.md`](docs/BUILD-NOTES.md)。

## 已知问题

- **性能偏卡**：当前帧率/流畅度仍不理想，是下一步主要优化目标。
- **相机高阶管线**：`cameracaptured` 仍会拒绝部分可选管线（如 `fragmentTransformYUV` 的 `RGB10_420_2P_PACKED` 格式、`StyleEngine::Apply`、`H13FastBayerProc` 的 33408B threadgroup 内存、`rwppCornerResponseShort` 等）；拍照/切换摄像头时偶发 capture graph 停止超时导致 `cameracaptured` 重启，基础取景与拍照可用。
- 未适配其它 Mali-G610 机型（不同 gralloc / kernel / 分辨率可能需要调整）。

## 目录

- `patches/mesa-panvk8-idroid-fixes.patch` — MineGraph PanVK 26.3.0-panvk.8 的 gralloc fd 与 kbase sync payload 修复
- `patches/reims-vgpu-camera-encoders-spi.patch` — iOS 27.2 Camera render encoder SPI setter 修复
- `src/libdrm_stub.c` — macOS 交叉编译 PanVK 用的 libdrm stub（含真实 `ioctl` 的 `drmIoctl`）
- `docs/BUILD-NOTES.md` — 完整构建/修复/验证记录
- `notices/` — Mesa / PanVK / kbase 相关许可与声明

## 许可与声明

- iDroid 及其 GPU 栈补丁遵循上游 iDroid 的 GPL-3.0-or-later 等许可；各补丁保留其原始来源与签署信息。
- PanVK 驱动来自 Mesa / MineGraph `panvk-Android` 的 `Mesa.26.3.0-panvk.8`，遵循 Mesa 的 MIT 等许可；相关声明见 `notices/`。
- 本仓库不包含 Apple 固件、系统库、共享缓存或任何专有固件内容。
