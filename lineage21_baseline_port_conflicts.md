# LineageOS 21 精简基线补丁移植记录

日期：2026-08-11

来源：`/home/guaiyihu/Android/lineage-20.0/docs/lineage20_current_baseline_delta.md`。

移植开始前，所有此前的 21.0 本地移植已复位到当前 manifest 选定的上游 commit；每个被复位
项目保留 `backup/pre-baseline-reroll-20260810` 本地分支，便于审计或恢复。本文件仅记录本轮
75 项精简基线中出现冲突、空提交、跳过或跨 Android 14 路径改落的情况。

## 基线复位

- 已复位的旧移植项目：art、bionic、device/lineage/sepolicy、jemalloc、perfetto、
  frameworks/av、frameworks/base、frameworks/native、telephony、hardware/interfaces、
  hardware/lineage/interfaces、qcom common/wlan、hardware/ril、Bluetooth、Connectivity、
  NetworkStack、Wifi、adb、system/{bpf,core,netd,sepolicy}、vendor/lineage。
- `.repo/manifests/default.xml` 的既有 BFSU mirror 修改属于用户工作区修改，未触碰。

## android manifest

- 来源 `c02014a`、`3071fae`、`21f0ab2`。
- Android 14 不再有 `frameworks/libs/net` 独立项目，其 BPF map 改动已并入
  `packages/modules/Connectivity`；反过来，Android 14 已把 QCOM BoardConfig 从
  `vendor/lineage` 搬到 `hardware/qcom-caf/common`，因此 21.0 override 集合必须去掉前者并
  增加后者。
- 2026-08-11 只读检查 `github.com/tiger-cave`：本轮目标仓库中仅
  `device/lineage/sepolicy`、`hardware/qcom-caf/wlan`、`packages/modules/Bluetooth`、
  `packages/modules/Connectivity`、`packages/modules/Wifi` 已有 `lineage-21.0` 分支；
  `hardware/qcom-caf/common`、三个 msm8960 CAF HAL 以及多数公共源码仓库仍无对应分支。
- 处理：暂不修改 `android/default.xml`，也不让实际 `.repo/manifests/default.xml` include
  一个当前必然导致 `repo sync` 失败的 snippet。manifest 的 3 项记为发布前待办；用户的
  BFSU mirror 修改保持不变。

## bionic

- 来源 `6876f5a07`（逐进程 target SDK override）。
- 冲突：Android 14 已删除 `libc/arch-x86_64/string/avx2-wmemset-kbl.S`，来源提交只改变该
  文件的 executable bit。
- 处理：保留 Android 14 的删除结果，只移植 linker override 逻辑。
- 目标：`56a0dd67a`。

## frameworks/base

- 来源 `2cf43110d545`、`ca01db07d00f`、`785dec785f5b`、`05feddeedfc3`。
- 冲突：Android 14 的 binder freeze API 增加 timeout 参数，又增加 `Frozen`/`Unfrozen`
  task-profile 校验和动态 freezer path JNI；四个来源提交连续修改同一段 Java/JNI 代码。
- 处理：保留 Android 14 三参数 binder ioctl 和 profile 有效性检查；恢复 native freezer
  enable，移除动态 path JNI，最终固定使用 cgroup v1 freezer 路径，不执行 cgroup v2
  enable 动作。
- 目标：`54a4ab7ae21e`、`81ccde3c5c3f`、`75bf4fc6450a`、`82dba54077e1`。

## frameworks/native

- 来源 `74beb91883`、`5345c4ea75`。
  - 冲突：`postComposition` 已重构到 `onCompositionPresented`，display 判断改为
    pacesetter display。
  - 处理：在 Android 14 普通 cleanup 与 powered-off pacesetter cleanup 两处应用
    `DISABLE_POSTRENDER_CLEANUP`。
  - 目标：`347a3ed25b`、`259a06e93c`。
- 来源 `0499dfbdcf`（virtual display framebuffer cleanup）。
  - 处理：Android 14 已删除对应 `cleanFramebufferCache()` 调用，跳过。
- 来源 `c6c67b5355`（恢复 `debug.sf.disable_backpressure`）。
  - 冲突：Android 14 已把 backpressure 判断搬进 `FrameTargeter`。
  - 处理：保留 property，并在当前 pending-frame 提交抑制点检查
    `mPropagateBackpressure`。
  - 目标：`6e0f86d1db`。
- 来源 `de094e4366`（32 位 gralloc usage 无符号扩展）。
  - 处理：Android 14 已有等价实现，空提交，跳过。
- 来源 `9ac36150a1`（threaded RenderEngine texture 操作）。
  - 处理：Android 14 已删除 `genTextures/deleteTextures` API 和调用点，无法也无需接入，
    跳过。

## frameworks/opt/telephony

- 来源 `b72942d42e`（无效 subId 保护）。
  - 冲突：Android 14 改用 `SubscriptionManagerService`，setter 参数顺序也改变。
  - 处理：一次取得并校验 subId 后调用当前的 `setMccMnc(subId, operatorNumeric)` 和
    `setCountryIso(subId, iso)`。
  - 目标：`f5fe65f97e`。
- 来源 `23f2a4e77f`（2G signal strength fixup）。
  - 处理：Android 14 已删除 IRadio 1.0 fixup 调用链，1.0/1.2 回调明确为 unsupported；只
    恢复函数会成为死代码，因此跳过。
- 来源 `979c875bfe`（恢复 Telephony IOem）。
  - 冲突：service 常量、proxy getter、初始化循环和 data-call API 已重构，且 Android 14
    已删除 OEM hook 在 `CommandsInterface`/`BaseCommands`/`Phone`/IMS/test fake 中的依赖链。
  - 处理：按 `HAL_SERVICE_RADIO` 和当前 proxy API 接入，保留新 service capability 检查和
    data-call 实现；另补完整 deprecated OEM hook Java 调用链，不能只删除 `@Override`。
  - 目标：`af1e1dd053`、`bdd2fbf82d`。

## hardware/lineage/interfaces

