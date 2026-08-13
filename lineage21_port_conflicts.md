# LineageOS 21 msm8960 补丁移植冲突记录

日期：2026-08-10

来源：`/home/guaiyihu/Android/lineage-20.0` 的 `lineage-20.0` / `lineage-20.0-caf`
分支，目标为当前 LineageOS 21.0 manifest 选定的 Android 14 基线。

本文只记录产生冲突、变为空提交、因上游已包含而跳过，或因 Android 14 重构而改落到
其他仓库/文件的提交。无冲突直接摘取的提交不在此重复列出。提交号中的“目标”在移植
过程中持续更新。

## android manifest

- 来源 `c02014a`、`3071fae`（tiger-cave remote 与最小兼容仓库集合）
  - 结构冲突：Android 14 已删除 `frameworks/libs/net`，其补丁已改落
    `packages/modules/Connectivity`；QCOM 公共构建规则又从 `vendor/lineage` 搬到新增的
    `hardware/qcom-caf/common`，后者在 tiger-cave 当前没有对应 GitHub 仓库。
  - 远端状态：2026-08-10 检查 `tiger-cave` 后，只有 sepolicy、hardware/interfaces、
    qcom wlan、Bluetooth、Connectivity、Wifi 等少数仓库存在 `lineage-21.0` 分支；art、
    bionic、frameworks/base、frameworks/av、frameworks/native、system/core、vendor/lineage
    等本次本地目标分支尚未发布。
  - 处理：暂不让 `default.xml` include 一个会在 `repo sync` 时因缺失分支/仓库而失败的
    override snippet；保留用户现有 BFSU mirror 修改。等目标分支发布并补建
    `android_hardware_qcom-caf_common` 后，再激活 Android 21 manifest override。

## bionic

- 来源 `6876f5a07`（逐进程 target SDK override）
  - 冲突：`libc/arch-x86_64/string/avx2-wmemset-kbl.S` 在 Android 14 已删除，来源提交只
    改过该文件的 executable bit。
  - 处理：保留 Android 14 的删除结果，仅移植 linker 的 override 逻辑。
  - 目标：`4d0710023`。

## packages/modules/Wifi

- 来源 `9e9c89bfc2`（恢复 link-layer stats 失败计数）
  - 冲突：`ClientModeImpl.getWifiLinkLayerStats()` 在 Android 14 增加了 feature 与 primary
    interface 判断。
  - 处理：保留新判断；只在 primary interface 实际调用 HAL 且失败时递减计数，计数耗尽
    后使用接口包计数回退。
  - 目标：`da69b36694`。

## packages/modules/adb

- 来源 `ed951f12`（legacy FunctionFS）
  - 冲突：`transport.cpp` 的 host 条件块位置变化。
  - 处理：使用 Android 14 结构，将 USB transport 条件扩展为
    `ADB_HOST || LEGACY_FFS`。
  - 目标：`f1cc932a`。

## packages/modules/Bluetooth

- 来源 `4a8e368e10`（vendor capability 开关）
  - 冲突：Android 14 已有同名 property、默认值和异步等待实现。
  - 处理：跳过；功能已被上游包含，避免重复定义 property 常量。
- 来源 `4b0f81313d`（容忍 vendor capability opcode `0xffff`）
  - 冲突：`hci_layer.cc` 日志/断言格式变化；`stack_manager.cc` 改为 property 控制的毫秒
    超时。
  - 处理：在新命令响应路径重映射 `0xffff`；保留 Android 14 超时 property 和硬件倍数，
    将启动默认值从 3000 ms 调整为 20000 ms。
  - 目标：`166f93c19b`。

## system/sepolicy

- 来源 `9f4718830`（`sysfs_disk_stat` / storaged）
  - 冲突：Android 14 删除了 API 28 compat 文件，并新增 API 34 和 `202404` 冻结快照。
  - 处理：保留 API 28 文件删除；补齐当前策略、29–34/202404 快照、storaged 规则和各级
    ignore 映射。
  - 目标：`194d8ea94`。
- 来源 `0671204a9`（Bluetooth vendor capabilities property context）
  - 冲突：当前策略与 API 34/202404 已有该 property，API 33 快照没有。
  - 处理：只更新 API 33 快照；当前策略保持上游版本。
  - 目标：`3b90e4dbd`。

## hardware/lineage/interfaces

