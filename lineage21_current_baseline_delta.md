# lineage-21.0 当前公共源码基线偏移

日期：2026-08-12

参考：`/home/guaiyihu/Android/lineage-20.0/docs/lineage20_current_baseline_delta.md`

## 1. 范围与结论

本文记录当前 LineageOS 21.0 工作树相对 manifest 所选原始
`m/lineage-21.0` 基线的已提交偏移。`hardware/qcom-caf/wlan` 的
`m/lineage-21.0` 按 manifest 实际指向 `lineage-21.0-caf`；AOSP 项目按 manifest
实际指向 `android-14.0.0_r67`。

- 公共源码共有 33 个偏移项目、151 个基线之上的提交。
- `.repo/manifests` 另有 2 个提交；合计 34 个项目、153 个提交。
- 表中所有基线均已用 `git merge-base --is-ancestor` 验证为当前 HEAD 的祖先。
- 所有原先处于 detached HEAD、但带有本地提交的项目，均已建立本地
  `lineage-21.0` 分支；CAF HAL 使用各自 `lineage-21.0-caf-msm8960` 分支。
- 当前公共源码的主要兼容链是：Linux 3.4 no-BPF/cgroup v1、旧 IRadio/IOem、
  legacy Wi-Fi HIDL/Make、GLES RenderEngine、mapper/HAL1 ABI、legacy FunctionFS、
  Audio HAL 4.0、memfd/jemalloc。
- 当前没有恢复 Android 13 的整套 CameraService/HAL1 framework；公共相机改动只提供
  可注入的 `CameraParameters` 库和旧 vendor camera feature 扩展。HAL3-on-HAL1 适配
  位于 Xiaomi 设备仓库。
- `frameworks/base` 的 HWUI 仍为 Android 14 实现；旧图形兼容主要位于
  `frameworks/native` 的 SurfaceFlinger/GLES RenderEngine。
- 强制 ADB debug 的 ramdisk 属性、`force_debuggable` 文件及
  `androidboot.verifiedbootstate=orange` 已从设备树清理，没有进入提交。
- 本文的公共源码提交数不包含 `device/xiaomi`、`vendor/xiaomi`、
  `kernel/xiaomi/aries` 和三个 msm8960 CAF HAL；这些仓库没有可按同一口径比较的
  LineageOS 21.0 manifest 基线，见第 13 节。

## 2. 当前公共基线快照

