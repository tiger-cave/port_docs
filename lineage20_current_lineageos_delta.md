# lineage-20.0 当前相对 LineageOS 的改动

日期：2026-08-10

## 1. 范围与口径

本文记录当前 `tiger-cave` 公共源码分支相对 LineageOS 20.0 manifest 所选基线的
全部偏移，并说明每个提交的作用。

- 包含 `android` manifest 自身和仍由 `snippets/tiger-cave.xml` override 的 24 个
  LineageOS/AOSP 项目。
- AOSP 项目使用本地 `m/lineage-20.0` 作为基线；该 ref 是当前 LineageOS manifest
  实际选中的版本。LineageOS 项目使用同名 LineageOS 分支。
- `hardware/qcom-caf/wlan` 使用 `lineage/lineage-20.0-caf` 作为基线。
- 不包含 `device/xiaomi`、`vendor/xiaomi`、`kernel/xiaomi`。这些是设备专用仓库，
  不是本次“相对 LineageOS 公共源码偏移”的范围。
- 不包含 `hardware/qcom-caf/msm8960/{audio,display,media}`。LineageOS 20.0 没有
  对应 msm8960 分支，无法进行同口径的上游差异比较。
- 当前共 25 个偏移项目、128 个基线之上的提交。

相机部分包含一组有顺序依赖的 Android 13 回退。单个提交的“作用”描述的是它在当前
提交序列中的直接效果，不表示该提交适合脱离整组单独保留或删除。

## 2. 基线快照

| 项目 | 基线 | 当前 HEAD | 提交数 |
|---|---|---|---:|
| `android` | `lineage-20.0@0f523488ee3f` | `3071fae4c55c` | 2 |
| `art` | `lineage-20.0@fab9816357b7` | `32284aa66dfa` | 1 |
| `bionic` | `lineage-20.0@e0aac7df6f58` | `92d73906409e` | 4 |
| `device/lineage/sepolicy` | `lineage-20.0@ca9c8a7317af` | `921e1a16bb8a` | 2 |
| `external/jemalloc_new` | `lineage-20.0@f12284f3a513` | `a4cd0baf24bf` | 3 |
| `external/perfetto` | `lineage-20.0@8e2bd3722b17` | `1b236f51ab46` | 1 |
| `frameworks/av` | `lineage-20.0@9309f12a7c62` | `5ae9cb1b7e1f` | 43 |
| `frameworks/base` | `lineage-20.0@45a6bfd66cd8` | `a70e95bcb1ee` | 16 |
| `frameworks/libs/net` | `lineage-20.0@2ed747831975` | `448920bbb577` | 1 |
| `frameworks/native` | `lineage-20.0@915ad642e331` | `9ac36150a1dd` | 7 |
| `frameworks/opt/telephony` | `lineage-20.0@cf575f8e3f5a` | `979c875bfea2` | 5 |
| `hardware/interfaces` | `lineage-20.0@2f83e1bda953` | `c500997363d4` | 3 |
| `hardware/lineage/interfaces` | `lineage-20.0@56bf43755bdc` | `4cfd67ba3d90` | 6 |
| `hardware/qcom-caf/wlan` | `lineage-20.0-caf@b93dc5e7fcfe` | `75415e598086` | 2 |
| `hardware/ril` | `lineage-20.0@ff9403ff624c` | `39e2ac4e48d8` | 6 |
| `packages/modules/adb` | `lineage-20.0@18b2072d15d5` | `ed951f12f3d4` | 1 |
| `packages/modules/Bluetooth` | `lineage-20.0@cc99f0fd214b` | `4b0f81313da4` | 2 |
| `packages/modules/Connectivity` | `lineage-20.0@205270f5728b` | `ac66c88abf2a` | 4 |
| `packages/modules/NetworkStack` | `lineage-20.0@bcb71d313294` | `533d05119718` | 2 |
| `packages/modules/Wifi` | `lineage-20.0@4b25fba79161` | `9e9c89bfc2f5` | 1 |
| `system/bpf` | `lineage-20.0@674313baa088` | `81aebe0c2136` | 2 |
| `system/core` | `lineage-20.0@c0500ffe2cc2` | `33f1b4f34ebf` | 3 |
| `system/netd` | `lineage-20.0@43d137e94717` | `73f9ba4cce33` | 2 |
| `system/sepolicy` | `lineage-20.0@60f5720f9392` | `0671204a9891` | 2 |
| `vendor/lineage` | `lineage-20.0@e855b4699862` | `9f93f4a8add2` | 7 |
| **合计** | | | **128** |

