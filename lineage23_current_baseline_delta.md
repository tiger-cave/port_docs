# lineage-23.2 当前公共源码基线偏移

日期：2026-08-18

参考：`lineage22_current_baseline_delta.md`

## 1. 范围与结论

本文记录当前 LineageOS 23.2（Android 16）工作树相对 manifest 所选
`m/lineage-23.2` 的已提交偏移。AOSP 项目同样按 manifest 实际 remote-tracking
revision 比较。

- 通用源码共有 34 个偏移项目、148 个基线之上的提交。
- `.repo/manifests` 另有 1 个可发布偏移；合计 35 个项目、149 个提交。
- `hardware/qcom-caf/wlan` 当前 HEAD 与 manifest 指向的 CAF 基线相同，不再计入
  公共偏移；发布镜像分支为 `lineage-23.2-caf`。
- 三个 msm8960 CAF HAL 各有 1 个 Android 16 适配提交，统一发布到
  `lineage-23.2-caf-msm8960`。
- Xiaomi 的 5 个 device/vendor/kernel 仓库相对 22.2 共新增 16 个提交，不计入
  公共基线数字。
- 所有纳入统计的公共项目都已验证 manifest 基线是当前 HEAD 的祖先，behind 均为
  0，工作树均为 clean。
- 主兼容链仍是 Linux 3.4 no-BPF/cgroup v1、旧 IRadio/IOem、legacy Wi-Fi、GLES
  RenderEngine、mapper/HAL1 ABI、legacy FunctionFS、Audio HAL 4.0、memfd/jemalloc。
  Android 16 新增了旧 epoll ABI、PASN、Wi-Fi callback 布局、vendor camera
  依赖以及 APEX/loop/dm-verity 适配。
- 本文只发布可复现源码。`.repo/manifests@e982f03` 的 TUNA mirror 修改仅供本机
  同步，未推送到 `tiger-cave/android`。

## 2. 当前公共基线快照

| 项目 | manifest 基线 | 当前/发布 HEAD | 提交数 |
|---|---|---|---:|
| `android`（`.repo/manifests`） | `d38d2e178902` | `9595b22183c8` | 1 |
| `art` | `49231e3e8172` | `4f33875b330c` | 1 |
| `bionic` | `7ad2441de12b` | `303ed7fbbe69` | 4 |
| `build/make` | `5a841be38fec` | `285fa1bf18fe` | 2 |
| `build/soong` | `4035bec90f84` | `e9d0b0f562e8` | 3 |
| `device/lineage/sepolicy` | `c6e972cf4ff9` | `12f08d71bf81` | 4 |
| `external/XMP-Toolkit-SDK` | `781304b86eb0` | `ed13fdf9c47e` | 1 |
| `external/google-highway` | `12e2564313ea` | `d3a79a73f687` | 1 |
| `external/jemalloc_new` | `11f15ace0f07` | `00d197c6bb93` | 3 |
| `external/perfetto` | `76670ac6b81e` | `f91fc3a571d5` | 1 |
| `external/skia` | `fbf9a204b038` | `21b33aaaae72` | 1 |
| `external/wpa_supplicant_8` | `8a9d0a55a61b` | `97764a8f5d97` | 1 |
| `frameworks/av` | `d92cfd6a2925` | `b4cc258f1a40` | 11 |
| `frameworks/base` | `aaa4284f7e06` | `eef22b2f787b` | 4 |
| `frameworks/native` | `9a9d8be6865c` | `08648e4e2365` | 17 |
| `frameworks/opt/net/wifi` | `75628ce8a477` | `6475f6c5cd3e` | 6 |
| `frameworks/opt/telephony` | `21e2e9fc3cf0` | `163e63be8bab` | 16 |
| `hardware/interfaces` | `941911355a5d` | `25e29f6c4769` | 3 |
| `hardware/lineage/interfaces` | `805d25348106` | `83053af0f0b1` | 10 |
| `hardware/ril` | `a0edf6d13aa4` | `e41e6f27289b` | 5 |
| `packages/modules/Bluetooth` | `b5d4b73e1122` | `00d0a11a9c02` | 2 |
| `packages/modules/Connectivity` | `c9f3e7795256` | `c71966bc3ea3` | 18 |
| `packages/modules/DnsResolver` | `629913158f33` | `8e33523dbc06` | 1 |
| `packages/modules/NetworkStack` | `de58d785e65b` | `a30060343334` | 7 |
| `packages/modules/Wifi` | `2bc63c284ecc` | `03e074a2371d` | 1 |
| `packages/modules/adb` | `262cc9ada912` | `c03b5287cfd7` | 3 |
| `packages/services/Telephony` | `95e95093d0e9` | `5fe5027ea5d2` | 2 |
| `system/bpf` | `6c5f4f865220` | `e5a472b6a13f` | 1 |
| `system/core` | `e99d3d82bd3d` | `c7a6236caf4b` | 3 |
| `system/libhidl` | `1a379e576043` | `d0dd9f22e512` | 1 |
| `system/libhwbinder` | `d5dafb7ed768` | `fa09c9bdeb5c` | 1 |
| `system/netd` | `796eaca5ab9d` | `79c1fa5fea55` | 3 |
| `system/sepolicy` | `885cc500f607` | `14a67f1417d7` | 3 |
| `vendor/lineage` | `40bf2561c068` | `e9732b609700` | 7 |
| `vendor/qcom/opensource/power` | `4914c6f68893` | `68995ffc5513` | 1 |
| **合计** | | | **149** |