- 前置结构冲突：Android 14 上游 `4c474a5` 删除了完整 `wifi/1.0-legacy`。
  - 处理：目标 `73fb7ec` 恢复被删的 63 个 HIDL 1.6 legacy HAL 文件，作为本组补丁的载体。
- 来源 `0a0d7ab`（动态 STA/AP interface）。
  - 冲突：恢复出的 Android 14 HAL 已有更新后的动态接口实现，并包含 HIDL 1.5/1.6、
    bridged AP 和 subsystem restart 支持；旧实现会形成重复方法/成员。
  - 处理：跳过，保留 Android 14 实现。
- 来源 `3bb3bad`（Android T 编译修复）。
  - 冲突：来源会删除 lazy-service 分支；套到 Android 14 后会删掉 `kLazyService` 定义但仍
    保留使用点，造成编译错误。
  - 处理：完整保留 Android 14 HIDL 1.6/lazy registrar，只移植 switch 诊断和缺失 return
    修复。
  - 目标：`f1e4cef`。
- 来源 `1b7ad45`（channel width return type）。
  - 处理：Android 14 的 `default` 已返回 invalid，且新增 320 MHz，功能已包含，跳过。
- 来源 `5254703`（`NAN` 宏冲突）。
  - 处理：恢复出的 Android 14 `wifi.h` 已包含相同 `#undef NAN`，跳过。
- 来源 `62b141d`（basic USB HAL override）。
  - 冲突：模块从 USB 1.0/1.2 升级到 1.3。
  - 处理：在 `usb/1.3-basic` override AOSP 1.0 service 和当前 QTI 1.3 service。
  - 目标：`51d3d38`。

## packages/modules/adb

- 来源 `ed951f12`（legacy FunctionFS）。
- 冲突：`transport.cpp` 的 host-only 条件块位置已变化。
- 处理：沿 Android 14 结构将 USB transport 条件扩展为 `ADB_HOST || LEGACY_FFS`；编译期
  复核 LineageOS-UL Android 14 适配后，补回 reverse-forward 的 `ADB_HOST` 保护，并将
  legacy `is_adb_interface()` 返回类型同步为当前头文件声明的 `bool`。
- 目标：`520361e9`、`a8cd9c61`。

## packages/modules/Bluetooth

- 来源 `4a8e368e10`。
  - 实际 diff 与提交标题不一致：内容是 vendor capability property 开关，而不是 LE event
    mask status；Android 14 已有同名 property、默认值和同步等待实现。
  - 处理：跳过，避免重复定义。
- 来源 `4b0f81313d`（malformed vendor capability response）。
  - 冲突：HCI 日志/断言格式和 stack timeout 已重构。
  - 处理：在当前 command-complete 路径把 `0xffff` 映射为等待中的 vendor capability
    opcode；保留 Android 14 timeout property 与硬件倍数，将 start 默认值调为 20000 ms。
  - 目标：`7d2d346d18`。

## packages/modules/Connectivity（含原 frameworks/libs/net）

- 来源 `9e3d06ff5`（允许无 BPF）。
  - 冲突：Android 14 `initPrograms()` 增加 cgroup2、kernel version 和 pinned program 检查。
  - 处理：保留这些检查，但 `BpfHandler::init()` 对 program/map 初始化失败只记录错误并
    继续，避免 abort。
  - 目标：`6ff2cf9cb0`。
- 来源 `448920bbb577`（原 `frameworks/libs/net`）和 `f2e46aad2`。
  - 冲突：`frameworks/libs/net` 已删除；BpfMap 搬到 Connectivity 并拆为
    `BpfMapRO/BpfMap`，pathname 构造器仍会 abort。
  - 处理：改落 `staticlibs/native/bpf_headers`，pathname 构造不因 map 缺失 abort，增加只读
    与读写 `isOk()`；singleton map 调用点失败返回 `-ENODEV`。
  - 目标：`eec7cc2576`。
- 来源 `ac66c88abf`（qtaguid 流量统计回退）。
  - 冲突：JNI 已从按类型返回 `jlong` 改为返回 `NetworkStats.Entry`，统计结构从 `Stats`
    改为 `StatsValue`。
  - 处理：重写 `/proc/net/xt_qtaguid` parser 填充 `StatsValue`，在 total/interface/UID 三个
    当前 JNI 入口构造 Entry。
  - 目标：`ea4de27e00`。

## packages/modules/NetworkStack

- 来源 `9948e37f9`。
  - 冲突：Android 14 改成 force-disable chicken flag，并重命名 netlink monitor。
  - 处理：在当前构造路径直接把 parsing 默认设为 false，保留当前 monitor。
  - 目标：`21155e259`。
- 来源 `533d05119`。
  - 冲突：`TcpSocketTracker` 已重写，删除旧 `RoutingAttribute` 与 Dependencies capability
    方法。
  - 处理：保留当前 tracker，在 `pollSocketsInfo()` 入口根据 `uname()` 对 `< 4.4` 直接返回。
  - 目标：`d5b9c1c5a`。

## packages/modules/Wifi

- 来源 `9e9c89bfc2`。
- 冲突：Android 14 增加 feature capability 和 primary-interface 判断。
- 处理：保留新判断；仅在 primary interface 实际调用 HAL 且失败时递减计数，失败或不支持
  时继续使用 interface packet counters 回退。
- 目标：`2e65c2c540`。

## system/bpf 与 system/core

- `system/bpf` 来源 `81aebe0`：Android 14 已包含不强制 array 非零索引探测的等价变化，
  空提交，跳过。no-BPF 主提交目标为 `c0b7cca`。
- `system/core` 来源 `a524da6cd`：Android 14 已用 `CgroupsAvailable()` 包住 process-group
  创建、profile 和 memcg 配置，无 cgroup 时不会进入 fatal 路径；旧 `#if 0` 实现跳过。
  freezer v1 目标为 `c303ef41b`。

## system/sepolicy

- 来源 `9f4718830`（`sysfs_disk_stat` / storaged）。
  - 冲突：Android 14 删除 API 28 compat 文件，并增加 API 34 和 `202404` 冻结快照。
  - 处理：保留 API 28 删除；补齐当前策略、29–34/202404 快照、storaged 规则和各级 ignore
    mapping。
  - 目标：`19a2df76e`。