## 3. Manifest

### `android`（2）

| 提交 | 作用 |
|---|---|
| `c02014a` | 新增 `tiger-cave` remote 和 `snippets/tiger-cave.xml`，让 `repo sync` 使用 legacy compatibility forks，而不是依赖手工切换仓库。 |
| `3071fae` | 将 override 集合精简到实际保留的兼容仓库，移除通用 QCOM audio/display/media、LatinIME 和 power 等已证明与 aries 无关的 fork，同时保留 msm8960 CAF HAL 项目。 |

## 4. 运行库、内存分配与旧内核

### `art`（1）

| 提交 | 作用 |
|---|---|
| `32284aa66d` | 当设备声明已经 backport `memfd_create` 时，不再仅因内核版本低于 3.17 而拒绝 ART 使用 memfd。 |

### `bionic`（4）

| 提交 | 作用 |
|---|---|
| `6876f5a07` | 恢复 linker 的逐进程 target SDK override，使指定旧 blob 可以按较低 target SDK 获得兼容行为。 |
| `d0c9f1845` | 对 target SDK 低于 Android P 的进程恢复旧 pthread mutex 语义，避免旧 RIL/camera blob 因 destroyed-mutex 检查或 `EBUSY` 行为变化崩溃。 |
| `fb408bf0f` | 撤销 32 位 `libc` 的独立 scudo-free 变体，恢复单一 libc 构建路径，为全局切换 allocator 清理冲突配置。 |
| `92d739064` | 将 bionic 默认 allocator 从 Scudo 切换为 jemalloc，取向是降低旧 32 位低内存设备上的分配开销。 |

### `external/jemalloc_new`（3）

| 提交 | 作用 |
|---|---|
| `32edb932` | 固定按内存 overcommit 环境优化 jemalloc，删除 Android 上不需要的运行时判断。 |
| `caabd5cb` | 删除 Android 不使用的 jemalloc 配置字符串解析，减少初始化工作和 `libc.so` 体积。 |
| `a4cd0baf` | 移除 jemalloc 的 Transparent Huge Pages 支持，避免未验证的 THP 路径及旧 Qualcomm 内核上的兼容风险。 |

### `external/perfetto`（1）

| 提交 | 作用 |
|---|---|
| `1b236f51ab` | 与 ART 相同，在设备声明 memfd backport 后允许 Perfetto 在低版本内核使用 `memfd_create`。 |

## 5. SELinux 基础策略

### `device/lineage/sepolicy`（2）

| 提交 | 作用 |
|---|---|
| `28f5535` | 恢复 legacy camera HAL1 所需的 Lineage 设备策略和类型定义。 |
| `921e1a1` | 恢复 msm8960 等 ultra-legacy Qualcomm 平台的策略选择与兼容规则。 |

## 6. Camera、Media 与 Audio Framework

### `frameworks/av`（43）

前 22 个提交组成 Android 13 camera service 到 Android 12/HAL1 行为的有序回退链。

