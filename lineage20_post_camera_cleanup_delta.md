# lineage-20.0 移除公共源码相机补丁后的剩余偏移

日期：2026-08-10

## 1. 范围与结论

本文记录当前 `lineage-20.0` 公共源码分支相对 LineageOS 20.0 manifest
所选基线的全部剩余偏移。清理前状态见
`docs/lineage20_current_lineageos_delta.md`。

- 当前共有 25 个偏移项目、80 个基线之上的提交。
- 清理前为 25 个项目、128 个提交；本次共移除 48 个相机相关提交。
- 当前公共源码偏移没有修改 `camera`、`camera2` 或 `cameraservice` 路径。
- 六个清理前分支保存在本地 `lineage-20.0-camera-backup`。
- `frameworks/av` 的备份分支额外包含实机验证过的 Android 13 Camera Parcel
  兼容提交 `23d8e70ed0`。
- Xiaomi 设备侧 HAL3-on-HAL1 adapter 保持不变，不属于本次公共源码清理范围。
- 本文不包含 `device/xiaomi`、`vendor/xiaomi`、`kernel/xiaomi`。
- 本文不包含 `hardware/qcom-caf/msm8960/{audio,display,media}`；LineageOS 20.0
  没有可按同一口径比较的 msm8960 分支。
- 本次分支重建后尚未进行完整系统编译。

## 2. 本次相机清理

| 项目 | 清理前 | 当前 | 移除 | 相机备份 HEAD |
|---|---:|---:|---:|---|
| `device/lineage/sepolicy` | 2 | 1 | 1 | `921e1a16bb8` |
| `frameworks/av` | 43 | 10 | 33 | `23d8e70ed010` |
| `frameworks/base` | 16 | 5 | 11 | `a70e95bcb1ee` |
| `hardware/lineage/interfaces` | 6 | 5 | 1 | `4cfd67ba3d90` |
| `system/core` | 3 | 2 | 1 | `33f1b4f34ebf` |
| `vendor/lineage` | 7 | 6 | 1 | `9f93f4a8add2` |
| **合计** | **77** | **29** | **48** | |

从当前分支移除的功能组包括：

- Android 13 CameraService 到 Android 12 状态的大规模回退。
- HAL1 framework、camera2 legacy shim 和旧 CameraClient API 恢复。
- Qualcomm CameraParameters、frame type、preview fd 和旧录像路径扩展。
- camera override-to-portrait、rotate-and-crop、readout timestamp、watchdog、
  stream use case 等回退链。
- legacy camera HAL1 SELinux 策略和 camera 1.0 interface 编译补丁。
- `TARGET_SPECIFIC_CAMERA_PARAMETER_LIBRARY` 的公共 Soong 接口。
- 清理前 CameraService 上补充的 Android 13 Parcel 字段修复。

设备树中的 adapter 现在对接原版 Android 13 Camera framework；上述旧 framework
相机链仅保留在备份分支，供 A/B 或回退使用。

## 3. 当前基线快照