| 项目 | manifest 基线 | 当前 HEAD | 提交数 |
|---|---|---|---:|
| `android`（`.repo/manifests`） | `lineage-21.0@2ea653781584` | `f3713ad759d9` | 2 |
| `art` | `72ebd02eb8f4` | `36b8491efe9c` | 1 |
| `bionic` | `c9fb1e8640d3` | `777c413e8f5b` | 4 |
| `build/make` | `bc95152efc6a` | `73b07953e466` | 1 |
| `build/soong` | `7e2be266cfde` | `d68211d6055c` | 2 |
| `device/lineage/sepolicy` | `126b2bdd0f6f` | `463189fdf6f5` | 4 |
| `external/jemalloc_new` | `dac18e6c96fc` | `20155798db3f` | 3 |
| `external/perfetto` | `0bd9fb278316` | `4c13afb8565c` | 1 |
| `external/wpa_supplicant_8` | `43981d45ca03` | `ba4606cde541` | 1 |
| `frameworks/av` | `d3075fbfd3aa` | `0abf26c823d8` | 12 |
| `frameworks/base` | `83ba19abfe42` | `8c73bc8dba9a` | 11 |
| `frameworks/native` | `bb156c091b21` | `7e0eb235e335` | 17 |
| `frameworks/opt/net/wifi` | `87c1ab0aab15` | `02b33a5a0332` | 6 |
| `frameworks/opt/telephony` | `0983bbab8d91` | `807fd6075a8b` | 15 |
| `hardware/interfaces` | `727cbe0377d3` | `45aae2dd4b27` | 1 |
| `hardware/libhardware_legacy` | `36301dd01d80` | `923561bccb38` | 2 |
| `hardware/lineage/interfaces` | `239c3734f184` | `54d472d97f7b` | 10 |
| `hardware/qcom-caf/wlan` | `e5d5b06280de` | `1ee6fd2e296d` | 2 |
| `hardware/ril` | `e1d539d38fec` | `a51c0bf55fa5` | 5 |
| `packages/modules/Bluetooth` | `d6a96de844c7` | `c84e5d96495e` | 2 |
| `packages/modules/Connectivity` | `965d387f90f2` | `70390e1d4b7c` | 15 |
| `packages/modules/DnsResolver` | `83174697316d` | `4e953b71b25d` | 1 |
| `packages/modules/NetworkStack` | `c0398ef0a198` | `a2f6b9f7a1f2` | 9 |
| `packages/modules/Wifi` | `6f6ab02c5779` | `2e65c2c540b3` | 1 |
| `packages/modules/adb` | `b10ce8e4edce` | `398a3b3915b7` | 3 |
| `packages/services/Telephony` | `39bf819da6d7` | `6004b5915e37` | 1 |
| `system/bpf` | `d5e515c0085b` | `6f2ee682bfa0` | 2 |
| `system/core` | `ec299bf6da55` | `f65a932b15fe` | 3 |
| `system/libhidl` | `0ca22f22769e` | `2ba6ca8ba1ac` | 2 |
| `system/libhwbinder` | `71d3481602ed` | `72a6633115da` | 1 |
| `system/netd` | `dbc81b7c46cc` | `d69afbb58822` | 3 |
| `system/sepolicy` | `83bf38d56eac` | `7feeb5de97b1` | 2 |
| `vendor/lineage` | `85fbbf9a6601` | `beb8a2783628` | 7 |
| `vendor/qcom/opensource/power` | `6dce78ab54b4` | `aa2a60f08a2c` | 1 |
| **合计** | | | **153** |

## 3. Manifest 与可复现性

### `android` / `.repo/manifests`（2）

| 提交 | 作用 |
|---|---|
| `ca0e35d` | 为 `hardware/qcom-caf/msm8960/Android.mk` 增加 QCOM CAF pickup link。 |
| `f3713ad` | 将 LineageOS 与 AOSP fetch 地址切到 BFSU mirror，并让默认 remote 使用 `lineage`。 |

当前 `.repo/local_manifests` 为空，manifest 也没有声明以下本地项目：

- `device/xiaomi/{aries,msm8960-common}`；
- `vendor/xiaomi/{aries,msm8960-common}`；
- `kernel/xiaomi/aries`；
- `hardware/qcom-caf/msm8960/{audio,display,media}`。

因此，当前工作树可以继续本地构建，但仅执行 `repo sync` 不能从零重建完整 aries
源码树。发布前需要在目标 GitHub 组织准备好这些仓库的 21.0 分支，并用 local manifest
或正式 manifest 明确声明。

## 4. 运行库、allocator、memfd 与构建工具

### `art`（1）

- `36b8491efe`：设备声明已 backport `memfd_create` 时，允许低版本内核使用 ART memfd。

### `bionic`（4）

- `56a0dd67a`：恢复逐进程 target SDK override。
- `244efbfd7`：恢复 pre-P pthread mutex 兼容行为。
- `2fc422427`：撤销 32 位 scudo-free 独立 libc 变体。
- `777c413e8`：默认 allocator 切换为 jemalloc。

### `external/jemalloc_new`（3）

- `411f3fe3`：固定按内存 overcommit 环境工作。
- `3e98e762`：禁用 Android 不需要的配置字符串解析。
- `20155798`：移除 THP 路径，避免 Linux 3.4 进入未验证逻辑。

### `external/perfetto`（1）

- `4c13afb856`：设备声明 memfd backport 后，允许 Perfetto 在低版本内核使用 memfd。