- Android 14 上游 `4c474a5` 删除了完整的 `wifi/1.0-legacy`。
  - 处理：新增反向提交恢复 63 个 legacy HIDL HAL 文件。
  - 目标：`ffe40ee`。
- 来源 `3685151`（动态 STA/AP interface）
  - 冲突：恢复出的 Android 14 HAL 已包含更新后的同等实现（含 HIDL 1.6/bridged AP）。
  - 处理：跳过，避免重复成员和重复创建/删除逻辑。
- 来源 `02277d0`（Android T 编译修复）
  - 冲突：`service.cpp` 已升级到 HIDL 1.6、factory 和 lazy registrar。
  - 处理：保留 Android 14 service；移植 switch 诊断与缺失 return 修复。
  - 目标：`8d39beb`。
- 来源 `9c105cd`（channel width return type）
  - 冲突：Android 14 已用 `default` 返回 invalid，并支持 320 MHz。
  - 处理：跳过，功能已被上游包含。
- 来源 `1317491`（`NAN` 宏冲突）
  - 冲突：恢复出的 Android 14 文件已经含相同 `#undef NAN`。
  - 处理：跳过，功能已被上游包含。
- 来源 `4cfd67b`（basic USB HAL override）
  - 冲突：路径/模块从 USB 1.0/1.2 升为 1.3。
  - 处理：在 `usb/1.3-basic` 保留 1.3 rc/XML，override AOSP 1.0 service 和当前 QTI
    `android.hardware.usb@1.3-service-qti`。
  - 目标：`90d112d`。

## frameworks/native

- 来源 `74beb91883`、`5345c4ea75`（禁用 post-render cleanup）
  - 冲突：`postComposition` 已重构为 `onCompositionPresented`，display 判断改为
    pacesetter display。
  - 处理：在 Android 14 的普通 cleanup 与 powered-off pacesetter cleanup 两处应用
    `DISABLE_POSTRENDER_CLEANUP`。
  - 目标：`38c30c03ab`、`b5febbe5ef`。
- 来源 `0499dfbdcf`（virtual display framebuffer cleanup）
  - 冲突：Android 14 已删除 `cleanFramebufferCache()` 调用。
  - 处理：跳过，目标行为已由上游实现。
- 来源 `c6c67b5355`（`debug.sf.disable_backpressure`）
  - 冲突：Android 14 将 backpressure 判断重构进 `FrameTargeter`。
  - 处理：恢复 property，并在新的 pending-frame 提交抑制点检查
    `mPropagateBackpressure`。
  - 目标：`e296ee4c7a`。
- 来源 `de094e4366`（32 位 gralloc usage 无符号扩展）
  - 处理：摘取结果为空，Android 14 已包含等价实现，跳过。
- 来源 `9ac36150a1`（threaded RenderEngine texture 操作）
  - 冲突：Android 14 已删除 RenderEngine 的 `genTextures/deleteTextures` API 和旧 texture
    pool 调用。
  - 处理：跳过；旧实现无法接入当前接口，也已经没有调用点。

## hardware/interfaces

- 来源 `c500997363`（不默认加载 Bluetooth AIDL HAL）
  - 冲突：Android 14 在相同的动态加载列表中新增了 SoundDose vendor factory；直接套用
    Android 13 回退会连动态加载 helper 和 SoundDose 一起删除。
  - 处理：仅移除 `android.hardware.bluetooth.audio-impl`，保留动态加载 helper、循环和
    `android.hardware.audio.sounddose-vendor-impl`。
  - 目标：`421169e3fa`。

## frameworks/av

- 来源 `51da2fded3`（physical camera availability callback 回退）
  - 冲突：Android 14 已把 provider/device 状态处理拆分并扩展，旧提交不能按 Android 13
    的枚举结构直接回退。
  - 处理：在当前 `CameraProviderManager` 结构中恢复旧 physical availability 行为，同时
    保留 Android 14 的 provider transport 与 AIDL/HIDL 分层。
  - 目标：`2c65cedc70`。
- 来源 `88ad4f635e`（移除 override-to-portrait）
  - 冲突：Android 14 又增加了 zoom override、autoframing、JpegR、AIDL provider 等相机
    接口和调用链；直接使用 Android 13 删除版本会一并破坏这些新接口。
  - 处理：沿当前接口逐点移除 override-to-portrait，保留 Android 14 的 zoom override、
    autoframing、JpegR 及 AIDL/HIDL provider 支持。
  - 目标：`aa42a64a13`。