完整提交清单可在工作树中复核：

```sh
repo forall -c '
  base=refs/remotes/m/lineage-23.2
  git rev-parse --verify "$base" >/dev/null 2>&1 || exit 0
  git merge-base --is-ancestor "$base" HEAD || exit 0
  git log --reverse --oneline "$base..HEAD"
'
```

## 3. Manifest、目录结构与可复现性

### `android` / `.repo/manifests`（1 个发布提交）

- `9595b22`：为 `hardware/qcom-caf/msm8960/Android.mk` 增加 QCOM CAF pickup
  `linkfile`。
- `e982f03`：把平台同步地址改为本机使用的 TUNA mirror；该提交不影响产品源码，
  不发布。

Android 16 工作树中的 msm8960 HAL 结构仍为：

```text
hardware/qcom-caf/msm8960/Android.mk -> ../common/os_pickup.mk
hardware/qcom-caf/msm8960/audio/     独立 Git 仓库
hardware/qcom-caf/msm8960/display/   独立 Git 仓库
hardware/qcom-caf/msm8960/media/     独立 Git 仓库
```

`hardware/qcom-caf/msm8960` 顶层不是 Git 仓库；audio/display/media 必须分别发布。
`.repo/local_manifests` 当前为空，正式 manifest 仍未声明 Xiaomi device/vendor/kernel
及三个 msm8960 CAF HAL，仅执行 `repo sync` 还不能从零还原完整 aries 工作树。

## 4. 运行库、allocator、memfd 与构建工具

### `art`、`bionic`、`external/perfetto` 与 jemalloc

- `art@4f33875`、`external/perfetto@f91fc3a`：设备声明 memfd backport 后允许
  Linux 3.4 绕过 `memfd_create()` 的版本门槛。
- `bionic` 4 个提交恢复逐进程 target SDK override、pre-P pthread mutex、jemalloc
  allocator，并保留 Android 15/16 linker 日志适配。
- `external/jemalloc_new` 3 个提交固定内存 overcommit、禁用 Android 不使用的配置
  解析并移除 Linux 3.4 不适用的 THP 路径。

### 构建系统

- `build/make`：关闭 compressed APEX，并把 legacy RIL MNC 格式开关导出给 Soong。
- `build/soong`：恢复 `makefile_goal`、允许 host `xz`，并使用
  `OutputFilesProvider` 选择 legacy Make 产物。

## 5. Camera、Audio 与 Media

### Android 16 vendor camera 依赖

