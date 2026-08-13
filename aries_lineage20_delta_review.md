# aries lineage-20.0 本地偏移适用性审查

日期：2026-08-09

## 1. 审查范围和结论

本审查以当前各项目 `HEAD` 对比其 manifest 跟踪的 LineageOS/AOSP
`lineage-20.0` 基线。另行检查没有官方 20.0 分支的 msm8960 CAF HAL，以及
Xiaomi 设备、vendor 和 kernel 仓库相对本地 `lineage-19.1` 的增量。

判定分为四类：

- **保留**：当前 aries 配置已经启用，且直接对应 3.4 内核、32 位 userspace、
  msm8960 HAL 或旧 proprietary blob。
- **成组保留**：单个提交未必都能独立证明，但属于已经工作的完整兼容链；拆分前必须
  A/B 编译、刷机并做多轮冷启动验证。
- **条件性**：对 Adreno 3xx、低内存或特定旧 blob 有合理作用，但目前没有故障日志证明
  它是启动所必需。
- **可移除**：当前配置未启用、修改默认行为但与硬件无关、被后续提交完全抵消，或者
  aries 根本不编译对应源码。

总的结论：当前 30 个相对基线有偏移的项目中，12 个可以整体保留，11 个是需要拆分的
混合仓库，1 个 jemalloc 仓库属于条件性依赖，5 个仓库可以停止 override，剩余 1 个
是需要随精简结果同步更新的 manifest 项目。

最值得优先精简的是：

1. 完全停止替换 `hardware/qcom/{audio,display,media}`。aries 实际编译的是
   `hardware/qcom-caf/msm8960/{audio,display,media}`。
2. 停止替换 `packages/inputmethods/LatinIME` 和
   `vendor/qcom/opensource/power`。
3. 清理 `frameworks/base` 中与硬件无关或当前默认值不变的补丁。
4. 清理 `frameworks/native` 中被抵消的 GPU service 提交和无关的可变刷新率、DP、
   阴影、CTS 补丁。
5. 相机大回退、jemalloc 和 HWUI 回退暂时不要一次性移除，先建立可重复的 A/B 方案。

## 2. 设备侧证据

本次判定使用了以下实际配置和产物证据：

- 设备为 ARMv7/Krait、`TARGET_BOARD_PLATFORM := msm8960`，运行内核为
  `3.4.113-perf-g83008308084`。
- 内核已经 backport `memfd_create`，但版本号仍是 3.4；因此
  `TARGET_HAS_MEMFD_BACKPORT := true` 以及 ART/Perfetto 的条件版本检查是必要的。
- 设备没有 `/sys/fs/bpf`；`/proc/cgroups` 只有 `cpu`、`freezer` 等 cgroup v1
  控制器。因此 no-BPF 和 cgroup-v1/freezer 兼容链是启动必需项。
- Soong 实际值为：
  `has_memfd_backport=true`、`disable_postrender_cleanup=true`、
  `uses_qcom_bsp_legacy=true`；
  `has_legacy_camera_hal1`、`needs_camera_boottime`、
  `needs_netd_direct_connect_rule` 为空。
- `TARGET_USES_QCOM_BSP_LEGACY` 虽未直接写在设备树中，但
  `vendor/lineage/config/BoardConfigQcom.mk` 会为 `msm8960` 自动设为 `true`。
- 相机使用 OSS HAL1 `camera.msm8960`，由 HIDL camera provider 和
  `camera.device@1.0-impl` 包装；当前没有把 `libcameraservice` 放进
  `mediaserver`。
- Audio 使用 `android.hardware.audio@2.0-impl` 和
  `audio.primary.msm8960`。
- build ninja 中 msm8960 CAF 路径引用数约为 audio 64、display 164、media 131；
  通用 `hardware/qcom/display/msm8960` 和 `hardware/qcom/media/msm8974`
  没有对应构建引用。