- 来源 `c84503e812`（移除 adb stream-use-case override）
  - 冲突：Android 14 在同一 shell command 路径新增 zoom override。
  - 处理：只移除 stream-use-case 命令及状态，保留 zoom override 命令。
  - 目标：`4a0323bc65`。
- 来源 `dd95c996c0`（撤销 preview-vsync latency accumulation）
  - 冲突：Android 14 同一 request/result 路径新增 release-fence adjustment、dynamic
    timeline 和 autoframing 处理。
  - 处理：只回退 latency accumulation，保留上述 Android 14 逻辑。
  - 目标：`d2e56bfbe6`。
- 来源 `b723a41f03`（移除 watchdog 启停功能）
  - 冲突：Android 14 仍使用已重构的 watchdog 本体；旧回退会删除当前需要的实现。
  - 处理：移除 enable/disable 状态与入口，但保留当前 watchdog，并保持始终启用。
  - 目标：`dbbfbc285d`。
- 来源 `e558d0baaf`（第一阶段 libcameraservice reset）
  - 冲突：Camera service/provider/device3/session 工具在 Android 14 已继续演进，旧文件级
    reset 会覆盖 AIDL provider、JpegR、autoframing 等新代码。
  - 处理：按功能回退 Camera 预览和旧 service 行为，不用来源树整文件覆盖当前实现。
  - 目标：`81569586ba`。
- 来源 `03a9903743`（第二阶段 Android 12 camera service 大回退）
  - 冲突：原提交会删除 116 个文件、约 13992 行，包括 Android 14 必需的 AIDL/HIDL
    provider 拆分和 device3 新实现，无法在 Android 14 原样使用。
  - 处理：明确跳过该原始提交；保留 Android 14 provider 架构，并在后续 HAL1 主补丁中
    将旧设备支持重建到 `HidlProviderInfo`。
- 来源 `2a0b70ce11`（恢复 Audio HAL 2.0 framework 客户端）
  - 冲突：`FactoryHal` 和动态 HAL 加载在 Android 14 已重构。
  - 处理：按当前 factory 接口恢复 2.0 选择路径，不覆盖现有新版本及 SoundDose 支持。
  - 目标：`4282498c1c`。
- 来源 `b7e28b4aa3`（HAL1 恢复 `[1/2]`）
  - Git 报告冲突：`Android.bp`、`CameraService.cpp`、`CameraService.h`、
    `CameraProviderManager.cpp`。
  - 结构冲突：来源把 HAL1 设备放在旧的单体 `ProviderInfo::DeviceInfo1`；Android 14 已拆成
    `AidlProviderInfo` 与 `HidlProviderInfo`，且只接受新版 device/provider 接口。
  - 接口冲突：字符串从 `String8/String16` 迁移为 `std::string`，Client 构造器增加
    `systemNativeClient` 等参数，proxy close logging 增加 `deviceError`，CameraClient 还需
    实现 autoframing、zoom override、injection、session parameters 和新版 rotate API。
  - 编译冲突：Android 14 的 `String8::string()` 已私有；旧三参数
    `findDeviceInfoLocked()` 已删除；`hidl_version` 字段已私有；HAL 状态转换函数从
    `CameraProviderManager` 搬到 `HidlProviderInfo`。
  - 处理：保留 AIDL/device3/JpegR/SoundDose 等 Android 14 代码；新增并适配
    `CameraClient`、`CameraHardwareInterface` 和 legacy flashlight；在
    `HidlProviderInfo::HidlDeviceInfo1` 中实现 HAL1 枚举、打开、torch、资源与 dump；按
    当前接口补齐 HAL1 stub，并把状态转换改用 `HidlProviderInfo::mapToStatusT()`。
  - 额外修正：`Camera.cpp` 使用 `c_str()`，并修正 service-null 错误信息三目条件；HAL1
    打开路径显式扫描 HIDL major 1 provider，避免误转 AIDL provider。
  - 验证：`lineage_gsi_arm-ap2a-userdebug` 下 `m libcameraservice -j8` 编译和链接成功。
    `lineage_aries` 无法验证，因为当前 21.0 tree 缺少 `device/xiaomi/aries`，且 Android 14
    lunch 需要 release 组合。
  - 目标：`007c6ea23c`。

## frameworks/base