- 来源 `0671204a9`（Bluetooth vendor capability property）。
  - 冲突：当前策略和 API 34/202404 已包含 property，只有 API 33 快照缺少。
  - 处理：仅补 API 33 快照。
  - 目标：`7feeb5de9`。

## vendor/lineage 与 hardware/qcom-caf/common

- 来源 `d8e61e15`（恢复 pre-UM family）。
  - 冲突：Android 14 已将 `qcom_boards.mk` 和 `BoardConfigQcom.mk` 从 `vendor/lineage` 搬到
    `hardware/qcom-caf/common`。
  - 处理：平台列表、legacy audio、gralloc bit 10、hardware variant 以及来源 `f24c3a55`
    的 `TARGET_USES_QCOM_BSP_LEGACY` 板级赋值改落 qcom common。
  - 目标：`hardware/qcom-caf/common` 的 `89eb4dd`。
- 来源 `9bfe4cae`、`a47f596a`。
  - 冲突：Soong 插入点已有 Android 14 的 UBWCP gralloc、power/powershare 和 FM 配置。
  - 处理：保留新模块与变量，再追加 process SDK override 和 memfd backport。
  - 目标：`c3672711`、`ed5e0bc2`。
- 来源 `f24c3a55`。
  - 冲突：`config/BoardConfigQcom.mk` 已删除，Soong module 插入点与 FM module 重叠。
  - 处理：板级变量并入 qcom common；`stagefright_qcom_legacy` 与 Android 14 FM module 同时
    保留。
  - 目标：`vendor/lineage` 的 `a6084b44`，以及 qcom common 的 `89eb4dd`。

## 当前影响面

- 高耦合：no-BPF/cgroup v1、Telephony/IOem、legacy Wi-Fi HIDL。这三组必须按依赖链整体
  验证，不能只看单个提交能否 cherry-pick。
- 中等：SurfaceFlinger cleanup/backpressure、Bluetooth vendor capability、legacy
  FunctionFS、QCOM pre-UM Soong/BoardConfig。
- 低：allocator/memfd、media/audio 小修、SELinux label、WLAN TSF 等大多直接摘取。
- 已明确保持 Android 14 上游：public camera/HAL1 framework、HWUI、`hardware/interfaces`
  Audio/Bluetooth 变更、Audio HAL 2.0 恢复和 rild hwbinder mmap 调整均未重新引入。

## 编译与 LineageOS-UL 后续复核（覆盖上文的相关判断）

- 用户要求停止编译前，定向构建运行至约 38%，在 `frameworks/opt/telephony` 因缺少
  `android.hardware.radio.deprecated.V1_0` Java 可见性失败，共 7 个 IOemHook 符号错误。
  接口本身仍在 `hardware/interfaces`；直接缺项是 telephony `Android.bp` 的
  `android.hardware.radio.deprecated-V1.0-java-shallow`。
- 对照 LineageOS-UL 及 Xiaomi msm8960 Android 13 设备 manifest 后，确认本轮只按
  Android 13 baseline delta 重放还不够：IRadio 1.0--1.3、HIDL 1.4 legacy Wi-Fi、完整
  GLES RenderEngine、no-BPF/cgroup 容错等能力原本在 Android 13 基线中，但被 Android 14
  基线删除，因而不会出现在 75 项 delta 清单内。
- 上文 telephony 2G fixup、legacy Wi-Fi dynamic interface、RenderEngine texture API 和
  `system/core` cgroup 非致命处理的“跳过”结论，经 UL 复核后均改判为错误或不完整。
- `system/netd` 两项、`hardware/ril` 五项、art/jemalloc/perfetto 以及部分
  `frameworks/av` 与 UL patch-id 一致；qcom common 的跨仓落点也与 UL 结构一致。
- 本轮 UL 检查只作分析，没有修改上述已提交补丁代码。完整证据、优先级和建议补充项见
  `docs/lineage21_lineageos_ul_gap_analysis.md`。

## LineageOS-UL 补充迁移结果（2026-08-11）

上面的“只作分析”是第一次对照时的阶段性边界，现已被用户随后授权的实施覆盖。本轮按
“先核父链和 patch-id，再 cherry-pick；有偏移时对比 UL 最终树和本地冲突解”的规则完成
补充迁移。没有编译，也没有向任何远端 push。

### 已完成的兼容链

| 兼容链 | 目标项目与主要提交 | 最终结果 |
|---|---|---|
| IRadio 1.0--1.3 / IOemHook / 2G | `frameworks/base` `01f2b12444ff`、`16c7fd404d07`；`frameworks/opt/telephony` `561ca62cba`、`64edc7b278`、`30dc844633` 及 `e7a1897dac`--`156a787717`；`packages/services/Telephony` `6004b5915` | 恢复旧 HIDL Radio、IWLAN legacy 和 2G 修正；telephony 已加入 deprecated radio shallow Java 依赖。 |
| legacy Wi-Fi HIDL 1.4 | `hardware/lineage/interfaces` `2c172e0`--`54d472d`；`frameworks/opt/net/wifi` `dfd77348c`--`b120b39bc`；`hardware/libhardware_legacy`、`wpa_supplicant_8`、`build/soong`、`build/make` 配套提交 | `wifi/1.0-legacy` 最终树与 UL 一致，保留本地 USB 1.3 basic override。 |
| no-BPF / cgroup / gpuservice | Connectivity `9a2a3f11a1`--`b458be7d1c`（含本地修正 `0778ed7345`）；DnsResolver `4e953b71`；system/bpf `6f2ee68`；system/core `93b048679`；frameworks/base `4f91ea49d6c7`、`b493de65a36a`；frameworks/native `f854245342`、`8719ab4778`；NetworkStack `905e3a023`--`a2f6b9f7a`；netd `d69afbb5` | 显式 `ro.kernel.ebpf.supported=false` 时跳过 BPF 初始化，保留 qtaguid 回退；cgroup/RT/FTP helper 失败不再阻止旧设备启动。 |
| GLES RenderEngine | `frameworks/native` `c1682af2b6`--`1a31349111` | 恢复完整 GLES、threaded texture API 和 Android 14 fixup；保留本地 SF cleanup/backpressure/flicker 修复。 |
| mapper / camera / HIDL ABI / sepolicy | `hardware/interfaces` `45aae2dd4b`；`frameworks/av` `a6b9eeaaf3`；`vendor/lineage` `4e975fcf`；`system/core` `f65a932b1`；`system/libhidl` `0d55452`、`2ba6ca8`；`system/libhwbinder` `72a6633`；`device/lineage/sepolicy` `79a12ce`、`43b8876`、`463189f` | 支持 mapper 2/3/4、Xiaomi CameraParameters、HAL1 manifest ABI、旧 camera/Wi-Fi/GNSS label 和旧 camera vendor 扩展字段。 |
| 设备直接依赖的零散项 | `vendor/qcom/opensource/power` `aa2a60f`；`build/soong` `d68211d60`；Bluetooth `c84e5d9649`；frameworks/native `7e0eb235e3` | 恢复 msm8960 QTI power、允许 host `xz`、蓝牙 RT 失败降级、binder threadpool shrink 非致命。 |

