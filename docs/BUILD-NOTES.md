# iDroid 0.9 + Mali-G610 / PanVK 修复记录（2026-12-17）

## 当前可用交付 APK

- 包名：`dev.idroid.panel`
- versionName：`0.9-215-gd8ad456`（上游 main `8ada3d5` + 本地 `d8ad456`）
- versionCode：`922`
- 已签名 APK：`/Users/eason/idroid/out/iDroid-0.9-mali-g610-panvk-signed.apk`
  （同一文件的说明名：`/Users/eason/idroid/out/iDroid-0.9-main-mali-g610-panvk-signed.apk`）
- SHA-256：`d799805a94189f5e58874d62780e2126c76ec64ce15ce58ad1a9acbbf64ebf47`
- 签名校验通过，4 字节对齐通过；手机上安装后 `base.apk` 哈希一致。
- 集成源码：`/Users/eason/idroid/idroid-09`（分支 `mali-g610-main`，基于上游 `main` `8ada3d5`，
  本地提交 `d8ad456`：`gpu/reims-vgpu: answer Camera's Metal render encoder SPI setters`）。
- 旧版（会红黑闪屏）APK 备份：`/Users/eason/idroid/out/iDroid-0.9-mali-g610-panvk-signed-flicker-old.apk`。

## 2026-12-17 闪烁 / 红黑残影修复：同步上游 main 与 GPU 栈

- 之前基于上游 `v0.9` 标签的版本在滑动、切换 App、打开设置等过渡中出现严重红/黑/绿蒙版残影、
  彩虹条纹、旧帧残影和黑屏过渡；录屏到 `out/logs/flicker/`，问题可稳定复现。
- 逐项排除过：
  - `PANVK_KBASE_GPU_SEMAPHORE_WAITS=0`（CPU 等信号量）
  - `--surface-ram 0`（关闭 in-place cached IOSurface）
  - `PANVK_WSI_ZERO_COPY=0`（PanVK Android WSI 拷贝路径）
  - `PANVK_KBASE_USER_CACHE_SYNC=0`（强制 kernel `KBASE_IOCTL_MEM_SYNC`）
  - 关闭 MineGraph 的 draw/render-pass 优化（`PANVK_RP_MERGE=0`、`PANVK_LOAD_DONTCARE=0`、
    `PANVK_CLEAR_ELIDE=0`、`PANVK_DEAD_DRAW=0`、`PANVK_DRAW_BATCH=0`、
    `PANVK_LAZY_VTWAIT=0`、`PANVK_LAZY_CWAIT=0`、`PANVK_CULL_EMPTY_DRAW=0`）
  - 均不能消除红黑残影，说明问题在旧版 v0.9 的 reims-vgpu / metal2vulkan / 显示栈。
- 已同步上游 `main`（`v0.9..8ada3d5` 共 214 个提交），并重建整个 GPU 栈与 guest 组件：
  - `reims-vgpu` 更新到 `35ae0d8`、`metal2vulkan` 更新到 `13d88d6`，应用新版补丁系列
    （`gpu/patches/reims-vgpu`、`gpu/patches/metal2vulkan`）；包含 in-place attachment read
    排序/光栅化顺序修复、Liquid Glass 动态渲染与 memoryless writeback 修复、PanVK 非一致性
    host memory 导入等。
  - 重新构建 `libreims_vgpu.so`、`libgpuhost.so`、Metal bundle（`RVG_COMMITTED_METALLIBS=1`）、
    `ikernel`、`fwprep`、Camera provider、guest audio/dns/installer/location，并重打 APK。
- 复测：多次录屏（打开设置、上下滑动、返回主屏、主屏翻页、进入 App 资源库）均无红/黑残影或
  彩虹条纹；`gpu-host.log` 中 `driver ended=0`、`no copy=0`、`vkQueuePresent=0`，过渡和滑动约
  30–66 帧/秒，主屏、壁纸和设置均正常显示。
- 曾做过一版把 Camera preview 转换从 `VTPixelTransferSession` 换成 vImage 的实验，未保留；
  最终源码恢复为上游 `guest/camera/preview-layer.m`。

## PanVK 驱动（仍为本地重建的 MineGraph 26.3.0-panvk.8）

- 源码：MineGraph-bilibili/panvk-Android `Mesa.26.3.0-panvk.8`（工作树 `/Users/eason/idroid/out/mg8build`）。
- 构建：macOS + Android NDK 29.0.14206865，Android-only WSI；`panfrost-rust=false`（关闭 Rust Kraid，
  避开 `uadd_carry` panic）；使用 `libdrm_stub.o`。
- 保留的三处修复：
  1. `u_gralloc_fallback.c`：单平面 AHardwareBuffer 用 `largest_handle_fd(raw)` 选择真实 dma-buf fd，
     避开 MediaTek gralloc_extra fd，修复 `KBASE_IOCTL_MEM_IMPORT` 失败/黑屏。
  2. `panvk_vX_device.c`：kbase 上不设置 `copy_sync_payloads`，让 Android present 走
     `QueueSubmit2` + `GetSemaphoreFdKHR(SYNC_FD)`，修复 `QueueSignalReleaseImageANDROID failed`。
  3. `libdrm_stub.c`：`drmIoctl` 调用真实 `ioctl()`（EINTR 重试），使 `KBASE_IOCTL_MEM_SYNC`
     真正执行，修复 cache 同步失败。