- 来源 `0b1cba7b3fcce`（恢复 CameraManager property 参数顺序）
  - 冲突：Android 14 的 `CameraManager` 已重构竖屏兼容判断，来源结果会引用当前作用域中
    不存在的 `context`，而后续来源提交又会完整删除这条 override-to-portrait 路径。
  - 处理：明确跳过，避免制造一个随即被删除且当前无法编译的中间实现。
- 来源 `0617139faca66`（移除强制 slow JPEG）
  - 冲突：`config.xml`、`symbols.xml` 相邻位置已有 Android 14 的 small-area detection 与
    wallpaper 配置。
  - 处理：只删除 `config_forceSlowJpegModeList`，保留 Android 14 新资源。
  - 目标：`99dcf32d085c`。
- 来源 `011272baff0b2` 与 `24c38291b0b08`（移除 override-to-portrait）
  - 冲突：`CameraManager` 和 `core/api/test-current.txt` 已增加 physical camera callback、
    camera-device-setup 以及带 boolean 参数的 Android 14 TestApi overload。
  - 处理：第一阶段按当前 compat change 名称移除 per-app property treatment；最终阶段沿
    Android 14 调用链删除 boolean characteristics/openCamera overload 和竖屏参数，同时保留
    camera-device-setup 与 physical callback。
  - 目标：`c2a98f83bfbc`、`6147b5e86dec`。
- 来源 `8670c184b75e7`（移除 Camera Injection）
  - 冲突：`CameraManager` 同一区域已有 torch strength、camera ID remapping、session params、
    extension stats 和 `CameraDeviceSetupImpl`；Android 14 仍把 injection permission 用于后两种
    新 injection/remapping 能力。
  - 处理：只删除旧 `injectCamera` API/实现及对应旧测试，保留 permission 和上述 Android 14
    能力；编译时发现来源补丁还误删了相邻 torch-strength 调用与 listener 回调，已完整恢复
    public API、callback dispatch、临时 listener 和 binder listener override。
  - 目标：`03caa1c5cf38`；torch 修复随 HAL1 目标提交 `6acfd2519fc1` 落地。
- 来源 `8d089070be31f`（HAL1 恢复 `[2/2]`）
  - Git 报告冲突：`CameraManager.java`、`SurfaceUtils.java`。
  - 接口冲突：Android 14 保留 `CameraDeviceSetupImpl`、camera ID remapping、extension stats 和
    torch strength；`ICameraDeviceUser`、`CaptureResultExtras` 与 surface JNI 接口也已扩展。
  - 处理：把 legacy shim 接入当前 `CameraManager`，保留 Android 14 setup/remapping/extension
    路径；`SurfaceUtils` 改走恢复后的 `LegacyCameraDevice` JNI；按当前 binder 方法补齐
    `CameraDeviceUserShim`，并为当时仍存在的 readout 字段补默认值。
  - 编译暴露的隐性冲突：竖屏回退遗漏了 `CompatChanges`/`DeadObjectException` import；新文件
    `CameraDeviceSetupImpl` 仍传已删除的竖屏 boolean；上一提交误删 torch callbacks；均已按
    Android 14 接口修复。`framework-minus-apex` 的 54 个 javac shard 全部成功。
  - C++ 定点编译又暴露：Android 14 的 `CameraUtils::getRotationTransform()` 新增
    `mirrorMode` 参数，而恢复的 HAL1 JNI 仍使用 Android 13 两参数接口。处理为显式传入
    `OutputConfiguration::MIRROR_MODE_AUTO`，保持原先依据 lens facing 自动镜像的语义。
  - 目标：`6acfd2519fc1`。
- 来源 `09f3339b0e18c`（移除 readout timestamp）
  - Git 报告冲突：`CameraCaptureSession`、`CameraCharacteristics`、`CameraMetadata`、
    `OutputConfiguration`；Android 14 又扩展了 readout public API、parcel 字段和 camera
    extension 调用。
  - 处理：删除 callback、characteristic、枚举、timestamp base 兼容入口和 public API text；
    删除 Android 14 extension 中仅用于显式设 false 的调用，并同步 HAL1 legacy 构造参数。
    为保持 Android 14 Java/native `OutputConfiguration` parcel 布局兼容，私有 boolean 仍保留
    且没有公开入口，因此始终为 false。
  - 目标：`1d433cf5345f`。