| 提交 | 作用 |
|---|---|
| `2ecd27cbb0` | 恢复 HEIC Blob header 的旧写入方式，使该路径与回退后的旧 camera buffer 代码保持一致。 |
| `51da2fded3` | 撤销 Android 13 的 physical camera availability callback 修复，恢复旧 CameraProviderManager 的枚举和回调模型。 |
| `4b0fd25995` | 恢复对 `HAL_PIXEL_FORMAT_BLOB` 使用旧的 nearest-dimension rounding 行为。 |
| `8e44ab8520` | 取消针对白名单应用跳过 stream size 检查的特殊路径，回到统一的旧尺寸校验逻辑。 |
| `05a17b1dd2` | 撤销 PreviewFrameSpacer 的新延时限制，恢复回退基线使用的预览帧调度。 |
| `36cf6727ca` | 撤销 Android 13 dejitter 低延迟调整，恢复旧预览去抖时序。 |
| `13fcb591a3` | 撤销新的 dequeue 数量限制，恢复旧 camera buffer queue 的取缓冲行为。 |
| `8f91f20169` | 恢复 `getDeviceVersion` 的旧参数布局，使其与后续回退的 provider/service 接口一致。 |
| `a960892685` | 移除针对特定 camera1 应用强制 `slowJpegMode` 的 Android 13 兼容处理。 |
| `6c2bb03f72` | 恢复 dumpsys camera 使用的旧 override-to-portrait 处理。 |
| `5da5b0298b` | 撤销按场景关闭 override-to-portrait 的新判断，恢复旧方向策略。 |
| `3ffdb1deb5` | 撤销对全部 inflight request 强制变换的处理，避免旧 HAL1 流被新 transform 逻辑改写。 |
| `93b75d49f3` | 移除 Rotate & Crop 作为 session parameter 的 Android 13 处理。 |
| `0738907bf2` | 移除折叠/展开时动态更新 Rotate & Crop 的新路径；aries 没有折叠屏。 |
| `2153e8e77f` | 恢复 NDK camera manager 的旧 override-to-portrait 决策。 |
| `88ad4f635e` | 移除 libcameraservice 新增的强制竖屏输出开关，恢复旧相机方向模型。 |
| `524639b2d7` | 恢复旧的 preview timestamp 与显示同步实现，保持与回退后 scheduler 一致。 |
| `c84503e812` | 移除通过 adb shell 强制 stream use case 的 Android 13 调试接口。 |
| `dd95c996c0` | 撤销新的 preview-vsync 延迟累积修正，恢复旧预览调度逻辑。 |
| `b723a41f03` | 移除 Android 13 camera service watchdog 启停功能，避免它与旧 service 状态机混用。 |
| `e558d0baaf` | 第一阶段将 libcameraservice 的公共结构、provider、output stream 和 session 工具回退到选定的早期 Android 13 基线。 |
| `03a9903743` | 第二阶段大范围恢复 Android 12 camera service/provider/device3 实现，为 HAL1 shim、旧 HIDL provider 和旧预览行为提供主体代码。 |
| `2a0b70ce11` | 恢复 `android.hardware.audio@2.0` 的 framework audio HAL 客户端支持。 |
| `38fc0f5cdc` | 增加设备自定义 CameraParameters 库接入点，让旧 Qualcomm HAL 的扩展参数类和符号进入 camera framework。 |
| `93f69459ef` | 恢复 camera1 的旧录像数据路径，支持依赖旧 metadata/recording frame 交互的 HAL。 |
| `b7e28b4aa3` | HAL1 恢复组 `[1/2]`：在 `frameworks/av` 恢复 CameraClient、旧 API 和构建依赖。 |
| `a65c6356a3` | 给 CameraClient 恢复 histogram、ZSL burst、longshot 和 metadata notification 等旧 Qualcomm 扩展命令。 |
| `e54f4a89fe` | NuPlayer 在 codec 创建失败时安全退出，避免播放旧媒体格式时继续使用无效 codec 崩溃。 |
| `fdbe4678be` | camera 参数为空时增加保护，避免旧 HAL 返回 `NULL` 参数导致 cameraserver 崩溃。 |
| `d955986c1c` | 为 Stagefright camera source 恢复 `YVU420SemiPlanar` 格式处理。 |
| `25ddb570b8` | legacy QCOM OMX 下不发送旧 codec 无法正确处理的 dataspace change。 |
| `5d8a87c561` | 允许 ACodec 正确处理空的 vendor parameter 集合，兼容旧 OMX 组件。 |
| `72c228e36c` | OMX observer 死亡时主动释放相关 buffer，避免旧 codec 服务退出后的泄漏和残留。 |
| `0808cba97f` | 调用 `native_window_set_usage` 时保留 64 位 usage bits，兼容 vendor gralloc/codec usage 标志。 |
| `e684549f43` | 不用仓库默认 CameraParameters header 覆盖设备指定 header，避免旧 HAL 扩展头不匹配。 |
| `fa5c044e80` | 释放录像帧前检查 metadata buffer 类型，支持不是 native-handle metadata 的旧 HAL 录像路径。 |
| `bfab83afeb` | 恢复 CameraSource 的高帧率录像参数和批处理兼容逻辑。 |
| `b45da01e37` | 支持通过文件描述符传递 preview frame，供旧 Qualcomm camera metadata 扩展使用。 |
| `457c37377f` | CameraSource 支持 `PIXEL_FORMAT_YUV420SP_NV21`，匹配旧 HAL 常见预览输出。 |
| `0f4e1cc682` | 修复 OMX 锁超时后 buffer 未释放造成的内存泄漏。 |
| `a8dd8ef921` | 修复 CAF 设备通话中蓝牙音频的路由/设备选择。 |
| `ebd8b43223` | 在三种 SCO 输出设备之间回退选择，避免旧 audio HAL 不支持首选 SCO 设备时通话无声。 |
| `5ae9cb1b7e` | 当 `TARGET_USES_QCOM_BSP_LEGACY=true` 时启用旧 Qualcomm adaptive playback 行为。 |