- `external/XMP-Toolkit-SDK@ed13fdf`：向 vendor 暴露 DNG/XMP 依赖。
- `external/google-highway@d3a79a73`：向 vendor 暴露 `libhwy`。
- `external/skia@21b33aaa`：向 vendor 暴露 `skcms`。

这些是 Android 16 上继续编译设备侧 legacy camera HAL 的新增公共依赖适配。

### `frameworks/av`（11）

保留 codec 创建失败安全退出、legacy QCOM OMX dataspace、空 vendor parameter、
buffer 生命周期、CAF 通话 SCO 回退、旧 adaptive playback、自定义
`CameraParameters` 注入点以及 HIDL Audio HAL 4.0 client。相对 22.2 没有扩大
CameraService fork。

## 6. cgroup v1、no-BPF 与旧网络 ABI

### framework 与进程组

- `frameworks/base` 继续容忍旧内核 cgroup 创建失败、无 qtaguid 的服务顺序，并
  恢复 IRadio `< 1.4` 与 legacy IWLAN 引用。
- `system/core` 恢复 cgroup v1 freezer、允许无 cgroup v2 启动，并恢复
  Qualcomm/Xiaomi camera feature extensions。

### `packages/modules/Connectivity`（18）

Android 15 已有的 no-BPF 安全失败、legacy traffic indicator、禁用 mDNS netlink
monitor、DnsResolver/CLAT 回退、NetdUpdatable 非致命初始化、无效 BpfMap 防护、UID
permission map 回退和 xt_qtaguid 统计全部保留。Android 16 新增：

- `0f5b1bd99e`：legacy BPF fallback 使用 traffic permission。
- `c71966bc3e`：内核没有 BPF ID API 时返回兼容结果，修复 Wi-Fi 建链后
  `system_server` 反复重启。

其他 no-BPF 配套保持在 `packages/modules/{DnsResolver,NetworkStack}`、
`system/{bpf,netd}`；NetworkStack 继续为 Linux `< 4.4` 关闭不兼容 TCP info
解析并恢复旧 blocked-UID 行为。

## 7. SurfaceFlinger、RenderEngine、Mapper 与 Binder

### `frameworks/native`（17）

Android 15 的 legacy HWC resource lifetime、backpressure 开关、streaming flicker、
GPU service 禁用、GLES RenderEngine 恢复和 Binder threadpool 非致命缩容全部保留。
Android 16 新增：

- `2cde6153fc`：把恢复的 GLES backend 适配到 Android 16 RenderEngine 接口。
- `08648e4e23`：新 epoll 调用在 Linux 3.4 不可用时回退到 `epoll_wait`，避免
  BLASTBufferQueue/SurfaceFlinger 路径异常。

### 配套 ABI

- `hardware/interfaces` 在 legacy Wi-Fi HAL 结构末尾追加当前 callback，既保持旧
  vendor ABI，又满足 Android 16 framework 访问布局。
- `system/libhidl` 恢复旧服务构造映射；`system/libhwbinder` 继续容忍 binder
  threadpool 无法缩小。

## 8. Telephony、旧 Radio 与 RIL

- `frameworks/opt/telephony` 16 个提交恢复 IRadio `< 1.4`、旧 HAL version、legacy
  IWLAN、IOem/OEM hook、旧 modem data/SPN/signal/baseband/CardStatus/SMSC 兼容，
  并补回 Android 16 HIDL radio command plumbing。
- `hardware/ril` 在既有 RIL v6/v8/v9 和 IOem 恢复之上，增加 release 构建未使用
  返回值告警处理。
- `packages/services/Telephony` 除恢复 IRadio 引用外，更新 FakeRil 以匹配当前
  `CommandsInterface`。
- 设备侧继续通过 `rild` LD_PRELOAD shim 补齐旧 blob ABI。

## 9. Wi-Fi、Bluetooth、USB 与 adb

### Legacy Wi-Fi

- `frameworks/opt/net/wifi` 保留 Make-backed qcwcn 选择，并新增 PASN 对 qcwcn
  prebuilt 的显式链接。
- `external/wpa_supplicant_8` whole-archive driver command library，避免旧命令注册
  被链接器删除。