### 实际冲突与解法

1. **Telephony RIL OEM 方法**：UL 在旧 HAL 恢复提交中留下两个空的 OEM request 方法，
   与本地已经恢复的可工作 IOemHook 调用链冲突。最终保留本地方法体，同时采用 UL 的
   IRadio 1.0--1.3 proxy/response 链和 shallow Java 依赖；这里是有意偏离 UL 最终树。
2. **Connectivity `NetdUpdatable`**：UL 原实现把 property 判断写反，导致设备明确设置
   `ro.kernel.ebpf.supported=false` 时仍初始化 BPF。目标先摘 UL，再以 `0778ed7345` 修正为
   “property 缺省时支持，显式为 false 才禁用”。Xiaomi 设备树确实设置了 false。
3. **`libnetworkstats` 安全回退**：UL 与本地已有 BpfMap 防护在三个位置冲突。最终同时
   保留本地 `-ENODEV`、输出清零、单次 map 引用，以及 UL 的 `isValid()` 和缺 map 检查。
4. **`system/bpf` 父树漂移**：UL 补丁基于仍含旧 proc/loader 路径的父树，而 Android 14
   r50 已删除这些代码。没有复活已删除路径，只在现存 sysfs 子目录和 ELF load 失败点
   进入统一 `fail`，设置禁用 property 并以兼容方式返回；现存文件的最终树与 UL 等价。
5. **NetworkStack TCP info**：UL 后续提交把所有设备的 TCP polling 都关闭；本地原实现
   只对 `< 4.4` 内核禁用。恢复 UL 的完整 capability 生命周期，但保留内核版本判断，跳过
   会全局禁用的 `ca7e27a61`。
6. **legacy sepolicy label**：UL Wi-Fi/GNSS label 与本地 legacy vibrator label 修改同一
   `service_contexts` 区域，最终两者都保留。
7. **msm8960 display `Android.mk`**：冲突前先检查完整父链。UL `2b37dc5d63` 与本地
   `a2530589e3` patch-id 相同，跳过重复项；其父提交的 dump 代码删除已存在。冲突来自本地
   Android S 时代追加的 Skia/nativewindow/GLES/png 依赖，而 UL 的后续 U 修复明确删除这些
   已失效依赖，因此采用 UL 结果。最终与 UL 只差本地 gralloc import validation 修复。
8. **Bluetooth RT 降级**：`e0f9ca0d9d` 的父链包含 sysbta HAL 和 eSCO unit-size 两个
   可选功能，但三者修改文件完全不重叠且无符号依赖。只摘 RT/定时器降级提交，未带入设备
   没有配置的两个父功能；目标提交为 `c84e5d9649`。

### msm8960 与 Xiaomi 仓库

- 从 Android 13 工作区原样复制并建立 `lineage-21.0` 分支：
  `device/xiaomi/aries` `390eb95c99ef`、`device/xiaomi/msm8960-common` `849ee8e35d57`、
  `vendor/xiaomi/aries` `2c203538fdf1`、`vendor/xiaomi/msm8960-common` `d065201ea30b`、
  `kernel/xiaomi/aries` `75d0abbd945d`。五个目标 tree hash 均与 20.0 来源 HEAD 相同。
- 三个 CAF HAL 建立 `lineage-21.0-caf-msm8960`：audio `5f78e51c79ee`、display
  `26e087efeafb`、media `b128243b11a9`。先保留 Android 13 的设备修复，再迁入 UL 的 U
  build fix。与 UL 最终树的剩余差异分别仅为 source visualizer typedef、gralloc import
  validation、logical constant 三项本地修复。
- `.repo/manifests/snippets/lineage.xml` 以 `ca0e35d` 新增 msm8960 `os_pickup.mk` linkfile，并已用
  `repo sync --local-only hardware/qcom-caf/common` 生成
  `hardware/qcom-caf/msm8960/Android.mk -> ../common/os_pickup.mk`。
- 只读检查确认 `tiger-cave` 尚无五个 Xiaomi 仓库；三个 CAF 仓库虽存在，但没有要用的
  `lineage-21.0-caf-msm8960` ref。因此没有提前加入会使新工作区 `repo sync` 失败的 project
  条目，也没有 push。当前这些目录还不是 repo manifest 管理项目。

### 明确未迁入的 UL 项目

- Audio HAL 2.0：设备明确打包 HIDL 4.0。
- cameraserver32 全局开关：aries 产品本身就是 32 位，不需要再引入双架构 workaround。
- GNSS/camera `.legacy` wrapper：产品使用 AOSP passthrough `gnss@1.0-impl`、
  `camera.device@1.0-impl` 和 provider 2.4，不使用 UL wrapper 模块。
- Bluetooth sysbta/eSCO property：设备树没有相应 property；只迁入 RT 失败容错。
- NFC/NXP 整栈、Consumer IR framework、GPS rollover、sensor timestamp、隐私/UI hack：
  common 树里只有 PN544 uevent 注释/节点及通用内核配置，没有 aries product package 或
  property 触发依据。