- 最终驱动 `libvulkan_panfrost.so` SHA-256：
  `d5186ae9a22046ce892a30f6785c8043216e08f5f2396e6e9af17208496b8a71`
  （备份：`/Users/eason/idroid/out/libvulkan_panfrost-d5186ae9.so`；APK 内同一哈希）。
- 源码补丁存档：`/Users/eason/idroid/out/minegraph-panvk8-idroid-fixes.patch`。
- 说明：原版 v0.9 签名 APK 备份在
  `/Users/eason/idroid/out/iDroid-0.9-mali-g610-panvk-orig.apk`（其驱动未带上述修复，显示黑屏）。

## 相机（2026-12-17 修复）

- 设备 `shared_prefs/panel.xml` 中 `iphone_camera_enabled=true` 已开启并保留；Android
  `android.permission.CAMERA` 已授权。
- 原因：iOS 27.2 的 Camera / `cameracaptured` 会调用 `RgfxRenderCommandEncoder` 的 SPI
  setter：`setViewportTransformEnabled:`、`setAlphaTestReferenceValue:`、单参数
  `setPrimitiveRestartEnabled:`。bundle 的 `RgfxEncoder` 已有对应 wire 操作，但 Objective-C
  编码器类没有实现这些 selector，导致 `unrecognized selector` 崩溃/相机不可用。
- 修复：在 `work/src/reims-vgpu/guest/bundle/src/RgfxCommandObjects.mm` 给
  `RgfxRenderCommandEncoder` 补上三个 setter（`work/src/reims-vgpu` 提交 `510a263fe`）；
  已导出补丁 `gpu/patches/reims-vgpu/bundle-answer-Camera-s-render-encoder-SPI-setters-on.patch`
  并提交到 `idroid-09` 的 `d8ad456`。
- 验证：
  - Camera App 可打开并显示完整 UI；
  - 后置/前置预览均可实时显示（前置取景显示真实场景）；
  - 快门可拍照并保存 JPEG（`DCIM/100APPLE/IMG_0003.JPG` 4080×3060、`IMG_0004.JPG` 等）。
- 仍存在的限制（非基础预览/拍照）：`cameracaptured` 仍会拒绝若干可选管线：
  `fragmentTransformYUV`（格式 546 `RGB10_420_2P_PACKED`）、`StyleEngine::Apply`
  （argument buffer textures）、`H13FastBayerProc::generateImbMapPerThreadgroup`
  （需 33408 字节 threadgroup 内存 > 6810 的 32768）、`rwppCornerResponseShort`
  （storage texture format）、带写入的 swizzled texture 等。拍照或切换摄像头时相机 capture graph
  停止偶尔超时（`Timed out stopping in camera capture graph ... BWImageQueueSinkNode`），
  会使 `cameracaptured` 重启并短暂中断预览；基础取景/拍照可用，高阶模式未完全支持。

## 其它仍有效的 v0.9 修复

- PosterBoard StandBy Clock `PRPosterRoleAmbient` 崩溃：`libfwprep.so` 已包含上游隔离逻辑；
  旧的 5 个坏配置位于 `files/root/private/var/mobile/Library/iDroidBrokenPosters/`。

## 最终安装包组件校验

- APK：`d799805a94189f5e58874d62780e2126c76ec64ce15ce58ad1a9acbbf64ebf47`
- `lib/arm64-v8a/libvulkan_panfrost.so`：
  `d5186ae9a22046ce892a30f6785c8043216e08f5f2396e6e9af17208496b8a71`
- `assets/gpu/reims-graphics.bundle/reims-graphics`：
  `5633db11ccf9299b068bee5558ea8fa76ebf34f1ecce6404a63a77de4b393c5a`
- `assets/camera/ISP.mediacapture`：
  `7feeebf2b2f0f34d700e6a006765d4bea721508efc74ba6c8f7f89de80ebf2b8`

## 设备状态

- 最终 APK 已安装并重启 App 验证；调试用 `files/gpu-host.args` / `files/ikernel.args` 已移除。
- 已恢复 Android 自动旋转原始设置：`accelerometer_rotation=0`、`user_rotation=0`。
- 清理过临时脚本测试文件；未修改分区、bootloader、固件，未重启手机；全部仅通过
  重装 APK + 停止/重启 App 完成。
- 历史备份：v0.8（PanVK r10 初始化失败，从未亮屏）
  `/Users/eason/idroid/out/iDroid-0.8-mali-g610-panvk-signed.apk`；
  v0.6 闭源 Mali + 强制 `shaderInt64`（可用但很卡）
  `/Users/eason/idroid/out/iDroid-0.6-mali-g610-signed.apk`；
  v0.5 `/Users/eason/idroid/out/iDroid-0.5-mali-g610-signed.apk`。