| 项目 | 基线 | 当前 HEAD | 提交数 |
|---|---|---|---:|
| `android` | `lineage-20.0@0f523488ee3f` | `3071fae4c55c` | 2 |
| `art` | `lineage-20.0@fab9816357b7` | `32284aa66dfa` | 1 |
| `bionic` | `lineage-20.0@e0aac7df6f58` | `92d73906409e` | 4 |
| `device/lineage/sepolicy` | `lineage-20.0@ca9c8a7317af` | `3d6327b10c8f` | 1 |
| `external/jemalloc_new` | `lineage-20.0@f12284f3a513` | `a4cd0baf24bf` | 3 |
| `external/perfetto` | `lineage-20.0@8e2bd3722b17` | `1b236f51ab46` | 1 |
| `frameworks/av` | `lineage-20.0@9309f12a7c62` | `55275f24aca1` | 10 |
| `frameworks/base` | `lineage-20.0@45a6bfd66cd8` | `fd45ba6836d4` | 5 |
| `frameworks/libs/net` | `lineage-20.0@2ed747831975` | `448920bbb577` | 1 |
| `frameworks/native` | `lineage-20.0@915ad642e331` | `9ac36150a1dd` | 7 |
| `frameworks/opt/telephony` | `lineage-20.0@cf575f8e3f5a` | `979c875bfea2` | 5 |
| `hardware/interfaces` | `lineage-20.0@2f83e1bda953` | `c500997363d4` | 3 |
| `hardware/lineage/interfaces` | `lineage-20.0@56bf43755bdc` | `62b141db8fab` | 5 |
| `hardware/qcom-caf/wlan` | `lineage-20.0-caf@b93dc5e7fcfe` | `75415e598086` | 2 |
| `hardware/ril` | `lineage-20.0@ff9403ff624c` | `39e2ac4e48d8` | 6 |
| `packages/modules/adb` | `lineage-20.0@18b2072d15d5` | `ed951f12f3d4` | 1 |
| `packages/modules/Bluetooth` | `lineage-20.0@cc99f0fd214b` | `4b0f81313da4` | 2 |
| `packages/modules/Connectivity` | `lineage-20.0@205270f5728b` | `ac66c88abf2a` | 4 |
| `packages/modules/NetworkStack` | `lineage-20.0@bcb71d313294` | `533d05119718` | 2 |
| `packages/modules/Wifi` | `lineage-20.0@4b25fba79161` | `9e9c89bfc2f5` | 1 |
| `system/bpf` | `lineage-20.0@674313baa088` | `81aebe0c2136` | 2 |
| `system/core` | `lineage-20.0@c0500ffe2cc2` | `e1efcaaa16c9` | 2 |
| `system/netd` | `lineage-20.0@43d137e94717` | `73f9ba4cce33` | 2 |
| `system/sepolicy` | `lineage-20.0@60f5720f9392` | `0671204a9891` | 2 |
| `vendor/lineage` | `lineage-20.0@e855b4699862` | `5a9076538d15` | 6 |
| **合计** | | | **80** |

## 4. Manifest

### `android`（2）

| 提交 | 作用 |
|---|---|
| `c02014a` | 增加 `tiger-cave` remote 和 compatibility fork snippet。 |
| `3071fae` | 精简 override 项目，只保留当前 legacy compatibility 仓库和 msm8960 CAF HAL。 |

## 5. 运行库、内存分配与旧内核

### `art`（1）

| 提交 | 作用 |
|---|---|
| `32284aa66d` | 设备声明已 backport `memfd_create` 时，不再因内核版本低于 3.17 禁用 ART memfd。 |

### `bionic`（4）

| 提交 | 作用 |
|---|---|
| `6876f5a07` | 恢复逐进程 target SDK override，为旧 vendor 进程提供兼容行为。 |
| `d0c9f1845` | 对低 target SDK 进程恢复 Android P 以前的 pthread mutex 语义。该逻辑也可帮助旧 RIL、audio 等 blob，不是相机专用。 |
| `fb408bf0f` | 移除 32 位独立 scudo-free libc 变体，为统一 allocator 路径清理配置。 |
| `92d739064` | 将 bionic 默认 allocator 从 Scudo 切换为 jemalloc。 |

### `external/jemalloc_new`（3）

| 提交 | 作用 |
|---|---|
| `32edb932` | 固定使用内存 overcommit 环境，减少运行时判断。 |
| `caabd5cb` | 移除 Android 不使用的 jemalloc 配置字符串解析。 |
| `a4cd0baf` | 移除 THP 支持，避免旧内核走未验证路径。 |

### `external/perfetto`（1）

| 提交 | 作用 |
|---|---|
| `1b236f51ab` | 设备声明 memfd backport 后，允许 Perfetto 在低版本内核使用 `memfd_create`。 |