- 背光节点最大值为 `255`，不属于亮度曲线补丁所针对的 `2047/4095` 设备。
- `ro.telephony.ril.config` 为空，因此 `simactivation` 和
  `legacypollstate` 两个旧 RIL feature 当前没有启用。
- `debug.sf.disable_backpressure=1`、
  `bluetooth.core.le.vendor_capabilities.enabled=false` 当前均由设备树设置。

## 3. 当前被替换仓库总表

| 仓库 | 基线之上提交数 | 判定 | 说明 |
|---|---:|---|---|
| `android` | 1 | 需要精简 | manifest 路由本身有用，但仍跟踪多个无用 fork |
| `art` | 1 | 保留 | memfd backport 版本检查 |
| `bionic` | 6 | 混合 | target SDK、旧 mutex 有用；hosts cache 无关；jemalloc 条件性 |
| `device/lineage/sepolicy` | 2 | 保留 | ultra-legacy QCOM 和 HAL1 camera policy |
| `external/jemalloc_new` | 3 | 条件性成组保留 | 仅在 bionic 继续选择 jemalloc 时有意义 |
| `external/perfetto` | 1 | 保留 | memfd backport 版本检查 |
| `frameworks/av` | 45 | 混合、成组保留 | HAL1/旧 OMX/Audio 2.0 有用；两个未启用功能可删 |
| `frameworks/base` | 29 | 混合 | HAL1、cgroup v1 有用；至少 12 个提交可直接精简 |
| `frameworks/libs/net` | 1 | 保留 | BPF map 失败不能杀死 system_server |
| `frameworks/native` | 21 | 混合 | 老 gralloc/SF 路径有用；大量 UI、DP、CTS 补丁无关 |
| `frameworks/opt/telephony` | 8 | 混合 | 旧 modem 修复有用；3 个 feature 当前未使用 |
| `hardware/interfaces` | 4 | 混合 | Audio HAL 2.0 三个提交保留；vendor800 无调用者 |
| `hardware/lineage/interfaces` | 6 | 保留 | legacy camera、Wi-Fi HIDL、basic USB HAL 均进入产品 |
| `hardware/qcom-caf/wlan` | 2 | 保留 | 旧 qcwcn/wpa_supplicant 接口兼容 |
| `hardware/qcom/audio` | 2 | 可移除整个 fork | aries 不使用该 audio HAL 路径 |
| `hardware/qcom/display` | 60 | 可移除整个 fork | aries 不使用该 display HAL 路径 |
| `hardware/qcom/media` | 24 | 可移除整个 fork | aries 不使用该 media HAL 路径 |
| `hardware/ril` | 7 | 混合 | RIL v6/v8/v9 和旧 modem 修复有用；header overlay 未使用 |
| `packages/inputmethods/LatinIME` | 3 | 可移除整个 fork | 输入法主题、Google swype、NPE 修复与设备兼容无关 |
| `packages/modules/adb` | 1 | 保留 | 3.4 gadget 的 legacy FunctionFS |
| `packages/modules/Bluetooth` | 2 | 保留 | 旧控制器返回 unsupported/malformed response 的实机修复 |
| `packages/modules/Connectivity` | 4 | 混合 | 3 个 no-BPF 修复保留；traffic indicator 是可选功能 |
| `packages/modules/NetworkStack` | 2 | 保留 | 旧内核 netlink/TCP info 解析兼容 |
| `packages/modules/Wifi` | 1 | 保留 | 旧 Wi-Fi HAL link-layer stats 能力处理 |
| `system/bpf` | 2 | 保留 | no-BPF 启动路径 |
| `system/core` | 4 | 混合 | cgroup v1、camera extension 保留；Samsung healthd 补丁可删 |
| `system/netd` | 3 | 混合 | 2 个 no-BPF 修复保留；direct-route flag 未启用 |
| `system/sepolicy` | 2 | 保留 | eMMC storaged 和当前 Bluetooth property 标签 |
| `vendor/lineage` | 12 | 混合 | 7 个能力实际启用，5 个接口当前未使用 |
| `vendor/qcom/opensource/power` | 1 | 可移除整个 fork | 提交只改 8084/8226/8610/8916/8974/8992/8994，不改 msm8960 |

