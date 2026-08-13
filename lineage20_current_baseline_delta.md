# lineage-20.0 当前公共源码基线偏移

日期：2026-08-10

## 1. 范围与结论

本文记录当前各仓库现行 `lineage-20.0` 分支相对 LineageOS 20.0 manifest
所选上游基线的已提交偏移。WLAN 使用当前 manifest 指定的
`lineage-20.0-caf` 分支。

- 只统计当前构建基线使用的现行分支，不读取或统计任何其他分支。
- 当前共有 24 个偏移项目、75 个上游基线之上的提交。
- `android/snippets/tiger-cave.xml` 当前替换 23 个公共源码项目，并额外声明
  3 个 msm8960 CAF HAL 项目。
- 公共源码偏移没有修改 `camera`、`camera2`、`cameraservice` 或 HAL1 framework
  路径。
- `frameworks/base` 已使用原版 Android 13 HWUI，仅保留 cgroup v1 freezer
  兼容。
- `hardware/interfaces` 已完全恢复 LineageOS 基线，不再由 tiger-cave manifest
  覆盖。
- `frameworks/av` 已移除 Audio HAL 2.0 framework 恢复，当前设备侧声明 HIDL
  Audio 4.0。
- `hardware/ril` 已移除额外的 hwbinder mmap 调整，只保留旧 RIL 与 IOem
  兼容。
- 本文不包含 `device/xiaomi`、`vendor/xiaomi`、`kernel/xiaomi`。
- 本文不统计 `hardware/qcom-caf/msm8960/{audio,display,media}` 的提交数；这些是
  设备专用新增项目，LineageOS 20.0 manifest 没有可按同一口径比较的 msm8960
  分支。
- 统计以 `android/lineage-20.0` 当前 manifest 为准。当前工作树中的通用
  `hardware/qcom/{audio,display,media}` 和 `vendor/qcom/opensource/power` 仍停留在
  旧 tiger-cave 本地分支，但已不受当前 snippet 管理，因此不计入可复现基线。
- 表中的提交数均由 `git rev-list --count <baseline>..HEAD` 重新计算，且所有基线
  都是当前 HEAD 的祖先。

## 2. 当前基线快照

| 项目 | 上游基线 | 当前 HEAD | 提交数 |
|---|---|---|---:|
| `android` | `lineage-20.0@0f523488ee3f` | `21f0ab2fef6b` | 3 |
| `art` | `lineage-20.0@fab9816357b7` | `32284aa66dfa` | 1 |
| `bionic` | `lineage-20.0@e0aac7df6f58` | `92d73906409e` | 4 |
| `device/lineage/sepolicy` | `lineage-20.0@ca9c8a7317af` | `3d6327b10c8f` | 1 |
| `external/jemalloc_new` | `lineage-20.0@f12284f3a513` | `a4cd0baf24bf` | 3 |
| `external/perfetto` | `lineage-20.0@8e2bd3722b17` | `1b236f51ab46` | 1 |
| `frameworks/av` | `lineage-20.0@9309f12a7c62` | `abeec182667f` | 9 |
| `frameworks/base` | `lineage-20.0@45a6bfd66cd8` | `05feddeedfc3` | 4 |
| `frameworks/libs/net` | `lineage-20.0@2ed747831975` | `448920bbb577` | 1 |
| `frameworks/native` | `lineage-20.0@915ad642e331` | `9ac36150a1dd` | 7 |
| `frameworks/opt/telephony` | `lineage-20.0@cf575f8e3f5a` | `979c875bfea2` | 5 |
| `hardware/lineage/interfaces` | `lineage-20.0@56bf43755bdc` | `62b141db8fab` | 5 |
| `hardware/qcom-caf/wlan` | `lineage-20.0-caf@b93dc5e7fcfe` | `75415e598086` | 2 |
| `hardware/ril` | `lineage-20.0@ff9403ff624c` | `ddb1f4817ff6` | 5 |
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
| **合计** | | | **75** |

## 3. Manifest

### `android`（3）

| 提交 | 作用 |
|---|---|
| `c02014a` | 增加 `tiger-cave` remote、override snippet，并从默认 manifest 引入该 snippet。 |
| `3071fae` | 将 override 集合精简为实际使用的 legacy compatibility 仓库，并保留三个 msm8960 CAF HAL 项目。 |
| `21f0ab2` | 移除 `hardware/interfaces` override，使该仓库重新直接使用 LineageOS 20.0。 |

当前 snippet 包含：