## 6. SELinux 基础策略

### `device/lineage/sepolicy`（1）

| 提交 | 作用 |
|---|---|
| `3d6327b` | 恢复 msm8960 等 ultra-legacy Qualcomm 平台的策略选择和 LiveDisplay QTI 规则；HAL1 camera policy 已移除。 |

## 7. Audio 与 Media Framework

当前 `frameworks/av` 相对上游不再包含 CameraService、CameraClient、CameraSource
或 HAL1 framework 修改。

### `frameworks/av`（10）

| 提交 | 作用 |
|---|---|
| `f849c58f45` | 恢复 `libaudiohal@2.0` 客户端和版本探测。当前 aries 声明 HIDL Audio 2.0，因此仍然需要；迁移到 HIDL Audio 4.0 后可评估删除。 |
| `5ec01849c3` | NuPlayer 在 codec 创建失败时安全退出。 |
| `51c239ecf8` | legacy QCOM OMX 下不发送旧 codec 无法处理的 dataspace change。 |
| `5de94f4388` | 允许 ACodec 处理空 vendor parameter 集合。 |
| `abda3c101a` | OMX observer 死亡时释放相关 buffer。 |
| `2ef47c2527` | `native_window_set_usage` 保留 64 位 usage bits。 |
| `6f226df7df` | 修复 OMX 锁超时后 buffer 未释放的问题。 |
| `6d079f3ee4` | 修复 CAF 设备通话中的蓝牙音频路由和设备选择。 |
| `3490909fae` | 在三种 SCO 输出设备之间提供 fallback。 |
| `55275f24ac` | `TARGET_USES_QCOM_BSP_LEGACY=true` 时启用旧 Qualcomm adaptive playback。 |

### `hardware/interfaces`（3）

| 提交 | 作用 |
|---|---|
| `d6254eab96` | 将 Audio 2.0 descriptor 恢复到多版本 audio service 注册列表。 |
| `195022a33a` | 恢复旧 audio service 使用的 HIDL RPC threadpool 模型。aries 当前使用 passthrough 2.0，应在 Audio 4.0 A/B 中重新确认该提交是否仍有实际效果。 |
| `c500997363` | 不默认加载 Bluetooth AIDL Audio HAL，继续使用旧 Bluetooth Audio HIDL 路径。 |

## 8. cgroup v1、no-BPF 与网络

### `frameworks/base`（5）

| 提交 | 作用 |
|---|---|
| `ecf2279d15cc` | 将 HWUI 回退到 `android-13.0.0_r13`，规避 legacy Adreno 3xx GPU page fault。 |
| `266e04efdaa2` | CachedAppOptimizer 不使用新 cgroup API 查找 freezer 路径。 |
| `de0d3b1c3a71` | 恢复 system_server 中的 native freezer 启用代码。 |
| `33c35569384d` | 恢复 legacy freezer 固定路径处理。 |
| `fd45ba6836d4` | 将 CachedAppOptimizer freezer 完整切回 cgroup v1。 |

### `frameworks/libs/net`（1）

| 提交 | 作用 |
|---|---|
| `448920bb` | BPF map 无法打开时返回无效状态，而不是终止 `system_server`。 |

### `packages/modules/Connectivity`（4）

| 提交 | 作用 |
|---|---|
| `9e3d06ff5` | 允许 BPF 程序加载失败。 |
| `f2e46aad2` | 使用可返回失败的 `BpfMap::isOk()`，避免 fatal assert。 |
| `de0a66a27` | 无 BPF map 时跳过 UID map 删除。 |
| `ac66c88ab` | 为无 BPF 设备恢复传统流量指示数据。 |

### `packages/modules/NetworkStack`（2）

| 提交 | 作用 |
|---|---|
| `9948e37f9` | 不按 Android T 的新结构解析旧内核 netlink event。 |
| `533d05119` | 旧内核可跳过不兼容的 TCP info 解析。 |

