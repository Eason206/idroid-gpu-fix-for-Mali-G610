# iDroid + Mali-G610 / PanVK 修复记录（2026-12-17）

## 当前可用交付 APK（v0.10 更新版）

- 包名：`dev.idroid.panel`
- versionName：`0.10-2-g0cc1e74`（上游 v0.10 `e8f8d3c` + 本地 `b0c44ba`、`0cc1e74`）
- versionCode：`963`
- 已签名 APK：`/Users/eason/idroid/out/iDroid-0.10-mali-g610-panvk-signed.apk`
- SHA-256：`2ee41821974b5e07cd635028a220fc2bb0b3283a1787746365617c5a6606f497`
- 签名校验通过，4 字节对齐通过；手机上安装后 `base.apk` 哈希一致
  （`/data/app/.../dev.idroid.panel-.../base.apk` 同 SHA-256）。
- 集成源码：`/Users/eason/idroid/idroid-09`（分支 `mali-g610-main`，基于上游 `v0.10` `e8f8d3c`，
  本地提交：
  - `b0c44ba` `gpu/reims-vgpu: answer camera's alpha-test and primitive-restart SPI setters`
  - `0cc1e74` `gpu/metal2vulkan: hold the pre-v0.10 patch series on Mali-G610`）
- 上一版 Release / 回退包：
  `/Users/eason/idroid/out/iDroid-0.9-mali-g610-panvk-signed.apk`
  （tag `v0.9-215-gd8ad456-mali-g610`，SHA-256 `d799805a94189f5e58874d62780e2126c76ec64ce15ce58ad1a9acbbf64ebf47`）。
- 更早的 v0.9 红黑闪屏备份：
  `/Users/eason/idroid/out/iDroid-0.9-mali-g610-panvk-signed-flicker-old.apk`。

## 最终安装包组件校验（v0.10 更新版）

- APK：`2ee41821974b5e07cd635028a220fc2bb0b3283a1787746365617c5a6606f497`
- `lib/arm64-v8a/libvulkan_panfrost.so`（PanVK / Mali-G610 驱动）：
  `d5186ae9a22046ce892a30f6785c8043216e08f5f2396e6e9af17208496b8a71`
- `assets/gpu/reims-graphics.bundle/reims-graphics`：
  `6ec0f3c7fbf4a9bb191c6855c168da2abe31ff2c7e3e8b4d134721a57477e22f`
- `assets/camera/ISP.mediacapture`：
  `15c8fd670e8010f111ce1074bc93c4c0a1848f9f20144bbbca9e8bd1a7e330ad`

## 2026-12-17 v0.10 同步与 GPU 死锁回避

- 从上游 `8ada3d5`（v0.9 + 214 提交）同步到 `v0.10` `e8f8d3c`（新增 40 个提交），并重新构建：
  - `libreims_vgpu.so`、`libgpuhost.so`、Metal bundle（`RVG_COMMITTED_METALLIBS=1`）
  - `ikernel`、`fwprep`、Camera provider、guest audio / dns / installer / location
  - 重打 APK -> `0.10-1-gb0c44ba`
- v0.10 带来的上游改进（保留在当前构建中）：
  - App：设置 UI 刷新（主题/搜索/对话框）、多语言翻译、Boot/GPU 失败处理、桌面就绪等待等
  - 内核/fwprep：降低启动 CPU/内存/swap 开销，禁用崩溃循环 `fileindexerd`，启动链路缩短，
    内核热路径/IOKit/AppleKeyStore/HEVC 等修复
  - 相机：`cameracaptured` viewport transform selector（`80d3073`）、NV12 输出与 VGA 预设、
    本地 VideoToolbox 硬件 AVC、保留最新预览帧减少过期取景工作、编码器 `encoder.m` 等
  - reims-vgpu：CoreVideo matrix 5 映射、coherence 诊断、read-only chunks 跳过重扫、
    camera viewport transform 补丁等
- **回退 v0.10 的 12 个 metal2vulkan 补丁**：
  - 问题：升级到 v0.10 全部 metal2vulkan 补丁后，启动/触控导致 surface 重建时 GPU 死锁。
  - 症状：画面停留在最后一帧（看起来“显示正常”），但触屏无反应；Android 输入事件其实已送达 App。
  - 日志证据：
    - `gpu-host: surface N: a CPU lock goes on with a command buffer that writes it not complete after 5 s`
    - `gpu-host: the display: no copy of surface X's present after 50 ms`
    - `reims-vgpu: passes over 60.0 s: 0 passes ...`
  - 原因范围：v0.10 在 `8ada3d5..e8f8d3c` 间新增的 12 个 metal2vulkan 补丁（vertex work overlap、
    placed texture barriers、deferred secondary render passes、shadow reuse、SYNC_FD export、
    stack arrays、AFBC/Shared heap coherence、BGR10 fallback 等）在 PanVK + Mali-G610 上触发
    命令缓冲不完成/死锁；具体是哪一个补丁尚未继续二分。
  - 处理：`gpu/patches/metal2vulkan` 保留 `8ada3d5` 的 58 个补丁系列；`reims-vgpu` 保留 v0.10 的
    45 个补丁（含上游 camera viewport transform 与本地 alpha-test/primitive-restart 补丁）。
  - 验证（干净重启，删除日志后启动）：触屏/滑动/打开 App 正常，`gpu-host.log` 中
    `CPU lock=0`、`no copy=0`；主屏过渡约 35–57 帧/秒（仍有卡顿感，符合“有点卡但可用”）。