- 23 个 `remove-project` + tiger-cave 同路径替换项目。
- 3 个设备专用 msm8960 CAF 项目：`audio`、`display`、`media`。
- 不再覆盖 `hardware/interfaces`、通用 `hardware/qcom/{audio,display,media}`、
  `packages/apps/Nfc`、`packages/inputmethods/LatinIME` 和
  `vendor/qcom/opensource/power`。

三个新增 msm8960 CAF 项目的当前 HEAD 为：

| 项目 | 当前 HEAD |
|---|---|
| `hardware/qcom-caf/msm8960/audio` | `d54450c22bf3` |
| `hardware/qcom-caf/msm8960/display` | `ddc9cb920c0e` |
| `hardware/qcom-caf/msm8960/media` | `9889833622c1` |

## 4. 运行库、allocator 与 memfd

### `art`（1）

| 提交 | 作用 |
|---|---|
| `32284aa66d` | 设备声明已 backport `memfd_create` 时，不再因内核版本低于 3.17 禁用 ART memfd。 |

### `bionic`（4）

| 提交 | 作用 |
|---|---|
| `6876f5a07` | 恢复逐进程 target SDK override，为旧 vendor 进程提供兼容行为。 |
| `d0c9f1845` | 对低 target SDK 进程恢复 Android P 以前的 pthread mutex 语义。 |
| `fb408bf0f` | 移除 32 位独立 scudo-free libc 变体，为统一 allocator 路径清理配置。 |
| `92d739064` | 将 bionic 默认 allocator 从 Scudo 切换为 jemalloc。 |

### `external/jemalloc_new`（3）

| 提交 | 作用 |
|---|---|
| `32edb932` | 固定使用内存 overcommit 环境，减少运行时判断。 |
| `caabd5cb` | 移除 Android 不使用的 jemalloc 配置字符串解析。 |
| `a4cd0baf` | 移除 THP 支持，避免 Linux 3.4 进入未验证路径。 |

### `external/perfetto`（1）

| 提交 | 作用 |
|---|---|
| `1b236f51ab` | 设备声明 memfd backport 后，允许 Perfetto 在低版本内核使用 `memfd_create`。 |

## 5. Qualcomm 基础策略

### `device/lineage/sepolicy`（1）

| 提交 | 作用 |
|---|---|
| `3d6327b` | 恢复 msm8960 等 ultra-legacy Qualcomm 平台的策略选择和 LiveDisplay QTI 规则。 |

该仓库当前没有 legacy camera HAL1 策略偏移。

## 6. Audio 与 Media Framework

当前 `frameworks/av` 相对上游没有 CameraService、CameraClient、CameraSource、HAL1
framework 或 `libaudiohal@2.0` 修改。设备树当前打包
`android.hardware.audio@4.0-impl` 和 `android.hardware.audio.effect@4.0-impl`。

### `frameworks/av`（9）

| 提交 | 作用 |
|---|---|
| `7d15ee1b2b` | NuPlayer 在 codec 创建失败时安全退出。 |
| `2a4a4cc76b` | legacy QCOM OMX 下不发送旧 codec 无法处理的 dataspace change。 |
| `4227fbf114` | 允许 ACodec 处理空 vendor parameter 集合。 |
| `22c8f261ea` | OMX observer 死亡时释放相关 buffer。 |
| `2f1125084b` | `native_window_set_usage` 保留 64 位 usage bits。 |
| `aa41cd1ca0` | 修复 OMX 锁超时后 buffer 未释放的问题。 |
| `026d401032` | 修复 CAF 设备通话中的蓝牙音频路由和设备选择。 |
| `43475277f0` | 在三种 SCO 输出设备之间提供 fallback。 |
| `abeec18266` | `TARGET_USES_QCOM_BSP_LEGACY=true` 时启用旧 Qualcomm adaptive playback。 |

`hardware/interfaces` 当前 HEAD 与 LineageOS 20.0 基线一致，因此 Audio 4.0 不再依赖
额外的 Audio 2.0 service 或 Bluetooth AIDL Audio 回退。

## 7. cgroup v1、no-BPF 与旧网络 ABI

### `frameworks/base`（4）

| 提交 | 作用 |
|---|---|
| `2cf43110d545` | CachedAppOptimizer 不使用新的 cgroup API 查找 freezer 路径。 |
| `ca01db07d00f` | 恢复 system_server 中的 native freezer 启用代码。 |
| `785dec785f5b` | 恢复 legacy freezer 固定路径处理。 |
| `05feddeedfc3` | 将 CachedAppOptimizer freezer 完整切回 cgroup v1。 |