### `frameworks/base`（16）

| 提交 | 作用 |
|---|---|
| `0b1cba7b3fcce` | 恢复 CameraManager 读取 camera property 的旧参数顺序，与当前回退后的属性调用约定一致。 |
| `0617139faca66` | 在 Java camera2 层移除按应用强制 `slowJpegMode` 的 Android 13 处理。 |
| `011272baff0b2` | 移除 override-to-portrait 的 per-app compat treatment。 |
| `5f7eadb50e1f3` | 移除通过系统属性默认开启 override-to-portrait 的 Android 13 行为。 |
| `24c38291b0b08` | 移除 CameraManager 暴露的强制竖屏输出开关，配合 `frameworks/av` 的方向回退。 |
| `7001f3ff04d58` | 恢复 privileged app 也执行 HFR 检查的旧行为。 |
| `4102428cc1398` | 恢复白名单应用也执行 stream size 检查的旧行为。 |
| `8670c184b75e7` | 移除 Android 13 camera injection Java API 和 service 接口。 |
| `8d089070be31f` | HAL1 恢复组 `[2/2]`：恢复 camera2 legacy shim 和旧 camera1 设备适配类。 |
| `275b0136b6b9f` | 恢复旧 Qualcomm camera 参数、帧类型和扩展 command 的 framework 定义。 |
| `09f3339b0e18c` | 移除 Android 13 readout timestamp API，避免旧 HAL metadata 不支持该时间戳。 |
| `d33d63f719433` | 将 HWUI 回退到 `android-13.0.0_r13`，规避 legacy Adreno 3xx 上后续 HWUI 变更触发的 GPU page fault。 |
| `752fd60ddd957` | 撤销 CachedAppOptimizer 使用新 cgroup API 查 freezer 路径的改动。 |
| `5ae3fabfcb1e5` | 恢复 system_server 内的 native freezer 启用代码。 |
| `ccf3006f09724` | 恢复 legacy freezer 路径处理，不依赖仅适用于新 cgroup 配置的发现方式。 |
| `a70e95bcb1ee4` | 将 CachedAppOptimizer freezer 完整切回 cgroup v1，匹配 3.4 内核。 |

### `hardware/interfaces`（3）

| 提交 | 作用 |
|---|---|
| `d6254eab96` | 恢复 Audio HAL 2.0 接口、实现和 service 构建，供 msm8960 旧 audio HAL 使用。 |
| `195022a33a` | 撤销 Audio HAL service 改用 binder threadpool 的变更，恢复旧 2.0 service 的 RPC threadpool 模型。 |
| `c500997363` | 撤销默认加载 Bluetooth AIDL HAL，继续使用旧 Bluetooth Audio HIDL 路径。 |

## 7. 网络、BPF 与 cgroup v1

### `frameworks/libs/net`（1）

| 提交 | 作用 |
|---|---|
| `448920bb` | BPF map 无法打开时返回无效状态而不是 assert/终止进程，防止无 BPF 的 3.4 内核拖死 `system_server`。 |

### `packages/modules/Connectivity`（4）

| 提交 | 作用 |
|---|---|
| `9e3d06ff5` | 允许 BPF 程序加载失败，使没有 `/sys/fs/bpf` 的设备仍可启动网络栈。 |
| `f2e46aad2` | 对 BpfMap 使用可返回失败的 `isOk()`，避免把仅适用于较新内核的检查作为 fatal assert。 |
| `de0a66a27` | 无 BPF map 时跳过 UID map 删除，避免执行不存在的 BPF 操作。 |
| `ac66c88ab` | 为无 BPF 设备恢复基于旧统计接口的流量指示数据。 |

### `packages/modules/NetworkStack`（2）

| 提交 | 作用 |
|---|---|
| `9948e37f9` | 撤销 Android T 默认解析新式 kernel netlink event，避免旧内核发送的结构被按新格式解释。 |
| `533d05119` | 旧内核上允许 TcpSocketTracker 不解析不兼容的 TCP info，避免网络监测异常。 |

### `system/bpf`（2）

| 提交 | 作用 |
|---|---|
| `f780424` | 增加 no-BPF 构建和启动路径，使系统不要求内核具备 Android 13 BPF 能力。 |
| `81aebe0` | 撤销对 BPF array 非零索引写入能力的强制探测，避免无 BPF/旧 BPF 内核启动失败。 |