- 本地相机补丁调整：
  - 上游 v0.10 已处理 `setViewportTransformEnabled:`（禁用时记录 unsupported，不发送 wire）。
  - 本地仅保留 `setAlphaTestReferenceValue:` 与单参数 `setPrimitiveRestartEnabled:` 两个 setter，
    并在 `guest/bundle/tests/protocol_members.txt` 将两项登记为 `implemented`；
    patch 文件：`gpu/patches/reims-vgpu/bundle-answer-Camera-s-alpha-test-and-primitive-rest.patch`
    （已存入本仓库 `patches/reims-vgpu-camera-alpha-test-primitive-rest.patch`）。
- 安装后注意：更新 APK 后首次启动会重新验证/加载桌面（日志里出现“等待桌面就绪信号”），
  本次实测约 80 秒后进入主屏；之后正常。

## 2026-12-17 闪烁 / 红黑残影修复（v0.9-main 基础，仍有效）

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
- 同步上游 `main`（`v0.9..8ada3d5` 共 214 个提交）后重建整个 GPU 栈与 guest 组件：
  - `reims-vgpu` 更新到 `35ae0d8`、`metal2vulkan` 更新到 `13d88d6`，应用新版补丁系列；
    包含 in-place attachment read 排序/光栅化顺序修复、Liquid Glass 动态渲染与 memoryless
    writeback 修复、PanVK 非一致性 host memory 导入等。
  - 重新构建 `libreims_vgpu.so`、`libgpuhost.so`、Metal bundle（`RVG_COMMITTED_METALLIBS=1`）、
    `ikernel`、`fwprep`、Camera provider、guest audio/dns/installer/location，并重打 APK。
- 复测：多次录屏（打开设置、上下滑动、返回主屏、主屏翻页、进入 App 资源库）均无红/黑残影或
  彩虹条纹；`gpu-host.log` 中 `driver ended=0`、`no copy=0`、`vkQueuePresent=0`，过渡和滑动约
  30–66 帧/秒，主屏、壁纸和设置均正常显示。
- 曾做过一版把 Camera preview 转换从 `VTPixelTransferSession` 换成 vImage 的实验，未保留；
  最终源码恢复为上游 `guest/camera/preview-layer.m`。

## PanVK 驱动（本地重建的 MineGraph 26.3.0-panvk.8）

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
  编码器类最初没有实现这些 selector，导致 `unrecognized selector` 崩溃/相机不可用。
- 修复：
  - v0.9-main 版本（本地提交 `d8ad456`，reims-vgpu 提交 `510a263fe`）补齐三个 setter。
  - v0.10 更新后上游已包含 `setViewportTransformEnabled:`（`80d3073`），本地提交 `b0c44ba`
    （reims-vgpu 提交 `5245df494`）保留 `setAlphaTestReferenceValue:` 与单参数
    `setPrimitiveRestartEnabled:`，并把 `protocol_members.txt` 两项登记为 `implemented`。
- 验证（v0.9-main 阶段）：Camera App 可打开并显示完整 UI；后置/前置预览可实时显示；
  快门可拍照并保存 JPEG（`DCIM/100APPLE/IMG_0003.JPG` 4080×3060、`IMG_0004.JPG` 等）。
- 仍存在的限制（非基础预览/拍照）：`cameracaptured` 仍会拒绝若干可选管线：
  `fragmentTransformYUV`（格式 546 `RGB10_420_2P_PACKED`）、`StyleEngine::Apply`
  （argument buffer textures）、`H13FastBayerProc::generateImbMapPerThreadgroup`
  （需 33408 字节 threadgroup 内存 > 6810 的 32768）、`rwppCornerResponseShort`
  （storage texture format）、带写入的 swizzled texture 等。拍照或切换摄像头时相机 capture graph
  停止偶尔超时（`Timed out stopping in camera capture graph ... BWImageQueueSinkNode`），
  会使 `cameracaptured` 重启并短暂中断预览；基础取景/拍照可用，高阶模式未完全支持。

## 其它仍有效的修复

- PosterBoard StandBy Clock `PRPosterRoleAmbient` 崩溃：`libfwprep.so` 已包含上游隔离逻辑；
  旧的 5 个坏配置位于 `files/root/private/var/mobile/Library/iDroidBrokenPosters/`。

## 设备状态

- v0.10 更新版 APK 已安装并通过干净重启验证：触控/滑动/打开 App 正常，
  `gpu-host.log` 中 `CPU lock=0`、`no copy=0`。
- 已恢复 Android 自动旋转原始设置：`accelerometer_rotation=0`、`user_rotation=0`。
- 调试用 `files/gpu-host.args` / `files/ikernel.args` 已移除。
- 清理过临时脚本测试文件；未修改分区、bootloader、固件，未重启手机；全部仅通过
  重装 APK + 停止/重启 App 完成。
- 历史备份：v0.9-main（上一版 Release，`v0.9-215-gd8ad456-mali-g610`）
  `/Users/eason/idroid/out/iDroid-0.9-mali-g610-panvk-signed.apk`；
  v0.8（PanVK r10 初始化失败，从未亮屏）
  `/Users/eason/idroid/out/iDroid-0.8-mali-g610-panvk-signed.apk`；
  v0.6 闭源 Mali + 强制 `shaderInt64`（可用但很卡）
  `/Users/eason/idroid/out/iDroid-0.6-mali-g610-signed.apk`；
  v0.5 `/Users/eason/idroid/out/iDroid-0.5-mali-g610-signed.apk`。