## 4. 必须保留的兼容链

### 4.1 3.4 内核：memfd、no-BPF、cgroup v1 和 legacy adb

memfd backport 是完整依赖链，应该一起保留：

- `vendor/lineage` `ca021b26`：恢复 `TARGET_HAS_MEMFD_BACKPORT`。
- `art` `32284aa66d`：对 backport 内核取消按版本拒绝 `memfd_create`。
- `external/perfetto` `1b236f51ab`：同样处理 Perfetto 的版本检查。

no-BPF/cgroup-v1 是当前最确定的启动必需组：

- `frameworks/libs/net` `448920bb`。
- `packages/modules/Connectivity` `9e3d06ff5`、`f2e46aad2`、`de0a66a27`。
- `packages/modules/NetworkStack` `9948e37f9`、`533d05119`。
- `system/bpf` `f780424`、`81aebe0`。
- `system/core` `85ac7714d`、`533cf28d3`。
- `system/netd` `644e73cf`、`f17dd2b2`。
- `frameworks/base` `cb129aebfae8`、`5543ef2c5d6c`、
  `41ee7310b095`、`7cdba445eb5d`。

`packages/modules/adb` `ed951f12` 也应保留，设备使用旧 FunctionFS gadget。

`packages/modules/Connectivity` `ac66c88ab` 只是让无 BPF 设备继续提供 traffic
indicator 统计，属于功能完整性，不是启动必需。

### 4.2 HAL1 相机和 Android 13 camera framework

当前相机不是 `TARGET_HAS_LEGACY_CAMERA_HAL1` 所代表的“camera service 合并进
mediaserver”模式；它仍然是 **HAL1 设备 API**，经 HIDL provider 包装给现代
framework。不能因为该 flag 为空就删除 HAL1 framework 支持。

核心 HAL1 恢复组必须保留：

- `frameworks/av` `ae94be34f5`：HAL1 support `[1/2]`。
- `frameworks/base` `4233a584eaca`：HAL1 support `[2/2]`，恢复 camera2 legacy
  shim 的大量类。
- `device/lineage/sepolicy` `28f5535`：恢复 HAL1 camera policy。
- `hardware/lineage/interfaces` `2727e04`：当前使用的
  `camera.device@1.0-impl` 编译修复。

自定义 CameraParameters/feature extension 组也实际启用：

- `vendor/lineage` `fdc528b0`、`0ffaa274`。
- `bionic` `b6ba624ac`：让 linker 接受设备树配置的逐进程 target SDK override。
- `frameworks/av` `d937341cd9`、`49962f4d04`。
- `frameworks/base` `c713f4619b3b`。
- `system/core` `c060e2725`。
- 设备树设置 `TARGET_PROCESS_SDK_VERSION_OVERRIDE` 和
  `TARGET_SPECIFIC_CAMERA_PARAMETER_LIBRARY`。

HAL1 数据格式和 CameraSource 兼容组应保留：

- `frameworks/av` `13f65d1163`、`aa70750b79`、`e91e63832d`、
  `2aa5e22935`、`c5a1f851e0`、`a75a64f259`、`b378ba5347`、
  `07e2b3c097`。

Android 13 camera rollback 是当前风险最大的成组修改：

- `frameworks/av` 从 `15292b227c` 到 `a332aa18e8` 的 22 个相机提交，包含
  buffer/Blob、PreviewFrameSpacer、stream size、override-to-portrait、
  rotate-and-crop、watchdog，以及把 `libcameraservice` 大量回退到 Android 12
  状态。