- `hardware/interfaces` 保持 ultra-legacy vendor ABI 并把新 callback 追加到旧布局
  之后；`hardware/lineage/interfaces` 恢复 legacy Wi-Fi HIDL 1.0 和动态接口。
- `packages/modules/Wifi` 恢复 link-layer stats 支持计数器。
- `hardware/qcom-caf/wlan` 已把此前需要的修复吸收到 23.2 CAF 基线，本工作树无
  额外提交，镜像分支为 `lineage-23.2-caf`。

### Bluetooth、USB 与 adb

- Bluetooth 容忍 malformed vendor capability response 和实时调度优先级获取失败。
- `packages/modules/adb` 恢复 legacy FunctionFS 和设备侧 USB transport。
- `hardware/lineage/interfaces` 的 USB basic HAL 继续覆盖 AOSP/QTI 实现。

## 10. SELinux 与设备能力开关

- `device/lineage/sepolicy` 4 个 revert 恢复 ultra-legacy QCOM、旧 GNSS/Wi-Fi label
  和 camera HAL1 policy。
- `system/sepolicy` 保留 storaged disk stat 与 Bluetooth vendor capabilities
  sysprop，并新增 `14a67f1` 将 disk stat type 同步到 202504 API。
- `vendor/lineage` 恢复 SDK override、post-render cleanup、memfd、QCOM BSP legacy、
  自定义 camera parameter 等设备开关，并支持额外 Clang flag 与 host `xz`。
- `vendor/qcom/opensource/power@68995ff` 恢复 ultra-legacy platform 列表。

## 11. 兼容链依赖关系

```text
Linux 3.4 no-BPF / old epoll ABI
  -> system/{bpf,netd,core}
  -> packages/modules/{Connectivity,DnsResolver,NetworkStack}
  -> frameworks/{base,native}

Legacy QCOM Wi-Fi
  -> build/soong makefile_goal + OutputFilesProvider
  -> frameworks/opt/net/wifi + external/wpa_supplicant_8
  -> hardware/{interfaces,lineage/interfaces,qcom-caf/wlan}

Legacy RIL
  -> build/make Soong config export
  -> frameworks/{base,opt/telephony}
  -> hardware/ril + packages/services/Telephony
  -> device rild LD_PRELOAD shim

Legacy graphics/media/camera
  -> frameworks/native GLES RenderEngine + legacy mapper
  -> frameworks/av Audio 4.0 + HAL1 extension points
  -> external/{XMP-Toolkit-SDK,google-highway,skia} vendor exports
  -> msm8960 display/audio/media + device HAL3-on-HAL1 adapter
```

## 12. 相对 lineage-22.2 文档的主要变化

- 公共源码从 32 个项目、140 个提交变为 34 个项目、148 个提交；加 manifest 后
  从 33 项、141 提交变为 35 项、149 提交。
- `hardware/qcom-caf/wlan` 不再有本地偏移；23.2 CAF 上游已经包含所需修复。
- 新增 `external/{XMP-Toolkit-SDK,google-highway,skia}` 三个 vendor camera 依赖项目。
- `frameworks/native` 从 15 增至 17 个提交，新增 Android 16 GLES backend 和旧
  epoll fallback。
- `frameworks/opt/net/wifi`、`hardware/interfaces`、`hardware/ril`、
  `packages/services/Telephony`、`system/sepolicy` 各新增 1 个 Android 16 适配提交。
- `packages/modules/Connectivity` 从 16 增至 18 个提交，补齐 traffic permission
  fallback 和缺失 BPF ID API；这是 Wi-Fi 连接后不再软重启的关键公共修复。
- `vendor/qcom/opensource/power` 从 2 个偏移缩为 1 个；Android 16 当前公共树只需
  恢复 ultra-legacy platform 列表。
- 内核从单一 netlink backport 扩展到 MADV_WIPEONFORK、SELinux netlink extended
  permission、APEX dm-verity 和 loop block-size 支持。

## 13. Xiaomi、内核与 msm8960 CAF 项目