当前 `frameworks/base` 除 CachedAppOptimizer 的 cgroup v1 freezer 外没有其他偏移；
HWUI 与 LineageOS 20.0 基线一致。

### `frameworks/libs/net`（1）

| 提交 | 作用 |
|---|---|
| `448920bb` | BPF map 无法打开时返回无效状态，而不是终止 `system_server`。 |

### `packages/modules/Connectivity`（4）

| 提交 | 作用 |
|---|---|
| `9e3d06ff5` | 允许 BPF 程序加载失败。 |
| `f2e46aad2` | 使用可返回失败的 `BpfMap::isOk()`，避免 fatal assert。 |
| `de0a66a27` | 无可用 BPF map 时跳过 UID map 删除。 |
| `ac66c88ab` | 为无完整 BPF 的设备恢复传统流量指示数据。 |

### `packages/modules/NetworkStack`（2）

| 提交 | 作用 |
|---|---|
| `9948e37f9` | 不按 Android T 的新结构强制解析 Linux 3.4 netlink event。 |
| `533d05119` | 旧内核可跳过不兼容的 TCP info 解析。 |

### `system/bpf`（2）

| 提交 | 作用 |
|---|---|
| `f780424` | 增加 no-BPF/fallback 构建和启动路径。 |
| `81aebe0` | 不强制探测 BPF array 非零索引写入能力。 |

### `system/core`（2）

| 提交 | 作用 |
|---|---|
| `a524da6cd` | 缺少完整 cgroup v2 控制器时不把 service process-group 创建失败作为致命错误。 |
| `e1efcaaa1` | 将 `libprocessgroup` freezer 切回 cgroup v1。 |

### `system/netd`（2）

| 提交 | 作用 |
|---|---|
| `4e63db08` | 增加 netd 的 no-BPF/fallback 路径。 |
| `73f9ba4c` | cgroup/BPF 初始化失败时不 abort netd。 |

这些提交仍是一组：当前 3.4 内核只提供部分 BPF backport 和 root-only cgroup2
facade，不能提供 Android 13 所需的完整 BPF 程序、cgroup v2 子层级及 v2 freezer。

## 8. SurfaceFlinger 与旧图形栈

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

当前 legacy graphics 公共源码链只包含 `frameworks/native` 与
`vendor/lineage` 暴露的 post-render cleanup 开关，不再包含 HWUI 整体回退。

## 9. Telephony 与 RIL

### `frameworks/opt/telephony`（5）

| 提交 | 作用 |
|---|---|
| `b72942d42e` | 避免以无效 subId 构造 subscription URI。 |
| `23f2a4e77f` | 为 2G 注册恢复正确的 signal strength 处理。 |
| `9286644b65` | 修复旧 modem data detach 状态未通知 framework。 |
| `179c48dbae` | SPN 必须显示时忽略 PLMN bit。 |
| `979c875bfe` | 恢复 Telephony `IOem`/OEM hook 接口。 |

### `hardware/ril`（5）

| 提交 | 作用 |
|---|---|
| `1c2d864` | 校验 RIL command id 数组边界。 |
| `59a8e14` | 修复旧 modem 的手动运营商选择。 |
| `1948129` | 恢复 RIL v6、v8 和 v9 兼容层。 |
| `be4d653` | 修正恢复 IOem 后 `libril/Android.mk` 的多余续行符。 |
| `ddb1f48` | 恢复 libril/rild 的 `IOem` 服务和 OEM hook command 表。 |

当前不再修改 rild hwbinder mmap 大小。

## 10. Wi-Fi、Bluetooth、USB 与 adb

### `hardware/lineage/interfaces`（5）

| 提交 | 作用 |
|---|---|
| `0a0d7ab` | legacy Wi-Fi HAL 1.0 支持动态创建和删除 STA/SAP 接口。 |
| `3bb3bad` | 修复 legacy Wi-Fi HIDL 在 Android T 下的编译。 |
| `1b7ad45` | 统一 legacy channel width 转换返回类型。 |
| `5254703` | 处理旧 `wifi.h` 的 `NAN` 宏冲突。 |
| `62b141d` | basic USB HAL override AOSP/QTI 同名实现。 |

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
| `4a8e368e10` | 旧控制器拒绝新的 LE event mask 时继续初始化。 |
| `4b0f81313d` | 容忍 malformed LE vendor capability response，并延长初始化等待时间。 |

### `packages/modules/Wifi`（1）