- rild mmap、fast reboot、全局 ignore neverallow、user build `su`：风险高且精简基线已
  主动排除，不因 UL 收录而恢复。

### 非编译静态检查

- 39 个本轮涉及项目均为 `dirty=0`、`unmerged=0`、无 `CHERRY_PICK_HEAD`。
- 功能链定点检查确认 deprecated radio shallow Java、旧 HAL 版本、GLES RenderEngine、
  camera vendor 字段、msm8960 power、XZ ramdisk、CameraParameters 和 BPF false property
  的生产者/消费者均已落到目标树。
- `git diff --check` 最初只发现 frameworks/base 两个 API 文件和 frameworks/av 一个 camera
  文件的末尾空行；已分别以 `92caca5916af`、`ac8f688c22` 做纯格式清理。
- Android 13 内核来源本身带 7 处字面冲突标记，目标与来源逐文件完全一致：其中 6 处在
  prima 的版权注释中，不参与预处理；1 处在未被 aries 使用的 `msm8974_defconfig`。它们不
  是本轮未解决的 Git 冲突，为保持来源 tree hash 未擅自修改。
- `.repo/manifests/default.xml` 仍只有用户既有的 BFSU mirror 修改且未被提交；本轮 manifest
  提交仅为 `ca0e35d` 的 msm8960 linkfile。

## `mka bacon` 编译期冲突补记（2026-08-11）

1. **Telephony OEM hook 接口重复（10%）**：`telephony-common` 编译发现
   `BaseCommands.setOnUnsolOemHookRaw/unSetOnUnsolOemHookRaw` 以及
   `CommandsInterface.invokeOemRilRequestStrings/setOnUnsolOemHookRaw/
   unSetOnUnsolOemHookRaw` 被定义两次。根因不是遗漏父提交，而是本地先摘的
   `bdd2fbf82d`（恢复 OEM hook command interfaces）与后摘的 UL `561ca62cba`
   （恢复 IRadio < 1.4 API）都恢复了同一组接口；后者在冲突偏移处理中被追加成第二组。
   复核 LineageOS-UL `lineage-21.0` tip `28c435aabe` 后确认 UL 最终树只保留第一组。
   处理为删除 `bdd2fbf82d` 与 UL 恢复链已经重叠的第二组声明/实现，保留本地完整
   IOemHook proxy、response/indication 调用链；去重后的两个文件在相关区域与 UL 一致。
2. **Xiaomi CameraParameters 使用私有 String8 API（增量 0%）**：把旧
   `frameworks/av/camera/CameraParameters.cpp` 复制到设备树作为 vendor static library 后，
   Android 14 的 `String8::string()` 已不可公开调用，7 处编译失败。LineageOS-UL
   `frameworks/av` 提交 `12b04a5ee10b` 正是同文件的对应迁移；目标设备树按其逐行把
   `string()` 改成公开的 `c_str()`，不改变 CameraParameters 的解析和 ABI 行为。
3. **msm8960 GPS 缺少显式 libhardware 头依赖（20%）**：`libgps.utils` 编译
   `loc_target.cpp` 时找不到 `<hardware/gps.h>`。头文件仍位于 Android 14 的
   `hardware/libhardware/include_all`，问题是 Android 13 设备树依赖了已经消失的全局
   include 路径。LineageOS-UL 的 `android_hardware_qcom_gps` 没有 msm8960 专属修复，
   其 `lineage-21.0` 只改动 msm8994；对照同一源码树已适配 VNDK 的 msm8996 写法后，
   为 `libgps.utils` 显式加入 `libhardware_headers`，并由 `libgps.utils_headers` 导出该
   头依赖给包含 `gps_extended_c.h` 等头文件的下游模块。没有改 GPS 实现或 API。
4. **msm8960 相机接口缺少显式 libutils 头依赖（30%）**：vendor 模块
   `libmmcamera_interface2` 编译 `mm_camera.c` 时找不到 `<utils/Log.h>`。Android 13
   设备树与来源分支都没有显式声明该头依赖；LineageOS-UL 组织没有 Xiaomi msm8960
   设备仓可直接摘取。复核 Android 14 源码后确认头文件由 `libutils_headers` 导出，且
   LineageOS-UL 的 `android_hardware_qcom_media` `lineage-21.0-caf-msm8960` 分支也用
   `libutils_headers` 解决 vendor media 模块访问 AOSP `utils/*` 头的问题。因此仅为
   `libmmcamera_interface2` 增加该 header library，保留已有 `liblog` 链接和相机实现。
   该依赖生效后，Android 14 的 gnu17/Clang 严格检查继续发现 6 个旧 C 文件依赖间接的
   `memset`、`memcpy`、`snprintf`、`strerror`、`malloc` 声明。AOSP Qualcomm 原始 msm8960
   源码同样缺少这些标准头，未找到可直接摘取的 UL 补丁；按各文件实际使用显式加入
   `<string.h>`、`<stdio.h>`、`<stdlib.h>`，没有关闭隐式函数声明错误或改变运行逻辑。
5. **legacy FunctionFS 的 Android 14 冲突漏解（增量 15%）**：`libadbd_core` 编译同时
   发现 `transport_legacy.cpp` 的 `is_adb_interface()` 返回类型仍为 Android 13 的 `int`，
   以及 `transport.cpp` 新增的 reverse-forward 方法落在 host-only 条件块之外。根因是
   本地 `520361e9` 从 Android 13 摘取时，只处理了 USB transport 条件块的显式冲突，漏掉
   两处由 Android 14 后续代码演进形成的语义偏移。LineageOS-UL
   `android_packages_modules_adb` 的 `lineage-21.0` 提交 `32d660acfb49` 已包含精确修复：
   返回类型改为 `bool`，reverse-forward 区域前补 `#if ADB_HOST`。以 `a8cd9c61` 补齐后，
   原 legacy FunctionFS 提交涉及的 8 个文件与 UL `lineage-21.0` tip `5ad3945967c8`
   逐文件无差异；不是遗漏父提交。