### 当前分支快照

| 项目 | 22.2 基线 | 当前 HEAD | 新增提交 | 发布分支 |
|---|---|---|---:|---|
| `device/xiaomi/aries` | `9b2e5d1e56ee` | `2e671b9ba80b` | 4 | `lineage-23.2` |
| `device/xiaomi/msm8960-common` | `59779e32e092` | `4e6eabcc417a` | 7 | `lineage-23.2` |
| `vendor/xiaomi/aries` | `2c203538fdf1` | `2c203538fdf1` | 0 | `lineage-23.2` |
| `vendor/xiaomi/msm8960-common` | `fd2d09d62431` | `fd2d09d62431` | 0 | `lineage-23.2` |
| `kernel/xiaomi/aries` | `df1f6d2e166b` | `6fc03756018d` | 5 | `lineage-23.2` |
| `msm8960/audio` | `31a38acf7b6e` | `878d9c1b086f` | 1 | `lineage-23.2-caf-msm8960` |
| `msm8960/display` | `f0f3d37ce53a` | `5dd3b68bbc52` | 1 | `lineage-23.2-caf-msm8960` |
| `msm8960/media` | `5714a78c00c5` | `06fdfcae7a10` | 1 | `lineage-23.2-caf-msm8960` |

### 设备侧分类

- aries：touch HAL 迁移到 AIDL；audio amplifier 使用生成内核头；bring-up 临时打开
  adb root；preinstalled APEX 改用 Linux 3.4 可工作的 ext4 payload。
- msm8960-common：删除已移除 device matrix 路径；使用 legacy AIDL vibrator；适配
  camera 当前生成头；VINTF 移至 FCM 6；稳定生成 Bluetooth 地址；恢复 RIL/media
  vendor shim 并补齐 `libutils` 链接。
- kernel：增加 `olddefconfig` 兼容目标；完整回移 `MADV_WIPEONFORK`；容忍 SELinux
  netlink extended permissions；为 APEX 打开 dm-verity，并支持 loop block-size。
- CAF audio/display/media：分别适配 Android 16 legacy module、限制 HWC extension
  定义作用域、适配旧 VIDC tests。

## 14. GitHub 发布映射

- Xiaomi device/vendor/kernel：`xiaomi-classic-dev/android_{device,vendor,kernel}_*`，
  分支 `lineage-23.2`。
- 通用公共基线：`tiger-cave/android_*`，分支 `lineage-23.2`。
- Skia、frameworks/base 保持为对应 LineageOS 仓库的 GitHub fork；所有
  发布均使用普通新建或 fast-forward push，没有 force push。
- QCOM WLAN：`tiger-cave/android_hardware_qcom_wlan:lineage-23.2-caf`。
- msm8960 audio/display/media：`tiger-cave/android_hardware_qcom_{audio,display,media}`，
  分支 `lineage-23.2-caf-msm8960`。
- manifest：`tiger-cave/android:lineage-23.2`，HEAD 为 `9595b22`。
- 本文：`tiger-cave/port_docs:lineage-23.2`。

所有本地临时分支名 `lineage-23.2-msm8960-port` 均已改为上述正式名称；远端未创建
该临时分支。

## 15. 验证边界

- 已验证 34 个公共项目远端分支 SHA 与本地 HEAD 完全一致；manifest、三个 CAF
  HAL 及 Xiaomi 5 个仓库也分别核对发布分支。
- 完整 `mka bacon` 已生成并发布
  `lineage-23.2-20260818-UNOFFICIAL-aries.zip`；ZIP 完整性检查通过。
- 实机已进入系统，并分别验证 Wi-Fi 建链、baseband/rild、Bluetooth 和相机录像。
  新 recovery 内核已解决 Android 16 updater 使用
  `MADV_WIPEONFORK` 时在旧内核上 abort 的问题。
- 这些结果不等同于长期稳定性、所有运营商网络、休眠/唤醒和全部 camera mode 已
  完整覆盖；后续问题应继续保留 last_kmsg、完整 logcat 和对应源码 SHA。