### `build/make`（1）

- `73b07953e4`：关闭 compressed APEX，适配旧设备分区和启动能力。

### `build/soong`（2）

- `ecb860253`：恢复 `makefile_goal`，供 legacy Make-backed Wi-Fi HAL 选择使用。
- `d68211d60`：允许内核构建任务调用 host `xz`。

## 5. Audio、Media 与公共 Camera 接口

### `frameworks/av`（12）

- `342d6e5f62`：NuPlayer 在 codec 创建失败时安全退出。
- `b34141fc33`：legacy QCOM OMX 下不发送旧 codec 无法处理的 dataspace change。
- `add0fba29e`：ACodec 兼容空 vendor parameter 集合。
- `f034dd8124`：OMX observer 死亡时释放相关 buffer。
- `55ff495bcb`：native window usage 使用完整 64 位值。
- `cac81cdfe3`：修复 Stagefright 锁超时后的 buffer 泄漏。
- `28148f0ad9`：修复 CAF 设备通话蓝牙音频路由。
- `17a4592553`：在三种 SCO 输出设备之间提供 fallback。
- `9a2d82addf`：为 `TARGET_USES_QCOM_BSP_LEGACY` 启用旧 adaptive playback。
- `a6b9eeaaf3`：允许设备提供自定义 `CameraParameters` 库。
- `ac8f688c22`：清理 CameraService API 文件尾部空白，保持生成文件一致。
- `0abf26c823`：恢复 HIDL Audio HAL 4.0 framework client 和版本选择。

当前没有恢复 Audio HAL 2.0。设备侧应继续声明并打包 Audio 4.0 service、effect service
及对应 interface libraries。

### `system/core` 的 Camera 扩展

- `f65a932b1`：恢复旧 Qualcomm/Xiaomi camera feature extensions。

这项与 `frameworks/av` 的自定义 `CameraParameters` 插口配套，但不等同于把 Android 13
CameraService 整体覆盖到 Android 14。

## 6. cgroup v1、no-BPF 与旧网络 ABI

### `frameworks/base`（11）

- `54a4ab7ae21e`、`81ccde3c5c3f`、`75bf4fc6450a`、`82dba54077e1`：
  将 CachedAppOptimizer freezer 恢复为 cgroup v1，同时保留 Android 14 binder freeze API。
- `01f2b12444ff`：恢复 deprecated IRadio `< 1.4` framework 引用。
- `4f91ea49d6c7`、`b493de65a36a`：旧 cgroup 环境下 process group 创建失败不再致命。
- `8273ccbdbe66`：无 qtaguid/BPF 时调整服务启动顺序。
- `16c7fd404d07`：恢复 legacy IWLAN mode。
- `92caca5916af`、`8c73bc8dba9a`：同步生成 API 文件空白，避免 API 检查漂移。

### `packages/modules/Connectivity`（15）

- `6ff2cf9cb0`、`eec7cc2576`、`7c08d901de`、`ea4de27e00`：允许 BPF 程序/map
  初始化失败，并恢复 `/proc/net/xt_qtaguid` 流量统计回退。
- `9a2a3f11a1`：禁用不适合旧内核的 mDNS netlink monitor。
- `64e890fcbd`、`a7d6a1e078`：netbpfload 失败不重启并支持 no-BPF。
- `318e3472ec`：DnsResolver 路径支持 no-BPF。
- `3d46a93e5f`：CLAT coordinator 支持 no-BPF。
- `8a8ebb8f96`、`f5405951d8`、`0778ed7345`：NetdUpdatable 在 eBPF 禁用时跳过初始化。
- `b458be7d1c`、`e9a0833603`、`70390e1d4b`：旧内核下安全使用可能不可用的 BpfMap，
  并消除 `isOk()` 重载歧义。

### `packages/modules/NetworkStack`（9）