- `frameworks/base` 的 `a2a5629c107d`、`c803bd86d734`、
  `b27eca97b91b`、`0b76e6df178d`、`68255e096e97`、
  `6f4c3757c13a`、`a21932ebe645`、`4e362c258c8a`、
  `6c4578f631b7`。

这些提交与实机曾出现的相机枚举失败、方向错误、比例错误和 STREAMON 超时高度相关。
其中 portrait/rotate-and-crop/readout timestamp 回退有直接相关性；HFR whitelist、
camera injection 和 watchdog 回退未单独证明。当前应按一组保留，后续从外围提交开始逐个
A/B，不应直接整组删除。

当前未启用、可以从 aries 专用 fork 中移除的 camera 接口：

- `frameworks/av` `ac64e10a14` 和 `vendor/lineage` `1b0ecb9d`：
  `TARGET_CAMERA_BOOTTIME_TIMESTAMP` 为空。
- `frameworks/av` `8a08338384`、`vendor/lineage` `ec269a25`、
  `fd804cab`：`TARGET_HAS_LEGACY_CAMERA_HAL1` 为空，当前 cameraserver 没有被
  mediaserver 替代。
- `frameworks/base` `1025a755bf1b`：设备 overlay 虽允许 media UID，但当前
  camera service 拓扑没有 media UID 调用者，因此现在没有实际效果。

### 4.3 Audio HAL 2.0、旧 QCOM media 和 Bluetooth audio

Audio HAL 2.0 组必须一起保留：

- `frameworks/av` `bcb42aa3ec`。
- `hardware/interfaces` `12695f847`、`4fad77ed1`、`162eae969`。

设备产品明确安装 `android.hardware.audio@2.0-impl`，并使用旧 Bluetooth HIDL
audio 路径，因此这不是仅为其他设备准备的兼容代码。

旧 QCOM stagefright/OMX 组有直接相关性，建议保留：

- `frameworks/av` `d9d047706c`、`ad2a3cae09`、`d638b1d7c1`、
  `debe0ce2f6`、`6486db9aa0`、`2de7b61440`。
- `frameworks/av` `1adea8c7af`：当前
  `TARGET_USES_QCOM_BSP_LEGACY=true`，legacy adaptive playback 分支实际编译。
- `vendor/lineage` `faef6ca5`、`4e728b75`：恢复 pre-UM 平台列表，并为
  msm8960 自动打开上述 QCOM BSP legacy 分支。
- `frameworks/av` `d60d0d2a21`、`7ef0adc356`：旧 CAF 蓝牙通话/SCO fallback。

### 4.4 旧 RIL、Wi-Fi 和 Bluetooth controller

旧 modem 核心组建议保留：

- `hardware/ril` `96ecce0`：恢复 RIL v6/v8/v9。
- `hardware/ril` `a78977e`、`7788530`：旧 modem 手动选网和命令边界检查。
- `hardware/ril` `6d3afbe`：扩大 rild hwbinder mmap，适合旧 Qualcomm RIL。
- `hardware/ril` `897a51d` 与 `frameworks/opt/telephony`
  `b759bd5950`：恢复 IOem/OEM hook，旧 Qualcomm radio blob 有使用可能。
- `hardware/ril` `37f8b5b` 只是 IOem 系列附近的 Android.mk continuation fixup；
  保留 IOem 时可以一并保留，但最终应与相关提交 squash，而不是独立存在。
- `frameworks/opt/telephony` `2d06519497`、`13563aa74b`、
  `492ee05fc5`、`43b427a972`：旧 modem 的 subId、2G signal、detach、SPN/PLMN
  修复。

Wi-Fi 组全部保留：

- `hardware/lineage/interfaces` `3685151`、`02277d0`、`9c105cd`、
  `1317491`。
- `hardware/qcom-caf/wlan` `c41d4d6`、`75415e5`。
- `packages/modules/Wifi` `9e9c89bfc2`。