| 提交 | 作用 |
|---|---|
| `9e9c89bfc2` | 恢复 `mWifiLinkLayerStatsSupported` 能力计数。 |

## 11. SELinux 与构建开关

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
| `5a907653` | 将 `TARGET_KERNEL_ADDITIONAL_FLAGS` 传入 Clang kernel make。 |

`vendor/lineage` 当前没有 CameraParameters 或 HAL1 camera Soong 接口偏移。

## 12. 当前依赖关系

- memfd：`vendor/lineage` + `art` + `external/perfetto`。
- allocator：`bionic` + `external/jemalloc_new`，必须按整组理解。
- no-BPF/cgroup v1：`frameworks/libs/net` + `packages/modules/Connectivity` +
  `packages/modules/NetworkStack` + `system/bpf` + `system/core` + `system/netd` +
  `frameworks/base`。
- legacy RIL/IOem：`frameworks/opt/telephony` + `hardware/ril` + `bionic` 的低
  target SDK/mutex 行为。
- legacy graphics：`frameworks/native` + `vendor/lineage` 的 post-render cleanup
  开关；HWUI 当前为上游实现。
- legacy Bluetooth：`packages/modules/Bluetooth` + `system/sepolicy`；通话 SCO
  路由还依赖 `frameworks/av`。
- legacy Wi-Fi：`hardware/lineage/interfaces` + `hardware/qcom-caf/wlan` +
  `packages/modules/Wifi`。
- legacy USB/adb：`hardware/lineage/interfaces` + `packages/modules/adb`。
- Qualcomm legacy media：`frameworks/av` + `vendor/lineage` 的
  `TARGET_USES_QCOM_BSP_LEGACY`。
- HAL3-on-HAL1 camera：只位于 Xiaomi 设备侧，公共 framework 当前使用原版
  LineageOS 20.0 camera 实现。

## 13. 已恢复为上游、当前不计入的项目

下列仓库当前 HEAD 与 LineageOS 20.0 基线一致，或者当前 manifest 已不再覆盖它们：

| 项目 | 当前状态 |
|---|---|
| `hardware/interfaces` | 原版 LineageOS；不再包含 Audio 2.0 service、audio binder threadpool 或 Bluetooth AIDL Audio 回退。 |
| `packages/apps/Nfc` | 原版 LineageOS；aries 不打包 NFC 功能。 |
| `packages/inputmethods/LatinIME` | 原版 LineageOS。 |
| `vendor/qcom/opensource/power` | 当前 manifest 直接选择 LineageOS；本地旧分支仍多 1 个与 msm8960 无关的提交，不计入本基线。 |
| `hardware/qcom/{audio,display,media}` | 当前 manifest 直接选择 LineageOS；本地旧分支仍保留 2/60/24 个历史提交，aries 改用单独的 msm8960 CAF 项目。 |

因此，在现有工作树直接编译与从当前 tiger-cave manifest 全新同步并不完全等价。
要验证可复现基线，应先让上述四个非 override 项目回到 manifest revision；本文没有
修改这些本地分支。

公共源码当前还明确不包含以下偏移：

- Android 13 CameraService/HAL1 framework 回退。
- Camera override-to-portrait、rotate-and-crop、readout timestamp、watchdog 和
  stream use case 回退。
- Qualcomm CameraParameters 公共 framework/Soong 接口。
- Audio HAL 2.0 framework/service 恢复。
- Adreno 3xx HWUI 整体回退。
- rild hwbinder mmap 大小调整。

## 14. 当前验证与后续重点

- `frameworks/base` 原版 HWUI 已单独编译为 `libhwui.so`、推送到 aries，并完成
  一轮重启、设置/桌面切换、息屏唤醒和 GPU fault 日志检查；未出现
  SurfaceFlinger、SystemUI、Launcher 崩溃或 KGSL/IOMMU page fault。
- 当前日志仍可能出现旧 EGL blob 的 `Unable to match the desired swap behavior`，
  但现有验证中没有导致进程退出。
- 部分 BPF 程序仍无法在 3.4 内核加载，root-only cgroup2 facade 也不支持 Android
  进程子层级，因此 no-BPF/cgroup v1 兼容链当前不能删除。
- 后续完整发布包仍应执行 `lunch lineage_aries-userdebug`、`mka bacon`，并重点验证
  Audio 4.0 的扬声器、听筒、录音、耳机、通话和 Bluetooth SCO。
- 图形稳定性需要继续覆盖长时间应用切换、内存压力、截图/录屏和多轮重启，才能
  最终确认不再需要 HWUI 回退。