6. **设备专用 CameraParameters 缺少 libutils 头依赖（增量 22%）**：
   `camera_parameters_xiaomi_msm8960` 编译复制到设备树的 `CameraParameters.cpp` 时找不到
   `<utils/Log.h>`。LineageOS-UL 没有 Xiaomi msm8960 设备仓，组织内也没有同名模块补丁；
   文件此前的 `String8::c_str()` 修正只改变源码 API，没有为设备侧 Soong 模块带入 AOSP
   头依赖。按 Android 14 `libutils_headers` 的导出方式，仅为该 static library 增加
   `header_libs: ["libutils_headers"]`，目标提交为 `af084902`，不改变链接关系和运行逻辑。
7. **no-BPF 补丁遗漏直接父提交（增量 5%）**：`netbpfload` 编译在
   `createSysFsBpfSubDir()` 失败分支使用了未声明的 `failed`。本地 `a7d6a1e078` 对应 UL
   `fce09cc548`，补丁本身虽逐行一致，但 UL 中它的直接前置功能提交
   `35b91cfa36`（旧内核 BPF map 不可用时的整体降级）没有迁入；后置提交因此只带入了对
   `failed` 的一次赋值。补迁完整父提交为 `e9a0833603`，覆盖 NetBpfLoad、BpfMap、
   NetworkStats 与 BpfNetMaps 共 6 个文件。两个冲突来自本地已先摘 UL 后续的
   `libnetworkstats` 安全检查：最终保留三个 map 的 `isValid()/isOk()`、`-ENODEV` 与输出
   清零逻辑，同时采用 UL 父链把 `isOk()` 公开并取消旧内核 map 构造时的强制 abort。
   `NetBpfLoad.cpp` 的 `failed` 生命周期及统一降级路径与 UL `lineage-21.0` tip 对应区域
   一致。完整构建进一步发现，反序迁移使父提交的 `isOk(bool = false)` 与已存在的
   `isOk()` 包装发生调用歧义；以 `70390e1d4b` 去掉内部 bool 重载的默认参数，保留只读
   包装传 `false`、可写包装传 `true` 的后续检查语义。冲突解没有退回到只补变量声明的
   局部 workaround。
8. **设备 bdaddr 与 legacy camera 的 Android 14 API 漂移（增量 34%）**：
   `bdaddr_xiaomi.c` 因 Android 14 不再容忍隐式 libc 声明而缺少 `FILE/fopen/fprintf/fclose`；
   `camera.legacy.msm8960` 则找不到 `<camera/Camera.h>`，并在旧 HAL 代码中发现 29 处实际
   `String8::string()` 调用。LineageOS-UL 没有 Xiaomi/msm8960 设备仓；GitHub 上能找到的
   mako、CAF 与同源 Xiaomi HAL 仍是旧 framework `CameraInfo` 写法，没有 Android 14 可直接
   摘取的设备补丁。此前 `bc10734a` 已有意移除 vendor HAL 对不可用
   `libcamera_client` 的平台链接，因此没有为取一个头文件而把该依赖加回。目标
   `9dd92efbb5` 为 bdaddr 显式加入 `<stdio.h>`，将 V4L2 HAL 内部 camera info 参数改用
   `<hardware/camera.h>` 已提供的标准 `camera_info`，并移除不再需要的
   `<camera/Camera.h>`；所有实际 String8 调用机械改为等价公开 `c_str()`，包括备用非
   V4L2 实现。定向 `m bdaddr_xiaomi camera.legacy.msm8960` 已完成 camera 编译、链接、
   strip 和安装，未新增 platform/vendor 链接。
9. **设备音频、传感器与 atomic shim 的全局头路径消失（增量 34% 后）**：
   `audio_amplifier.msm8960` 找不到 `<system/audio.h>`，`sensors.msm8960` 找不到
   `<hardware/sensors.h>`，`libshims_atomic` 找不到 `<cutils/atomic.h>`。三者都是 Android 13
   Make 模块依赖旧全局 include 路径，在 Android 14 收紧头文件可见性后暴露的显式依赖
   缺口。LineageOS-UL 没有 Xiaomi/msm8960 设备仓或同名模块；GitHub 主 LineageOS 的
   `android_device_samsung_msm8974-common` 同类 MultiHAL 在 `sensors/Android.mk` 中明确
   使用 `libhardware_headers`。本地 Android 14 定义确认 `libhardware_headers` 的 vendor
   变体导出 `hardware/*` 并传递 audio/cutils 头，`libaudio_system_headers` 和
   `libcutils_headers` 也分别导出目标模块实际包含的头。最终按直接依赖关系为 amplifier
   加 `libaudio_system_headers`，为 sensors 加 `libhardware_headers`，为 atomic shim 加
   `libcutils_headers`；没有更改源码、链接库或运行逻辑。定向
   `m audio_amplifier.msm8960 sensors.msm8960 libshims_atomic` 三个模块均完成编译、链接和
   安装，仅保留旧源码原有的非致命 warning。
10. **内核 XZ ARM BCJ 与 Android 预编译工具不兼容（完整构建 96%）**：终端末尾看似停在
    metalava，但 `out/verbose.log.gz` 中首个真实失败是生成
    `KERNEL_OBJ/arch/arm/boot/zImage` 时 `xz: Unsupported filter chain or filter options`。
    Android 构建路径优先选中的预编译 xz 5.2.5 不支持该二进制提供的 ARM BCJ filter；同一
    参数交给 `out/.path/xz` 对应的宿主 xz 5.8.2 可正常压缩。LineageOS-UL 没有对应修改，
    GitHub 上 `javifo/replicant-next-vendor_lineage` 的精确修复
    `1bfc1132b01bebb3e46b7f3da7356c3a011ec00a` 则明确针对同一错误，把宿主 xz 通过
    `XZ=$(KERNEL_XZ)` 传给内核构建。摘取该提交时 `build/tasks/kernel.mk` 与
    `config/BoardConfigKernel.mk` 因 Lineage 21 已演进的 Clang/toolchain 布局发生冲突；
    目标 `beb8a278` 保留当前完整工具链逻辑，仅合入 host-xz 变量及 Soong 导出，没有恢复
    上游旧版重复的 toolchain path 块。继续检查直接依赖发现，本地 Linux 3.4
    `scripts/xz_wrap.sh` 仍写死执行 `xz`，因此仅摘 vendor 提交仍不会生效；对照 Linux 上游
    `8dfb61dcbaceb19a5ded5e9c9dcf8d05acc32294` 的相关一行，以 `2b43dae05069` 改为
    `exec ${XZ:-xz}`，既接收 Android 的显式覆盖，又保持独立内核构建的旧默认行为，未宽泛
    回移该上游提交其余九个压缩工具改动。手工用宿主 xz 压缩现有 Image 成功，随后真实
    `m bootimage` 完成 zImage、ramdisk 与 boot.img，确认变量传递链和最终 ARM BCJ 压缩均已
    生效。