### `system/bpf`（2）

| 提交 | 作用 |
|---|---|
| `f780424` | 增加 no-BPF 构建和启动路径。 |
| `81aebe0` | 不强制探测 BPF array 非零索引写入能力。 |

### `system/core`（2）

| 提交 | 作用 |
|---|---|
| `a524da6cd` | 缺少 cgroup v2 控制器时不作为致命错误。 |
| `e1efcaaa1` | 将 `libprocessgroup` freezer 切回 cgroup v1。HAL1 camera 公共扩展已移除。 |

### `system/netd`（2）

| 提交 | 作用 |
|---|---|
| `4e63db08` | 增加 netd no-BPF 路径。 |
| `73f9ba4c` | cgroup/BPF 初始化失败时不 abort netd。 |

## 9. SurfaceFlinger 与旧图形栈

### `frameworks/native`（7）

| 提交 | 作用 |
|---|---|
| `74beb91883` | 增加禁止清理上一帧资源的 SurfaceFlinger 构建开关。 |
| `5345c4ea75` | 将该开关应用到实体 display。 |
| `0499dfbdcf` | 将该开关应用到 virtual display。 |
| `c6c67b5355` | 恢复 `debug.sf.disable_backpressure=1`。 |
| `a591c64400` | 视频 colorspace 动态变化时更新 native display buffer 属性。 |
| `de094e4366` | 修正旧 32 位 gralloc usage 的符号扩展。 |
| `9ac36150a1` | 恢复 threaded RenderEngine 的 texture 生成和删除操作。 |

## 10. Telephony 与 RIL

### `frameworks/opt/telephony`（5）

| 提交 | 作用 |
|---|---|
| `b72942d42e` | 避免以无效 subId 构造 subscription URI。 |
| `23f2a4e77f` | 为 2G 注册恢复正确的 signal strength 处理。 |
| `9286644b65` | 修复旧 modem data detach 状态未通知 framework。 |
| `179c48dbae` | SPN 必须显示时忽略 PLMN bit。 |
| `979c875bfe` | 恢复 Telephony `IOem`/OEM hook 接口。 |

### `hardware/ril`（6）

| 提交 | 作用 |
|---|---|
| `1c2d864` | 校验 RIL command id 数组边界。 |
| `59a8e14` | 修复旧 modem 的手动运营商选择。 |
| `1948129` | 恢复 RIL v6、v8 和 v9 兼容层。 |
| `4ca91f2` | 将 rild binder mmap 调整为 500 KiB。 |
| `393bd06` | 修正恢复 IOem 后 `libril/Android.mk` 的多余续行符。 |
| `39e2ac4` | 恢复 libril/rild 的 `IOem` 服务和 OEM hook command 表。 |

## 11. Wi-Fi、Bluetooth、USB 与 adb

### `hardware/lineage/interfaces`（5）

| 提交 | 作用 |
|---|---|
| `0a0d7ab` | legacy Wi-Fi HAL 1.0 支持动态创建和删除 STA/SAP 接口。 |
| `3bb3bad` | 修复 legacy Wi-Fi HIDL 在 Android T 下的编译。 |
| `1b7ad45` | 统一 legacy channel width 转换返回类型。 |
| `5254703` | 处理旧 `wifi.h` 的 `NAN` 宏冲突。 |
| `62b141d` | basic USB HAL override AOSP/QTI 同名实现。legacy camera interface 补丁已移除。 |

### `hardware/qcom-caf/wlan`（2）

| 提交 | 作用 |
|---|---|
| `c41d4d6` | 使用与 `u64` 匹配的 `%llx` 输出 TSF。 |
| `75415e5` | 恢复适合旧 qcwcn/wpa_supplicant 接口的 TSF command/attribute 实现。 |

### `packages/modules/adb`（1）