- `21155e259`：不强制按 Android T+ 结构解析旧内核 netlink event。
- `d5b9c1c5a`：Linux `< 4.4` 跳过不兼容的 TCP info polling。
- `905e3a023`、`420673479`、`a5a862f24`：恢复旧 doze/data-saver/blocked UID 行为。
- `89be73bc6`、`58f0d3715`、`0ec16beee`、`a2f6b9f7a`：恢复旧 NetworkMonitor、
  TCP capability、dumpsys 与 shell command 兼容结构。

### 其他 no-BPF 组件

- `packages/modules/DnsResolver` `4e953b71`：BPF helper 初始化失败不 abort。
- `system/bpf` `c0b7cca`、`6f2ee68`：提供 no-BPF 构建和启动路径。
- `system/core` `c303ef41b`、`93b048679`：freezer 使用 cgroup v1，并容忍无 cgroup v2。
- `system/netd` `4e7c180d`、`2aa5ec95`、`d69afbb5`：no-BPF、cgroup/BPF 和 FTP
  conntrack helper 失败不再使 netd 退出。

这组补丁必须整体保留。当前 3.4 内核只有部分 BPF backport 和 root-only cgroup2 facade，
不能提供 Android 14 所需的完整 BPF/cgroup v2 层级。

## 7. SurfaceFlinger、RenderEngine 与 Binder

### `frameworks/native`（17）

- `347a3ed25b`、`259a06e93c`：按设备开关禁止清理上一帧/显示资源。
- `6e0f86d1db`：恢复 `debug.sf.disable_backpressure` 支持。
- `c6df473d7d`：视频 colorspace 变化时更新 native display buffer，修复闪烁。
- `f854245342`、`8719ab4778`：旧 no-BPF 内核禁用 GPU service。
- `c1682af2b6`、`f5050ed18a`、`b8d327167e`、`f3cd6ba567`、`dc9126dafb`、
  `bdeb8b4236`、`dbab7a2ec4`、`e9c63e9216`、`fc1ece117a`、`1a31349111`：
  恢复 GLES RenderEngine、threaded texture API 及 Android 14 接口 fixup。
- `7e0eb235e3`：binder threadpool shrink 失败降级为非致命错误。

### Mapper/HIDL/Binder ABI

- `hardware/interfaces` `45aae2dd4b`：恢复旧 mapper/GraphicBuffer import 兼容路径。
- `system/libhidl` `0d55452`：恢复 binderized HAL constructor map。
- `system/libhidl` `2ba6ca8`：允许 HAL1 与当前 framework manifest ABI 共存。
- `system/libhwbinder` `72a6633`：binder threadpool 已启动后无法缩减时不崩溃。

## 8. Telephony、旧 Radio 与 RIL

### `frameworks/opt/telephony`（15）

- `f5fe65f97e`：避免无效 subId 构造 subscription URI。
- `5b96f21cb1`：修复旧 modem data detach 未通知 framework。
- `1a4d45732b`：SPN 必须显示时忽略 PLMN bit。
- `af1e1dd053`、`bdd2fbf82d`：恢复 Telephony `IOem` 与 OEM hook 接口。
- `561ca62cba`、`64edc7b278`：恢复 deprecated IRadio `< 1.4` HAL 版本。
- `30dc844633`：恢复 2G signal strength 修正。
- `e7a1897dac`：避免过长 baseband 属性阻止 telephony 启动。
- `cfcbe91bac`：旧 RIL 使用正确的 preferred network type 参数。
- `9fbbf44b34`：兼容 IRadio 1.0/1.1 CardStatus。
- `b87c08e0bf`：无法打印 IccId 时不让 UiccSlot 日志失败。
- `d093fb3742`：恢复 IWLAN legacy mode。
- `156a787717`：读取 SMSC 时容忍无效值。
- `807fd6075a`：去重恢复后的 OEM hook 接口。

### 配套项目