11. **API 签名文件的生成格式被误当作尾部空白（完整构建 37%）**：
    `api-stubs-docs-non-updatable` checkapi 显示 `frameworks/base/core/api/current.txt` 在
    `android` 与 `android.accessibilityservice` package 之间、以及文件末尾各少一个空行。
    同一问题也存在于 `test-current.txt`；四行均由此前纯格式提交 `92caca5916af` 删除，原因是
    `git diff --check` 会把 metalava 固定生成的 EOF 空行报告为 `new blank line at EOF`。
    逐文件核对主 LineageOS `lineage-21.0`、LineageOS-UL `lineage-21.0` 和本次 metalava 输出，
    三者都保留这四行，因此不是 API 内容变化，也不应运行 update-current-api 接受新接口。
    修正提交 `8c73bc8dba9a` 仅恢复生成格式；修正后的两个文件与 `92caca5916af^` 原始基线
    逐字节一致。以后对 metalava 管理的 `core/api/*current.txt` 不能仅凭全仓
    `git diff --check` 删除文件末尾空行，应以 checkapi 和基线文件为准。
12. **Broadcast Radio VINTF 条目缺少实例（完整构建 3% 增量）**：
    `check_vintf_vendor` 无法解析最终 vendor manifest，明确报告
    `android.hardware.broadcastradio has no instance`。Android 13 来源中的 1.0 passthrough
    条目只有 name、transport 和 version；Android 14 的 VINTF 解析器要求 HAL 至少带一个
    interface/instance 或 fqname。LineageOS-UL 没有 Xiaomi/msm8960 设备树可摘取；GitHub
    主 LineageOS 的 `android_device_samsung_msm8930-common` 对同为 32 位 passthrough 的
    Broadcastradio 1.0 声明为 `IBroadcastRadioFactory/default`。本地 AOSP 1.0 实现导出的
    `HIDL_FETCH_IBroadcastRadioFactory` 以及 framework 先枚举该 interface、再按实例名调用
    `getService()` 的路径也验证了这一名称。目标提交 `76cc4725` 只补该 interface 和 default
    instance，保留原 1.0 passthrough 架构与 FM 功能，没有换成不适配设备的 binderized 或
    Broadcastradio 2.0 服务。
13. **Android 14 已移除 legacy FCM 矩阵（VINTF 定向检查）**：补全 Broadcast Radio 实例后，
    `check-vintf-all` 才继续执行 framework/device 兼容性合并，并因设备 manifest 的
    `target-level="legacy"` 报告 `Cannot find framework matrix at FCM version legacy`。这不是
    某个 HAL 的局部冲突：Android 14 系统镜像只安装 FCM 5、6、7、8 和 202404，移除
    `target-level` 也会因缺少 Shipping FCM Version 失败。LineageOS-UL 的 `android_build`
    `lineage-21.0` 没有 VINTF/FCM 补丁，组织中也没有 msm8960 设备树；主 LineageOS 的现行
    设备树（例如 `android_device_essential_mata`）采用 `target-level="5"` 并通过
    `DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE` 合入设备扩展矩阵。目标提交 `c6e85ad5`
    因而保留 `PRODUCT_ENFORCE_VINTF_MANIFEST_OVERRIDE := true`（该开关仍用于旧 non-Treble
    libhidl 运行路径），把目标级别切到 Android 14 仍提供的最老 FCM 5，并只为实际落入
    “manifest 中存在但 framework matrix 未声明”清单的 Audio/Audio Effect 4.0、
    ConfigStore 1.1、Light 2.0 和 Vibrator 1.0 增加 optional 声明；同时复用
    `vendor/lineage/config/device_framework_matrix.xml` 覆盖 `vendor.lineage.touch`，没有复制
    通用矩阵内容。真实 `m check-vintf-all` 最终输出 `COMPATIBLE` 并成功完成；CAS、Power、
    USB、hostapd 和 supplicant 的 “not declared in FCM <= level 5” 是对 Android 14 独立
    manifest/后续矩阵实例的提示，不在最终未声明失败清单中，也不影响兼容检查结果。
14. **完整 `mka bacon` 回归通过**：以 `lineage_aries-ap2a-userdebug` 配置执行完整构建，
    4983 个 Ninja 动作及后续 target-files、system image、OTA 签名和最终刷机包封装均成功，
    总耗时 46 分 53 秒。产物为
    `out/target/product/aries/lineage-21.0-20260810-UNOFFICIAL-aries.zip`，大小
    691205689 字节；`unzip -tq` 未发现压缩数据错误，SHA-256 为
    `46c3748bf01300d698b662927d58e6a79889ea9239237ca840c2e9ae7469f3bc`。