### `system/core`（3）

| 提交 | 作用 |
|---|---|
| `b602dd0f5` | 设备没有 cgroup v2 时不把缺失的新控制器当作致命错误。 |
| `3fecac4b2` | 恢复 HAL1 camera frame type、fd/data buffer 等 system/core 公共扩展定义。 |
| `33f1b4f34` | 将 `libprocessgroup` freezer 从 cgroup v2 切回 cgroup v1。 |

### `system/netd`（2）

| 提交 | 作用 |
|---|---|
| `4e63db08` | 增加 netd 的 no-BPF 路径，允许传统 iptables/内核网络能力继续工作。 |
| `73f9ba4c` | cgroup/BPF 初始化失败时不 abort netd，保证旧内核仍能提供基础网络。 |

## 8. SurfaceFlinger 与旧图形栈

### `frameworks/native`（7）

| 提交 | 作用 |
|---|---|
| `74beb91883` | 增加 `TARGET_DISABLE_POSTRENDER_CLEANUP` 构建开关，允许旧设备禁止清理上一帧资源以减少卡顿。 |
| `5345c4ea75` | 将禁止 post-render cleanup 的开关应用到实体 display 合成路径。 |
| `0499dfbdcf` | 将同一开关应用到 virtual display 合成路径。 |
| `c6c67b5355` | 恢复 `debug.sf.disable_backpressure=1`，允许旧 Qualcomm 设备关闭 backpressure propagation。 |
| `a591c64400` | 视频流动态改变 colorspace 时更新 native display buffer 属性，修复播放闪烁。 |
| `de094e4366` | 对旧 32 位 gralloc usage 做无符号扩展，避免 bit 31 被符号扩展成非法 64 位 usage。 |
| `9ac36150a1` | 恢复 threaded RenderEngine 的 texture 生成/删除操作，修复部分旧 GPU 上开机动画卡顿。 |

## 9. Telephony 与 RIL

### `frameworks/opt/telephony`（5）

| 提交 | 作用 |
|---|---|
| `b72942d42e` | 避免用无效 subId 构造 subscription URI，防止旧 modem 初始化阶段异常。 |
| `23f2a4e77f` | 为 2G 注册恢复合适的 signal strength 处理。 |
| `9286644b65` | 修复旧 modem 的 data detach 状态没有通知 framework。 |
| `179c48dbae` | SPN 必须显示时忽略 PLMN bit，修复旧 SIM/operator 名称显示。 |
| `979c875bfe` | 恢复 Telephony 的 `IOem`/OEM hook 接口，供旧 Qualcomm RIL 私有请求使用。 |

### `hardware/ril`（6）

| 提交 | 作用 |
|---|---|
| `1c2d864` | 校验 RIL command id 的数组边界，避免旧 modem 返回异常 id 时越界。 |
| `59a8e14` | 修复旧 modem 的手动运营商选择流程。 |
| `1948129` | 恢复 RIL v6、v8 和 v9 command/response 兼容层。 |
| `4ca91f2` | 将 rild binder mmap 调整为 500 KiB，满足旧 32 位 RIL 的通信同时减少常驻内存。 |
| `393bd06` | 修正 `libril/Android.mk` 源文件列表末尾多余续行符，保证恢复 IOem 后的 Make 解析正确。 |
| `39e2ac4` | 恢复 libril/rild 侧 `IOem` 服务和 OEM hook command 表，与 Telephony 提交配套。 |

## 10. Wi-Fi、Bluetooth、USB 与 adb

### `hardware/lineage/interfaces`（6）

| 提交 | 作用 |
|---|---|
| `3685151` | legacy Wi-Fi HAL 1.0 支持运行时创建/删除 STA、SAP 并发接口，并在 stop 时清理动态接口。 |
| `02277d0` | 修复 legacy Wi-Fi HIDL 在 Android T 头文件/API 下的编译。 |
| `9c105cd` | 统一 legacy channel width 到 HIDL 的转换返回类型，解决旧 HAL 类型不匹配。 |
| `1317491` | 在包含旧 `wifi.h` 时处理 `NAN` 宏冲突，修复 Android 13 编译。 |
| `2727e04` | 修复 legacy camera device 1.0 interface 在 Android 12+ 头文件下的编译。 |
| `4cfd67b` | 设备选择 basic USB HAL 时让它 override AOSP/QTI 同名实现，防止重复 service。 |