- `packages/services/Telephony` `6004b5915`：恢复 deprecated IRadio `< 1.4` 引用。
- `hardware/ril` `ab366de`：校验 RIL command id 数组边界。
- `hardware/ril` `7b6b2bf`：修复旧 modem 手动选网。
- `hardware/ril` `ca7020c`：恢复 RIL v6、v8、v9 兼容层。
- `hardware/ril` `0031088`：修正恢复 IOem 后的 Make 续行。
- `hardware/ril` `a51c0bf`：恢复 libril/rild 的 `IOem` 服务。

## 9. Wi-Fi、Bluetooth、USB 与 adb

### Legacy Wi-Fi 构建链

- `frameworks/opt/net/wifi` `dfd77348c`、`b312c5aae`、`ab3b135c3`、`29d87590a`、
  `b120b39bc`：恢复 Make-backed `libwifi-hal-qcom` 选择链。
- `frameworks/opt/net/wifi` `02b33a5a0`：明确选择 qcwcn Make prebuilt。
- `hardware/libhardware_legacy` `86180b5`、`923561b`：撤销旧 HAL 不支持的 TWT 和
  802.11az 接口扩展。
- `external/wpa_supplicant_8` `ba4606cd`：以 whole-archive 链接 driver command
  fallback 库，避免注册符号被裁掉。
- `hardware/qcom-caf/wlan` `a64354b`：修正 `u64` TSF 格式输出。
- `hardware/qcom-caf/wlan` `1ee6fd2`：恢复旧 qcwcn 所需的 TSF command/attributes。
- `packages/modules/Wifi` `2e65c2c540`：恢复 link-layer stats 失败计数与回退。

### `hardware/lineage/interfaces`（10）

- `73fb7ec`：恢复被 Android 14 删除的 legacy Wi-Fi HIDL HAL。
- `f1e4cef`、`338872d`、`aa414da`、`a2f7552`、`b103348`：适配 Android T/U
  编译、channel width、`NAN` 宏和旧头文件。
- `2c172e0`、`f50d199`：撤销与 ultra-legacy HAL 不兼容的动态接口/HIDL 1.6 变更。
- `54d472d`：在最终 1.0-legacy 树恢复动态 STA/SAP interface 支持。
- `51d3d38`：basic USB HAL override AOSP/QTI 同名 service。

### Bluetooth 与 adb

- `packages/modules/Bluetooth` `7d2d346d18`：容忍 malformed vendor capability response。
- `packages/modules/Bluetooth` `c84e5d9649`：无法获取实时调度优先级时继续初始化。
- `packages/modules/adb` `520361e9`：恢复 legacy FunctionFS。
- `packages/modules/adb` `a8cd9c61`：完成 Android 14 legacy FunctionFS 条件适配。
- `packages/modules/adb` `398a3b39`：设备侧 USB transport 不再错误进入 detached 状态，
  修复开机后 adb offline/挂起。

## 10. SELinux 与设备能力开关

### `device/lineage/sepolicy`（4）

- `a20ac96`：恢复 ultra-legacy Qualcomm 平台选择。
- `79a12ce`：恢复旧 sepolicy 公共结构。
- `43b8876`：恢复 legacy GNSS/Wi-Fi HAL labels。
- `463189f`：恢复 legacy camera HAL1 policy。

### `system/sepolicy`（2）

- `19a2df76e`：允许 storaged 读取 `/sys/block/mmcblk0/stat`，同步冻结策略快照。
- `7feeb5de9`：补齐 Bluetooth LE vendor capability property context。

### `vendor/lineage`（7）

- `c3672711`：恢复 `TARGET_PROCESS_SDK_VERSION_OVERRIDE`。
- `4c7ad94d`：恢复 `TARGET_DISABLE_POSTRENDER_CLEANUP`。
- `ed5e0bc2`：恢复 `TARGET_HAS_MEMFD_BACKPORT`。
- `a6084b44`：恢复 `TARGET_USES_QCOM_BSP_LEGACY`。
- `c8849954`：Clang 内核构建支持额外 make flags。
- `4e975fcf`：恢复 `TARGET_SPECIFIC_CAMERA_PARAMETER_LIBRARY`。
- `beb8a278`：内核构建任务使用 host `xz`。