`hardware/lineage/interfaces` `4cfd67b` 也应保留：产品明确安装
`android.hardware.usb@1.0-service.basic`，该提交让 basic HAL 正确 override AOSP/QTI
同名实现。

Bluetooth 两个源码修复来自实机故障，应保留：

- `packages/modules/Bluetooth` `4a8e368e10`、`4b0f81313d`。
- `system/sepolicy` `0671204a9` 与设备 property 配套，允许读取
  `bluetooth.core.le.vendor_capabilities.enabled=false`。

### 4.5 SurfaceFlinger 和旧 gralloc

当前明确启用的显示兼容组：

- `vendor/lineage` `45fa696b`。
- `frameworks/native` `a7749c6549`、`70be5c025c`、`6b1aaa4d6b`：
  `TARGET_DISABLE_POSTRENDER_CLEANUP=true`。
- `frameworks/native` `4daa3b2586`：设备设置
  `debug.sf.disable_backpressure=1`。
- `frameworks/native` `b7229b2a65`：32 位 legacy gralloc usage bits。
- `frameworks/native` `9dc4962c65`：旧 RenderEngine/Adreno texture 生命周期。

`frameworks/base` `a42a054824ab` 是整个 HWUI 回退到早期 Android 13，提交说明
针对 Adreno 3xx GPU page fault。aries 确实是 Adreno 320，但现有日志只有旧 EGL
警告，没有明确 GPU page fault。它有相关性但改动面大，归为 **高风险条件性保留**。

`frameworks/native` `1054f3b54e` 的 streaming video flicker 修复也有设备相关性，
但不是启动必需；应通过视频播放 A/B 决定。

### 4.6 其余 build 和 sepolicy wiring

- `device/lineage/sepolicy` `921e1a1`：恢复 msm8960 所在的 ultra-legacy QCOM
  policy 分支，保留。
- `system/sepolicy` `9f4718830`：aries 使用 eMMC `mmcblk0`，storaged 读取
  `/sys/block/mmcblk0/stat` 的规则有直接作用，保留。
- `vendor/lineage` `dc816852`：设备树实际设置三项
  `TARGET_KERNEL_ADDITIONAL_FLAGS` 以指定 Clang host tools 和 host linker 路径，
  保留。

## 5. 可直接精简或当前无效果的偏移

### 5.1 完全不使用的仓库

以下 fork 可以从 `android/snippets/tiger-cave.xml` 中整体移除：

- `hardware/qcom/audio`：2 个提交均不作用于实际的
  `hardware/qcom-caf/msm8960/audio`。
- `hardware/qcom/display`：60 个提交主要服务 msm8974/8084/8994；即使标题含
  msm8960，当前 aries 也没有选中该项目路径。
- `hardware/qcom/media`：24 个提交主要服务 msm8974，当前 aries 使用独立 CAF
  msm8960 media。
- `packages/inputmethods/LatinIME`：`22454c716`、`441e10681`、
  `4c4d2cac0` 是输入法功能/主题，不是硬件兼容。
- `vendor/qcom/opensource/power` `fc0b41c`：只删除其他平台源文件中的重复
  interaction/launch handler；msm8960 编译 `power-8960.c`，该提交不改变其产物。

### 5.2 `frameworks/base` 可精简提交

以下提交不属于 aries 兼容，或在当前配置下不改变运行时行为：

- `fd15e51bf795`：设备无 biometric/fingerprint HAL。
- `a2aed032b182`：吞掉 SensorPrivacyService SecurityException，属于掩盖异常的 hack。
- `02d98d8e6b6a`：只隐藏 vendor mismatch 警告。
- `ef9287b0fc8d`：只去除旧 target SDK app 弹窗。
- `3ea3c06b7ddb`：面向 max brightness 2047/4095；aries 实际为 255。
- `3b9afcd2e356`：新增旋转时间戳 bool，但设备 overlay 未启用。
- `8855637b1ecd`：设备没有 `ro.config.low_ram=true`，最终仍启用 multiprocess
  WebView，与上游行为相同。