- 来源 `d33d63f719433`（HWUI 回退到 Android 13 r13）
  - Git 报告冲突：OpenGL pipeline、Vulkan pipeline、`CanvasContext`。
  - 处理：禁用普通 surface 丢失后的自动重建并恢复旧 preserve-buffer/Jank/Readback 行为；
    保留 Android 14 hardware-buffer context 建立、Vulkan release fence、扩展后的 draw 参数、
    `mFrameInfoMutex` 与 profiler lock，避免整文件回退覆盖当前接口。
  - C++ 定点编译暴露的隐性冲突：回退结果把 `DrawResult` 变成 `const`，但 Android 14 的
    `swapBuffers()` 要求非常量引用；回调中还遗留已从 header 删除的
    `mFrameMetricsReporterMutex`，并与现有局部锁变量重名。处理为恢复 Android 14 的可变
    `DrawResult` 获取结构，并让 frame metrics 继续受现有 `mFrameInfoMutex` 保护。
  - 目标：`656503d47445`。
  - HAL1/HWUI 两项追加编译修复目标：`8cd6a88577ea`。
- 来源 `5ae3fabfcb1e5`、`ccf3006f09724`、`a70e95bcb1ee4`（freezer/cgroup v1）
  - 冲突：Android 14 的 binder freeze 增加 timeout 参数，并增加 freezer task-profile 校验与
    动态路径 JNI；三个来源提交连续修改同一探测和 native registration 区域。
  - 处理：恢复 `enableFreezerInternal` 时保留三参数 binder API；随后仅移除动态 path JNI，
    保留 profile 校验；最终探测 `/dev/freezer/frozen/freezer.killable`，保留 binder ioctl 与
    Android 14 `Frozen`/`Unfrozen` profile 有效性检查，不再调用 cgroup v2 enable 动作。
  - 目标：`a6709f96a0d6`、`d5889fa4d323`、`430fa138edce`。

- 最终定点验证（`lineage_gsi_arm-ap2a-userdebug`）
  - `framework-minus-apex` 54 个 javac shard 及合并 jar 成功。
  - `services.core.unboosted` 38 个 javac shard 及合并 jar 成功。
  - 本节改动涉及的 12 个 ARM C++ 生产对象全部成功：HAL1 camera JNI、HWUI、
    `AndroidRuntime` 与 CachedAppOptimizer/freezer JNI。

## frameworks/opt/telephony

- 来源 `b72942d42e`（无效 subId 保护）
  - 冲突：Android 14 已用 `SubscriptionManagerService` 代替旧
    `SubscriptionController`，且 setter 参数顺序改变。
  - 处理：在一次 subId 有效性判断内调用当前的 `setMccMnc(subId, operatorNumeric)` 与
    `setCountryIso(subId, iso)`。
  - 目标：`ac93039f46`。
- 来源 `23f2a4e77f`（2G signal strength fixup）
  - 冲突：Android 14 已删除 IRadio 1.0 的 `fixupSignalStrength10()` 及其调用点，1.0/1.2
    signal strength 回调目前明确返回 unsupported。
  - 处理：跳过；仅恢复该方法会成为无调用者的死代码，不能改变当前信号上报路径。
- 来源 `979c875bfe`（恢复 Telephony IOem）
  - 冲突：Radio service 常量、proxy getter、初始化循环与 data-call API 均已重构；旧提交
    还缺少 Android 14 已移除的 deprecated HIDL Java 依赖。
  - 处理：按 `HAL_SERVICE_RADIO` 和当前无参数 proxy API 接入；保留新 service 支持检查
    与 data-call 实现；补回 `android.hardware.radio.deprecated-V1.0-java-shallow` 依赖。
  - 目标：`c34845a663`。
  - 编译暴露的隐性冲突：Android 14 同时删除了 `CommandsInterface`、`BaseCommands`、
    `Phone`、IMS 空实现和模拟测试中的 OEM Hook 命令/registrant 接口，导致 RIL 的两个
    方法不再能 `@Override`，unsolicited callback 也找不到 registrant。
  - 追加处理：恢复完整的 deprecated OEM Hook Java 调用链及测试实现，而不是只删
    `@Override` 规避错误；这样旧 RIL 的 raw/string request 与 unsolicited raw indication
    都仍有可用上层入口。
  - 追加目标：`1d60731efe`。

## packages/modules/Connectivity（含原 frameworks/libs/net）