### `vendor/qcom/opensource/power`（1）

- `aa2a60f`：恢复 msm8960 等 ultra-legacy 平台的 QTI Power HAL 选择。

## 11. 当前依赖关系

- memfd：`vendor/lineage` + `art` + `external/perfetto` + 内核 syscall backport。
- allocator：`bionic` + `external/jemalloc_new`，必须作为一组理解。
- no-BPF/cgroup v1：`frameworks/base` + `frameworks/native` + Connectivity +
  NetworkStack + DnsResolver + `system/{bpf,core,netd}`。
- legacy Radio/IOem：`frameworks/base` + `frameworks/opt/telephony` +
  `packages/services/Telephony` + `hardware/ril`。
- legacy Wi-Fi：`build/soong` + `frameworks/opt/net/wifi` +
  `hardware/libhardware_legacy` + `hardware/lineage/interfaces` + qcom WLAN +
  wpa_supplicant + Wifi module。
- legacy graphics：`frameworks/native` + mapper/HIDL 兼容 + msm8960 display HAL。
- legacy USB/adb：basic USB HAL + legacy FunctionFS + 内核 gadget FunctionFS 修复。
- Audio 4.0：`frameworks/av` + msm8960 audio HAL + 设备 VINTF/product 配置。
- HAL3-on-HAL1 camera：设备 adapter + 自定义 `CameraParameters` + camera feature
  extensions + vendor camera blob patch + MSM camera kernel driver。

## 12. 与 LineageOS 20 精简基线相比的主要变化

- Android 14 把更多功能拆进 Mainline module；Connectivity、NetworkStack、DnsResolver
  的 no-BPF 兼容面明显扩大。
- Android 14 删除了大量 ultra-legacy 能力，必须额外恢复 IRadio `< 1.4`、legacy Wi-Fi
  HIDL/Make、GLES RenderEngine、mapper/HAL1 ABI；这些并不在 LineageOS 20 的 75 项
  delta 中。
- `frameworks/libs/net` 已不存在，其 BpfMap 兼容改落 Connectivity。
- 当前恢复 Audio HAL 4.0 framework client，而不是 LineageOS 20 文档中明确排除的
  Audio HAL 2.0。
- 当前 `frameworks/native` 偏移从 20.0 的 7 项增至 17 项，核心原因是 Android 14
  删除 GLES RenderEngine 与 gpuservice/no-BPF 兼容。
- 当前公共基线偏移为 153 项；LineageOS 20 文档统计为 75 项。增加部分主要来自
  Android 14 删除的前置能力，而不是单纯重复 Android 13 补丁。

## 13. Xiaomi、内核与 msm8960 CAF 项目

下列项目不计入第 2 节的公共基线总数，因为当前 manifest 没有声明它们，也没有统一的
LineageOS 21.0 上游基线可比较。

| 项目 | 当前分支 | 当前 HEAD |
|---|---|---|
| `device/xiaomi/aries` | `lineage-21.0` | `2cefd1fba210` |
| `device/xiaomi/msm8960-common` | `lineage-21.0` | `aaa47445b4c2` |
| `vendor/xiaomi/aries` | `lineage-21.0` | `2c203538fdf1` |
| `vendor/xiaomi/msm8960-common` | `lineage-21.0` | `d065201ea30b` |
| `kernel/xiaomi/aries` | `lineage-21.0` | `3928aabf8920` |
| `hardware/qcom-caf/msm8960/audio` | `lineage-21.0-caf-msm8960` | `5f78e51c79ee` |
| `hardware/qcom-caf/msm8960/display` | `lineage-21.0-caf-msm8960` | `26e087efeafb` |
| `hardware/qcom-caf/msm8960/media` | `lineage-21.0-caf-msm8960` | `5714a78c00c5` |

### 本轮新增设备侧提交

`device/xiaomi/msm8960-common`：