- `19718ac4fe1f`、`9fdc57d6fc3e`：property 未设置，而且默认值仍是上游的
  `true` 和 `600000`，没有行为变化。
- `db2f85d1b704`、`84fdf3f1bc01`：stretch/ripple UI 风格和性能偏好，不是 HAL
  兼容；若保留应明确归入产品体验，而不是 legacy bring-up。
- `7f13e04686ff`：未设置 `ro.config.night_mode_on_battery_saver=false`，默认仍为
  `true`，完全等同上游。

### 5.3 `frameworks/native` 可精简提交

- `c5f113cbfc` 与 `71351e8ad3` 完全互相抵消，当前相对上游没有净差异。
- `1884a02271` 只压制 binder 日志。
- `a96e43752c`、`4be6fca749`、`c782637ce8` 是可变刷新率/窗口投票策略；aries
  只有固定 60 Hz 显示模式。
- `2d649435a2` 是 DisplayPort 断连处理，设备没有 DP。
- `b361a429a8` 是 input/display port association fallback，设备没有对应配置。
- `4212c15f8b`、`1423a6c358`、`a35a46e505` 是通用 shadow/race/CTS 修复，
  没有 aries 故障证据；不应混在 legacy 兼容 fork 中。
- `0eec776275` 是通用 binder fork 后关闭 fd 的正确性修复，不是 aries 特有；
  如认为有价值，应单独上游化，不应以旧设备兼容名义保留。
- `a34d3a7dea` 是全局 jank 策略调整，属于条件性性能补丁。
- `7710e7052e` 只影响旧 VNDK 的 OBB 迁移脚本，属于升级场景可选项。

### 5.4 Radio、netd、vendor build 中未启用项

- `frameworks/opt/telephony` `240ffda98e`、`169e6c5475`：分别要求
  `ro.telephony.ril.config=simactivation`、`legacypollstate`，当前 property 为空。
- `frameworks/opt/telephony` `7f1a5e93a4`：设备没有旧 compat IMS service。
- `hardware/ril` `af2fc6d`：设备没有自定义 `ril_commands.h` overlay，当前只会
  重新包含仓库自己的 header。
- `system/netd` `d33c0292` 与 `vendor/lineage` `ab90c72c`：
  `TARGET_NEEDS_NETD_DIRECT_CONNECT_RULE` 为空。
- `vendor/lineage` `15111b1e`：设备没有 `BOARD_CUSTOM_KERNEL_MK`。
- `hardware/interfaces` `0dd7d01b7`：全树没有 `vendor800_1()` 调用者。

`system/core` `a5bbe1c8f` 是 Samsung healthd 构建补丁。它删除了
`ro.charger.disable_init_blank` 的处理，而 aries 明确设置了该 property；当前设备已有独立
charger/backlight 修复，因此该提交不应留在通用兼容组。移除前只需验证一次
`m charger` 和关机充电显示。

## 6. 条件性成组修改

### 6.1 jemalloc

当前 allocator 偏移由以下提交组成：

- `bionic` `d43738cb8`、`1269e6f37`。
- `external/jemalloc_new` `32edb932`、`caabd5cb`、`a4cd0baf`。

这组修改当前确实进入 32 位产物，并与 `MALLOC_SVELTE=true` 的低内存目标相符，
但没有证据表明 Android 13 Scudo 在此设备上必然无法启动。结论是“有意义但未证明必需”。
只能整组 A/B：恢复 Scudo 后至少验证连续冷启动、SystemUI/WebView、camera、Bluetooth
以及 30 分钟内存压力；不能只删 jemalloc 的三个适配提交。

`bionic` `f1b575eca` 的 pre-P mutex 行为面向旧 blob，建议继续保留。
`bionic` `1c65474fe`、`8fa3ce963` 的 hosts cache/wildcard 与旧硬件无关，可删除。