- 来源 `9e3d06ff58`（允许无 BPF）
  - 冲突：Android 14 `initPrograms()` 增加 cgroup2、kernel version、pinned program 检查。
  - 处理：保留新检查，但 `BpfHandler::init()` 对 program/map 初始化失败只记录错误并继续，
    防止 `libnetd_updatable_init()` abort。
  - 目标：`115ae130cb`。
- 来源 `448920bbb577`（原 `frameworks/libs/net` 的非 fatal BpfMap）和 `f2e46aad29`
  - 冲突：Android 14 已删除 `frameworks/libs/net`，BpfMap 搬到 Connectivity；类拆成
    `BpfMapRO/BpfMap`，构造器仍会 abort。
  - 处理：改落 `staticlibs/native/bpf_headers`；构造路径不因 map 缺失 abort，新增读写
    `isOk()` 校验，并在新 singleton map 调用点返回 `-ENODEV`。
  - 目标：`5de63765b2`。
- 来源 `ac66c88abf`（qtaguid 流量统计回退）
  - 冲突：JNI 从按类型返回 `jlong` 改为返回 `NetworkStats.Entry`，统计结构从 `Stats`
    改为 `StatsValue`。
  - 处理：重写 legacy `/proc/net/xt_qtaguid` parser 以填充 `StatsValue`，在 total/interface/
    UID 三个新 JNI 接口中回退并构造 Entry。
  - 目标：`e9ebf010d1`。

## packages/modules/NetworkStack

- 来源 `9948e37f9`（默认关闭新 netlink event parsing）
  - 冲突：Android 14 改成 force-disable chicken flag，并删除旧 helper。
  - 处理：在当前构造路径直接将 parsing 默认设为 false，保留旧内核 observer 路径。
  - 目标：`3f7b40572`。
- 来源 `533d05119`（旧内核禁用 TCP info parsing）
  - 冲突：`TcpSocketTracker` 已重写并删除旧 `RoutingAttribute` 与 Dependencies capability
    方法。
  - 处理：保留 kernel 版本解析，在当前 `pollSocketsInfo()` 入口对 `< 4.4` 直接返回。
  - 目标：`ef3e5578c`。

## system/bpf

- 来源 `81aebe0`（不强制探测 array 非零索引）
  - 处理：摘取为空，Android 14 已包含等价变化，跳过。

## system/core

- 来源 `b602dd0f5`（无 cgroup v2 时不致命）
  - 冲突：Android 14 已以 `CgroupsAvailable()` 包住整个 process group 创建和 memcg 配置。
  - 处理：跳过，功能已被上游包含。

## vendor/lineage 与 hardware/qcom-caf/common

- 来源 `4f2ecc3b`（恢复 pre-UM families）
  - 冲突：Android 14 提交 `4fb9a76f` 已将 `qcom_boards.mk` 和 `BoardConfigQcom.mk` 从
    `vendor/lineage` 移到 `hardware/qcom-caf/common`。
  - 处理：`vendor/lineage` 的旧路径提交跳过；平台列表、pre-UM family、legacy audio、
    gralloc bit 10 和硬件 variant 规则改落新仓库。
  - 目标：`hardware/qcom-caf/common` 的 `8fbd8b9`。
- 来源 `4bac8957`（恢复 target process SDK override）
  - 冲突：Android 14 在同一 Soong 配置位置新增 UBWCP gralloc 和 power/powershare 变量。
  - 处理：保留两侧模块与变量，在现有 `lineageGlobalVars` 中追加 SDK override。
  - 目标：`vendor/lineage` 的 `96eed936`。
- 来源 `88867a9b`（恢复 memfd backport 开关）
  - 冲突：`BoardConfigSoong.mk` 的插入点与 UBWCP gralloc 配置重叠。
  - 处理：同时保留 `gralloc_handle_has_ubwcp_format` 和 `has_memfd_backport`。
  - 目标：`vendor/lineage` 的 `4507d115`。
- 来源 `a891718f`（恢复 `TARGET_USES_QCOM_BSP_LEGACY`）
  - 冲突：`BoardConfigQcom.mk` 已从 `vendor/lineage` 删除，Soong module 插入点又与当前
    FM module 重叠。
  - 处理：Soong 的 `stagefright_qcom_legacy` 与 FM module 都保留；板级变量改落
    `hardware/qcom-caf/common/BoardConfigQcom.mk`，并入 pre-UM 迁移提交。
  - 目标：`vendor/lineage` 的 `938b05db`，以及 `hardware/qcom-caf/common` 的
    `8fbd8b9`。