### `hardware/qcom-caf/wlan`（2）

| 提交 | 作用 |
|---|---|
| `c41d4d6` | 用与 `u64` 匹配的 `%llx` 格式输出 TSF，修复 32 位编译格式检查。 |
| `75415e5` | 撤销不适合旧 qcwcn/wpa_supplicant 接口的 TSF command/attribute fixup，恢复兼容实现。 |

### `packages/modules/adb`（1）

| 提交 | 作用 |
|---|---|
| `ed951f12` | 恢复 legacy FunctionFS gadget 支持，使 3.4 内核 USB gadget 能启动 adb。 |

### `packages/modules/Bluetooth`（2）

| 提交 | 作用 |
|---|---|
| `4a8e368e10` | 旧控制器对包含 LE Audio 新事件的 `LE Set Event Mask` 返回 unsupported 时继续初始化，而不是关闭 Bluetooth。 |
| `4b0f81313d` | 容忍旧控制器对 LE vendor capability command 返回 opcode `0xffff`，并延长初始化等待时间，避免蓝牙启动中止。 |

### `packages/modules/Wifi`（1）

| 提交 | 作用 |
|---|---|
| `9e9c89bfc2` | 恢复 `mWifiLinkLayerStatsSupported` 能力计数，让旧 Wi-Fi HAL 可以正确声明不支持 link-layer stats。 |

## 11. 设备运行策略与构建开关

### `system/sepolicy`（2）

| 提交 | 作用 |
|---|---|
| `9f4718830` | 允许 storaged 读取 `/sys/block/mmcblk0/stat`，适配使用 eMMC 主块设备的旧设备。 |
| `0671204a9` | 为 `bluetooth.core.le.vendor_capabilities.enabled` 增加 property context 和读取策略。 |

### `vendor/lineage`（7）

| 提交 | 作用 |
|---|---|
| `4f2ecc3b` | 恢复 pre-UM Qualcomm 平台列表及 BoardConfig 选择，重新识别 msm8960 等旧 SoC。 |
| `4bac8957` | 恢复 `TARGET_PROCESS_SDK_VERSION_OVERRIDE` 到 Soong，将逐进程 target SDK 配置传给 bionic linker。 |
| `563906fc` | 恢复 `TARGET_DISABLE_POSTRENDER_CLEANUP` 到 Soong，控制 SurfaceFlinger 旧帧资源清理。 |
| `88867a9b` | 恢复 `TARGET_HAS_MEMFD_BACKPORT` 到 Soong，供 ART/Perfetto 区分“低版本但已有 memfd”的内核。 |
| `b3eb373a` | 恢复 `TARGET_SPECIFIC_CAMERA_PARAMETER_LIBRARY` 到 Soong，允许 framework 链接设备专用 CameraParameters 库。 |
| `a891718f` | 恢复 `TARGET_USES_QCOM_BSP_LEGACY`，并为 pre-UM 平台选择旧 Qualcomm media 分支。 |
| `9f93f4a8` | 将 `TARGET_KERNEL_ADDITIONAL_FLAGS` 传入 Clang kernel make，允许 3.4 内核指定兼容的 host compiler/linker 参数。 |

## 12. 依赖关系摘要

以下改动必须按组理解：

- memfd：`vendor/lineage` + `art` + `external/perfetto`。
- allocator：`bionic` + `external/jemalloc_new`。
- HAL1 camera：`frameworks/av` + `frameworks/base` + `system/core` +
  `device/lineage/sepolicy` + `hardware/lineage/interfaces` + `vendor/lineage`。
- Audio HAL 2.0：`hardware/interfaces` + `frameworks/av`。
- no-BPF/cgroup v1：`frameworks/libs/net` + `packages/modules/Connectivity` +
  `packages/modules/NetworkStack` + `system/bpf` + `system/core` + `system/netd`。
- legacy RIL/IOem：`frameworks/opt/telephony` + `hardware/ril` + `bionic` 的旧
  target SDK/mutex 行为。
- legacy Bluetooth：`packages/modules/Bluetooth` + `system/sepolicy`；旧 Bluetooth
  audio 还依赖 `hardware/interfaces` 和 `frameworks/av`。
- legacy graphics：`frameworks/native` + `frameworks/base` 的 HWUI 回退 +
  `vendor/lineage` 的对应 Soong 开关。

本文是当前代码快照清单；旧的 `aries_lineage20_delta_review.md` 保留为精简过程和取舍
依据，不再作为当前提交哈希与数量的权威来源。