| 提交 | 作用 |
|---|---|
| `ed951f12` | 恢复 legacy FunctionFS gadget 支持。 |

### `packages/modules/Bluetooth`（2）

| 提交 | 作用 |
|---|---|
| `4a8e368e10` | 旧控制器拒绝新 LE event mask 时继续初始化。 |
| `4b0f81313d` | 容忍 malformed LE vendor capability response，并延长初始化等待时间。 |

### `packages/modules/Wifi`（1）

| 提交 | 作用 |
|---|---|
| `9e9c89bfc2` | 恢复 `mWifiLinkLayerStatsSupported` 能力计数。 |

## 12. 设备策略与构建开关

### `system/sepolicy`（2）

| 提交 | 作用 |
|---|---|
| `9f4718830` | 允许 storaged 读取 `/sys/block/mmcblk0/stat`。 |
| `0671204a9` | 为 Bluetooth LE vendor capability property 增加 context 和读取策略。 |

### `vendor/lineage`（6）

| 提交 | 作用 |
|---|---|
| `d8e61e15` | 恢复 pre-UM Qualcomm 平台列表及 BoardConfig 选择。 |
| `9bfe4cae` | 恢复 `TARGET_PROCESS_SDK_VERSION_OVERRIDE` Soong 接口。 |
| `2dc25204` | 恢复 `TARGET_DISABLE_POSTRENDER_CLEANUP` Soong 接口。 |
| `a47f596a` | 恢复 `TARGET_HAS_MEMFD_BACKPORT` Soong 接口。 |
| `f24c3a55` | 恢复 `TARGET_USES_QCOM_BSP_LEGACY` 和 pre-UM media 选择。 |
| `5a907653` | 将 `TARGET_KERNEL_ADDITIONAL_FLAGS` 传入 Clang kernel make。CameraParameters Soong 接口已移除。 |

## 13. 当前依赖关系

- memfd：`vendor/lineage` + `art` + `external/perfetto`。
- allocator：`bionic` + `external/jemalloc_new`。
- Audio HAL 2.0：`frameworks/av` + `hardware/interfaces` + aries device manifest/product packages。
- legacy Bluetooth：`packages/modules/Bluetooth` + `system/sepolicy`；通话 SCO 还依赖
  `frameworks/av`，Bluetooth Audio transport 还涉及 `hardware/interfaces`。
- no-BPF/cgroup v1：`frameworks/libs/net` + `packages/modules/Connectivity` +
  `packages/modules/NetworkStack` + `system/bpf` + `system/core` + `system/netd` +
  `frameworks/base`。
- legacy RIL/IOem：`frameworks/opt/telephony` + `hardware/ril` + `bionic` 的低
  target SDK/mutex 行为。
- legacy graphics：`frameworks/native` + `frameworks/base` HWUI 回退 +
  `vendor/lineage` 的 post-render cleanup 开关。
- HAL3-on-HAL1 camera：仅位于 Xiaomi 设备仓库；公共 framework 当前使用原版
  LineageOS 20.0 Camera 实现。

## 14. 后续验证重点

1. 完整执行 `lunch lineage_aries-userdebug` 和 `mka bacon`，确认移除 HAL1 公共接口后
   Xiaomi HAL3 adapter 及其 legacy backend 仍能完成全量链接。
2. 实机验证相机枚举、前后切换、8 MP JPEG、方向、比例、连续冷启动和 panic 状态。
3. 验证 Audio 2.0 的扬声器、听筒、录音、通话、耳机和 Bluetooth SCO。
4. 可单独 A/B 将 device manifest/product 从 HIDL Audio 2.0 改为 4.0；成功后可继续
   删除 `frameworks/av` 的 `f849c58f45`，并复核 `hardware/interfaces` 的两个 Audio
   service 补丁。
5. 完整编译和实机验证通过前，不覆盖远端 `lineage-20.0`，并保留全部
   `lineage-20.0-camera-backup` 分支。