### 6.2 Web/UI/图形性能

以下项目有可能改善旧 GPU/低性能设备，但不应标为启动必需：

- `frameworks/base` `a42a054824ab`：HWUI 大回退，优先做 GPU 压力 A/B。
- `frameworks/native` `1054f3b54e`：视频 flicker。
- `frameworks/native` `a34d3a7dea`：frame skip/jank 策略。
- `packages/modules/Connectivity` `ac66c88ab`：无 BPF 时恢复 traffic indicator。

## 7. msm8960 CAF HAL 和 Xiaomi 设备仓库

这些仓库没有可直接对比的官方 LineageOS 20.0 msm8960 基线，应视为设备专用依赖，
不能与上面的通用 fork 一起删除。

### 7.1 msm8960 CAF HAL

- `hardware/qcom-caf/msm8960/audio`：20.0 相对本地 19.1 仅增加
  `d54450c22b`，修复 visualizer typedef 编译冲突；保留。
- `hardware/qcom-caf/msm8960/display`：20.0 与本地 19.1 代码相同；仓库本身必需，
  但没有 20.0 额外代码偏移。
- `hardware/qcom-caf/msm8960/media`：仅增加 `9889833622`，修复 Clang 对非法
  logical constant 的编译错误；保留。

### 7.2 device/vendor/kernel 增量

`device/xiaomi/aries` 和 `vendor/xiaomi/aries` 的 20.0 分支当前与本地 19.1
指向相同提交，没有额外代码偏移。

`device/xiaomi/msm8960-common` 有 13 个 20.0 增量，可归为：

- Android 13 build/product：`2aa044a`、`c4aad3a`、`750742d`、`c565def`。
- camera 枚举、metadata、恢复和 PP race：`7938142`、`fbdeaa6`、`7c4093e`、
  `1175351`、`16609c9`。
- Bluetooth property：`73d1f0f`。
- hwrng/boot/charger/display：`4fe051a`、`4004057`、`cf0275a`。

这些提交均直接对应已经遇到的编译、相机、熵、关机充电或早期开屏问题；继续保留。

`vendor/xiaomi/msm8960-common` 仅有 `d065201`，直接 patch 原厂 camera blob，
用于去掉运行时 preload shim；这是当前 camera 方案的一部分，保留。

`kernel/xiaomi/aries` 有 29 个 20.0 增量：

- 从 `e98be25b41e` 到 `2b94a77cd34` 的 26 个 random/hwrng/ChaCha20 backport，
  解决 Android 13 BoringSSL/getrandom 早期熵问题。
- `3000b4f15ec`：完整 persistent RAM console，便于保留 panic 日志。
- `cbeda4606f7`：camera stream teardown/recovery。
- `83008308084`：早期开屏同步。

该 kernel 组改动风险高，但每一组都对应实机故障，当前不属于清理对象。

## 8. manifest 精简建议

`android` 仓库的 `c02014a` 仍有意义，因为它固定了可重复同步的 fork；但当前
`snippets/tiger-cave.xml` 应在验证后移除以下五个 project override：

- `hardware/qcom/audio`
- `hardware/qcom/display`
- `hardware/qcom/media`
- `packages/inputmethods/LatinIME`
- `vendor/qcom/opensource/power`

随后再按仓库内的可移除列表清理混合 fork。推荐验证顺序：

1. 先移除五个整个仓库 override，完整编译并验证 audio/display/media/camera。
2. 清理 `frameworks/base` 明确无效果项和 `frameworks/native` 无关项。
3. 清理未启用的 camera-in-mediaserver、boottime camera、netd direct-route、旧 IMS/
   simactivation 接口。
4. 最后才 A/B jemalloc、HWUI 回退和 Android 13 camera 大回退。

这样能先消除确定无用的偏移，同时避免再次破坏目前已经稳定的 camera 和 boot 路径。