15. **FunctionFS/ADB 组合切换竞态导致开机内核空指针重启（真机 `last_kmsg`）**：
    `/home/guaiyihu/last_kmsg.txt` 的 pstore 虽报告 1591 个不可恢复块，但致命调用链完整：
    开机约 15.037 秒在 `mutex_lock+0x24/0x74` 访问 `0x18`，调用方为
    `ffs_ep0_write`。用本次构建的 `KERNEL_OBJ/vmlinux` 映射 PC `c0620a88`，确认落在
    `drivers/usb/gadget/android.c` 的 `functionfs_ready_callback()`，且寄存器显示
    `ffs_function.android_dev == NULL`。根因是 adbd 写入 FunctionFS descriptors 时，USB
    functions 列表切换已清空 `android_dev`。参考 LineageOS/CAF 修复
    `acad00983b2aaa8d4599e881b2eb4aa4cdc1e179` 做跨内核树人工迁移：ready callback 在 ADB
    不属于当前 composition 时返回 `-ENODEV`，成功 bind 后保存有效 `android_dev`，closed
    callback 在 composition 已切走时使用保存值完成 disable/unbind，并对异常空值加保护。
    这里不是可直接 cherry-pick 的同仓提交；为避免只保护 ready 路径后在 close 路径留下
    生命周期问题，完整保留了参考提交中相互依赖的 ready/closed 两部分，目标内核提交为
    `37e9b99e1227`。真实 `m bootimage` 已完成内核编译、链接、ramdisk 与 boot.img 打包，耗时
    4 分 59 秒；产物 `out/target/product/aries/boot.img` 大小 7100416 字节，SHA-256 为
    `f4c795f3b26cbc41bf8d40aa11463541810d4d4e844886cb7c8f0f60f6b9bdf2`。该结果仅证明构建
    回归通过，是否消除真机重启仍需刷入后复测；日志中另有 SurfaceFlinger SIGABRT 与
    Gatekeeper VINTF 缺项，它们不是本次内核 Oops 的直接触发点。
16. **Android 14 `Debug.isVmapStack()` 要求运行内核导出配置（真机 `loggy`）**：
    加入 `renameat2`、EGL 选择和 Audio HAL 4.0 framework 支持后，真机已完成
    `odrefresh/dex2oat`，zygote、SystemUI、Launcher 与 AudioFlinger 均能启动，但
    `system_server` 在约 20 秒后稳定触发
    `android_os_Debug.cpp:1009 Check failed: result == OK Kernel configs could not be fetched`，
    5 次 SIGABRT 均由 `/proc/config.gz` 不存在引起。Android 13 的 framework 没有本次
    调用路径，因此来源分支的 `aries-perf-user_defconfig` 未暴露该缺口；Android 14 会用
    内核配置判断 `CONFIG_VMAP_STACK`。内核已有 `kernel/configs.c` 和对应 Kconfig，且
    `CONFIG_PROC_FS=y`，所以没有在 framework 中绕过断言，而是在设备 defconfig 中启用
    `CONFIG_IKCONFIG=y` 与 `CONFIG_IKCONFIG_PROC=y`。显式重生成 `.config` 后执行
    `m bootimage -j8` 成功，最终内核反向提取的配置包含两个选项，`System.map` 仍保留
    `sys_renameat2`。新 `boot.img` 大小 7118848 字节，SHA-256 为
    `e95e76c26bdb153f5343c87e72febd40ee3f100dce402d13db4d28cdace226d8`；刷写前的完整
    boot 分区备份位于设备 `/cache/boot-pre-ikconfig-20260812-0128.img`，SHA-256 为
    `fc005b03e1b5a39bc374a546150ce84692c48406e6514bbfce1928189c629885`。fastboot 刷写成功，
    运行态 ADB 已枚举为 `18d1:4ee7` 但持续 offline，需以后续 loggy 确认
    `/proc/config.gz` 可读以及 system_server 不再崩溃；本项源码尚未提交。
17. **UL legacy FunctionFS 在 Android 14 上遗漏 device-side transport 启动（真机
    `adb offline`）**：系统完整启动后，设备日志显示 FunctionFS 初始化成功并执行
    `registering usb transport`，但没有随后应出现的 transport read/write thread；主机发送
    第一个 ADB 包后固定在 5 秒超时。`transport.cpp` 把
    `usb_devices_start_detached()` 的调用条件放在 `#if ADB_HOST` 内，预处理后的设备端条件
    实际变成 `if (t->type == kTransportUsb)`，使每个 USB transport 都被标成 detached，
    `connection()->Start()` 永远不执行。该代码与 LineageOS-UL `lineage-21.0` tip 一致，
    属于 UL 最终树仍存在的运行时语义错误，而不是本地 cherry-pick 漏父提交或冲突解偏移。
    修复恢复 Android 13 的跨端 helper 语义：host 端仍按 libusb 环境决定是否 detached，
    device 端恒返回 false，从而启动 legacy FunctionFS transport；不改内核 USB gadget、
    FunctionFS AIO 策略或 ADB 安全属性。定向 `m com.android.adbd systemimage` 构建成功，
    签名 APEX 推入 system 后重启约 21 秒，主机状态由此前稳定 `offline` 变为 `device`；
    `sys.boot_completed=1` 后 shell 仍可用，确认握手和运行态 transport 均已恢复。
18. **旧设备属性禁用 Codec2 导致 Android 14 软件音频无解码器（真机无声）**：AudioFlinger
    已加载 Audio HAL 4.0，Tabla 声卡、ACDB 与 ES310 初始化成功，但铃声和 SoundPool 在
    PCM 下发前反复报告 `Failed to create audio/vorbis decoder`。系统 media swcodec APEX
    实际安装了 `c2.android.vorbis.decoder`，而 Android 13 设备树遗留的
    `debug.stagefright.ccodec=0` 在 Android 14 明确定义为隐藏全部 Codec2 组件；旧 OMX
    软件 Vorbis 实现又已不再构建。目标改为 `debug.stagefright.ccodec=1`，只把
    `c2.android.*` 音频编解码器提到第一优先级，保留 Qualcomm OMX 视频组件的现有排序。
    该修复先恢复可用的软件音频解码路径；真机产生 PCM 后仍需继续核验扬声器 mixer 路由，
    不能把解码前日志误判成 Audio HAL 或内核 PCM 故障。与 ADB 修复一同定向构建和推送后，
    运行属性为 `debug.stagefright.ccodec=1`；多次 Vorbis 实例均成功创建并到达 EOS，
    AudioTrack 实际交付 52920 frames。primary HAL 随后进入 deep-buffer playback，选择
    `speaker`，AudioFlinger 记录 105 次写入、201600 frames 且无 write error，证明 PCM 已从
    解码器完整下发到扬声器输出路径；最终物理出声仍由现场听感确认。