- `d02f68eb`：HAL3-on-HAL1 adapter 复制并解耦 recording callback buffer，及时归还
  HAL1 frame，避免串行 callback/request deadlock，使录像持续流畅。
- `aaa47445`：明确使用 Adreno EGL，并启用当前已验证的 Codec2/OMX 兼容路径。

`hardware/qcom-caf/msm8960/media`：

- `51efd110d9`：编码器先停止并 join async worker，再释放 device handle，修复
  `media.codec` use-after-free/race。
- `5714a78c00`：校验 proxy input buffer index 下界，避免 `-1` 被误当成有效数组索引。

`kernel/xiaomi/aries`：

- `9329fd5f7067`：启用 `IKCONFIG`/`IKCONFIG_PROC`。
- `246dea9178e6`：为 ARM 注册最小 `renameat2` syscall；`flags == 0` 复用 `renameat`，
  其他 flag 明确返回 `-EINVAL`。
- `23483e1482bd`：先释放 vb2/ION buffer，再销毁 camera mctl session，修复关闭/重启时
  `msm_vb2_ops_buf_cleanup()` 空指针 panic。
- `3928aabf8920`：系统重启时由 EHCI shutdown 停住 HSIC，跳过可能阻塞在 RmNET
  unregister 的完整 platform remove；运行时 modem SSR 仍走完整 disconnect。

### 其他设备侧现状

- `device/xiaomi/aries` 已适配 Android 14 product、分区、init、SELinux 和音频头依赖。
- `device/xiaomi/msm8960-common` 已适配 Android 14 VINTF、legacy camera、bdaddr、GPS、
  sensors 和 HAL 头依赖，并包含 HAL3-on-HAL1 adapter。
- `vendor/xiaomi/msm8960-common` 包含旧 camera blob patch、mako camera blobs、
  qminvapi ELF 检查例外及其他必要 proprietary blobs。
- msm8960 audio/display/media CAF HAL 均已建立 21.0 专用分支并完成 Android U 编译适配。

## 14. 当前验证、限制与后续重点

- `m bootimage` 已成功生成 `out/target/product/aries/boot.img`；本轮内核修复进入
  `vmlinux`/`zImage`，构建完成时间为 2026-08-12。
- 当时产出的 `boot.img` SHA-256 为
  `de3ead238f518471b70deb5ded793cbb50cc097705ab619e4299f6eda91052bd`。
- 编码器/HAL3-on-HAL1 修复热推送后，录像已完成多轮短测和约 24 秒持续测试，输出约
  595 帧、约 24.9 fps；没有再次出现 frame starvation 或 `media.codec` 崩溃。
- 新的 camera mctl panic 和 HSIC reboot 修复已编译，但尚未刷入做最终运行时验证；刷入后
  应分别测试“录像后关闭相机”和多轮 `adb reboot`。
- Audio HAL 4.0 仍需完整覆盖扬声器、听筒、录音、耳机、通话和 Bluetooth SCO。
- 当前 ADB 采用正常 userdebug 属性；只保留 transport/FunctionFS 修复，不再通过 ramdisk
  强制 `ro.secure=0`、`ro.adb.secure=0` 或 `ro.force.debuggable=1`。
- 设备当前 USB 供电时不自动熄屏曾由
  `settings global stay_on_while_plugged_in=15` 引起，与内核显示驱动无关。
- 发布前最高优先级是补齐可复现 manifest、推送各 21.0 分支、全量 `mka bacon`，再进行
  相机、音频、Wi-Fi、移动数据、蓝牙、休眠唤醒和多轮重启回归。

## 15. 相关审计记录

- `docs/lineage21_baseline_port_conflicts.md`：精简基线重放和 UL 补充迁移冲突。
- `docs/lineage21_lineageos_ul_gap_analysis.md`：LineageOS-UL 对照、差异和实施结果。
- `docs/lineage21_port_conflicts.md`：早期完整补丁移植冲突记录。

