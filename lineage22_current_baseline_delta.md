# lineage-22.2 当前公共源码基线偏移

日期：2026-08-14

参考：`/home/guaiyihu/Android/lineage-21.0/docs/lineage21_current_baseline_delta.md`

## 1. 范围与结论

本文记录当前 LineageOS 22.2（Android 15）工作树相对 manifest 所选
`m/lineage-22.2` 的已提交偏移。AOSP 项目按 manifest 实际 revision 比较；
`hardware/qcom-caf/wlan` 的 manifest 基线实际来自 LineageOS
`lineage-22.2-caf`。

- 通用源码共有 32 个偏移项目、140 个基线之上的提交。
- `.repo/manifests` 另有 1 个已提交偏移；合计 33 个项目、141 个提交。
- 三个 msm8960 CAF HAL 使用独立的 `lineage-22.2-caf-msm8960` 分支：audio 和
  display 各新增 1 个 Android 15 适配提交，media 代码与 21.0 分支相同。
- Xiaomi 的 5 个 device/vendor/kernel 仓库另有 14 个 21.0 分支之上的提交，
  不计入上述公共基线数字。
- 所有通用项目的 manifest 基线均已验证为当前 HEAD 的祖先，behind 均为 0。
- 主兼容链仍是 Linux 3.4 no-BPF/cgroup v1、旧 IRadio/IOem、legacy Wi-Fi
  HIDL/Make、GLES RenderEngine、mapper/HAL1 ABI、legacy FunctionFS、Audio HAL
  4.0、memfd/jemalloc；Android 15 又增加了 BpfMap 空对象、Soong provider、
  vendor linker namespace、AIDL power hint 和 netlink `IFA_FLAGS` 适配。
- 本文只记录已提交的源码。`.repo/manifests/default.xml` 中用于本机同步的
  TUNA mirror 修改未提交，也不发布到 GitHub。

## 2. 当前公共基线快照

| 项目 | manifest 基线 | 当前 HEAD | 提交数 |
|---|---|---|---:|
| `android`（`.repo/manifests`） | `14bc77e43263` | `8371fd440516` | 1 |
| `art` | `2bff6843b16c` | `19e19c30a8b5` | 1 |
| `bionic` | `e168d56cb672` | `f2c50f309cc7` | 4 |
| `build/make` | `ab5acb128103` | `920456178be2` | 2 |
| `build/soong` | `0c564ed0dbb9` | `df3ecfe485fe` | 3 |
| `device/lineage/sepolicy` | `2a5e2ef2a76b` | `cb7b5f5d9bdd` | 4 |
| `external/jemalloc_new` | `ffff5b84fdcd` | `b5356b16e94f` | 3 |
| `external/perfetto` | `29acc72a3a69` | `a9ba55851214` | 1 |
| `external/wpa_supplicant_8` | `ecf13a4099fd` | `1b3d657cc8d9` | 1 |
| `frameworks/av` | `1754b106f9d4` | `d22d13d3b15d` | 11 |
| `frameworks/base` | `8379a0f5b449` | `cf0efa6a6d6f` | 4 |
| `frameworks/native` | `bc39ca6d64cc` | `53791426f89c` | 15 |
| `frameworks/opt/net/wifi` | `8224de61ab05` | `8ec9c37aea33` | 5 |
| `frameworks/opt/telephony` | `b04e9a0cc087` | `ee4a584d53e5` | 16 |
| `hardware/interfaces` | `d9590e019b78` | `3f5a46bef29c` | 2 |
| `hardware/lineage/interfaces` | `3466aa530ace` | `3255e3c81e45` | 10 |
| `hardware/qcom-caf/wlan` | `93b212ac5b9f` | `4617d3874ef4` | 3 |
| `hardware/ril` | `a5c16924b680` | `48af045aa026` | 4 |
| `packages/modules/Bluetooth` | `50f144bbe35e` | `6f7b4a48584e` | 2 |
| `packages/modules/Connectivity` | `42f77549fc9d` | `2feb9d5ef3ca` | 16 |
| `packages/modules/DnsResolver` | `7ef85eb966ef` | `98683cb885b5` | 1 |
| `packages/modules/NetworkStack` | `e6a6b193aa4a` | `24be47950f94` | 7 |
| `packages/modules/Wifi` | `d6417247ef86` | `4b208d3ee76d` | 1 |
| `packages/modules/adb` | `741291b810d7` | `f2313227451e` | 3 |
| `packages/services/Telephony` | `a88a97936be8` | `c150728ac1f5` | 1 |
| `system/bpf` | `26a836fc2bae` | `e25448ea8536` | 1 |
| `system/core` | `bcb8623207cf` | `ec4b63bc204f` | 3 |
| `system/libhidl` | `2bfb10b64fcf` | `2025ed34aad1` | 1 |
| `system/libhwbinder` | `52a3412bfb0b` | `25a53a36f6f3` | 1 |
| `system/netd` | `bc405f845416` | `30429f58e0ab` | 3 |
| `system/sepolicy` | `24428bf868b3` | `c935a114d40d` | 2 |
| `vendor/lineage` | `87f03bdeafbf` | `1fef1b18a7f5` | 7 |
| `vendor/qcom/opensource/power` | `2954309d65eb` | `8858403a0e63` | 2 |
| **合计** | | | **141** |

完整提交清单可在工作树中复核：

```sh
repo forall -c '
  base=refs/remotes/m/lineage-22.2
  git rev-parse --verify "$base" >/dev/null 2>&1 || exit 0
  git log --reverse --oneline "$base..HEAD"
'
```

## 3. Manifest、目录结构与可复现性

### `android` / `.repo/manifests`（1）

- `8371fd4`：为 `hardware/qcom-caf/msm8960/Android.mk` 增加 QCOM CAF pickup
  `linkfile`。

Android 15 工作树中的 msm8960 HAL 结构是：

```text
hardware/qcom-caf/msm8960/Android.mk -> ../common/os_pickup.mk
hardware/qcom-caf/msm8960/audio/     独立 Git 仓库
hardware/qcom-caf/msm8960/display/   独立 Git 仓库
hardware/qcom-caf/msm8960/media/     独立 Git 仓库
```

因此 `hardware/qcom-caf/msm8960` 顶层不是 Git 仓库；发布和版本管理必须落在
audio/display/media 三个子仓库。与此同时，manifest 自带的
`hardware/qcom/{audio,display,media}` 是另外三棵当前 LineageOS 通用 HAL，不能代替
msm8960 专用 CAF HAL。

当前 `.repo/local_manifests` 为空，正式 manifest 也没有声明 Xiaomi 的 device、vendor、
kernel 和三个 msm8960 CAF HAL。仅执行 `repo sync` 仍不能从零复现 aries 源码树，后续
应补一份发布用 local manifest。

## 4. 运行库、allocator、memfd 与构建工具

### `art`（1）与 `external/perfetto`（1）

- `19e19c30a8`、`a9ba558512`：设备声明 memfd backport 后，允许低版本内核绕过
  `memfd_create()` 的版本检查。

### `bionic`（4）

- `5a8b8b663`：恢复逐进程 target SDK override。
- `e6464d745`：恢复 pre-P pthread mutex 行为。
- `ae7c8bbed`：切回 jemalloc allocator。
- `f2c50f309`：把 SDK override 日志适配到 Android 15 linker。

### `external/jemalloc_new`（3）

- `44144c95`：固定按内存 overcommit 环境工作。
- `f5a4fa3e`：禁用 Android 不使用的 jemalloc 配置解析。
- `b5356b16`：移除 Linux 3.4 不适用的 THP 路径。

### 构建系统

- `build/make`：`2c06b2c72` 关闭 compressed APEX；`920456178` 把 legacy RIL
  MNC 格式开关导出给 Soong。
- `build/soong`：`7b87b0749` 恢复 `makefile_goal`，`a1b0ce6e6` 允许 host
  `xz`，`df3ecfe48` 将 legacy goal 适配到 Android 15 `OutputFilesProvider`。

## 5. Audio、Media 与 Camera

### `frameworks/av`（11）

- `89547d4c03`：codec 创建失败时让 NuPlayer 安全退出。
- `8c6e2ff760`：legacy QCOM OMX 不发送不兼容的 dataspace change。
- `1c20665908`：ACodec 兼容空 vendor parameter 集合。
- `4325cd96a1`、`27f9262914`：observer 死亡或锁超时时正确释放 buffer。
- `a95cce25bc`、`cdc138a4b3`：恢复 CAF 通话蓝牙音频并在三种 SCO 设备间回退。
- `a463f04dc1`：为 `QCOM_BSP_LEGACY` 启用旧 adaptive playback。
- `69fe8abe74`：允许设备注入自定义 `CameraParameters` 实现。
- `8f9ff1ce16`：同步 camera service 生成文件所需的空白清理。
- `d22d13d3b1`：恢复 HIDL Audio HAL 4.0 framework client。

### Camera 公共接口与设备适配

- `system/core@ec4b63bc2`：恢复 Qualcomm/Xiaomi camera feature extensions。
- 设备侧不再覆盖整套旧 CameraService；HAL3-on-HAL1 适配继续位于
  `device/xiaomi/msm8960-common`。
- Android 15 实机录像的一帧停滞最终在设备侧修复 recording frame ownership，
  并通过 AIDL power HAL 请求 `CAMERA_STREAMING_HIGH`；公共基线未为此引入新的
  CameraService fork。

## 6. cgroup v1、no-BPF 与旧网络 ABI

### framework 与进程组

- `frameworks/base@b529efe0799e`：旧内核创建 cgroup 失败时不使 framework 崩溃。
- `frameworks/base@53883c7f7979`：无 qtaguid 时调整服务启动顺序。
- `system/core@74b5a0c10`：恢复 cgroup v1 freezer。
- `system/core@82c76d41f`：无 cgroup v2 设备继续启动。

与 Android 14 相比，`frameworks/base` 不再携带整组 CachedAppOptimizer freezer
回退，必要逻辑已缩减并与 Android 15 的 `system/core` 实现配合。

### `packages/modules/Connectivity`（16）

- `754777a79e`、`4fa4f944c0`、`f48e1c2df9`：BPF 程序或 map 不可用时安全失败。
- `064a5fdbb0`：恢复 legacy traffic indicators。
- `76d998a70e`：禁用旧内核不支持的 mDNS netlink monitor。
- `a93cf57032`：netbpfload 失败时不重启。
- `e01ace9482`、`5ea6b5c80d`：DnsResolver 与 CLAT 支持 no-BPF。
- `f4e2e55898`、`addd9ee170`、`2a8a68a5b1`：NetdUpdatable 初始化失败不
  abort，并尊重禁用 eBPF 的属性。
- `6bb0c93ea8`、`a8db990da9`、`914c674ace`：安全处理无效 BpfMap，并消除
  `isOk()` 重载歧义。
- `a5e32e9cec`：UID permission map 不存在时返回兼容权限，修复 SystemUI
  `WifiSignalController` 触发的空对象崩溃。
- `2feb9d5ef3`：恢复 `/proc/net/xt_qtaguid` 网络统计回退。

### NetworkStack 与其他 no-BPF 组件

- `packages/modules/NetworkStack` 7 个提交：为 Linux `< 4.4` 关闭不兼容的 TCP
  info parsing，并恢复旧 doze/data-saver/blocked UID 逻辑与相关测试接口。
- `packages/modules/DnsResolver@98683cb8`：DnsHelper 初始化失败时不 abort。
- `system/bpf@e25448e`：bpfloader 支持完全无 BPF 的设备。
- `system/netd` 3 个提交：no-BPF/cgroup 初始化失败不致命，并容忍 FTP
  conntracking 设置失败。

## 7. SurfaceFlinger、RenderEngine、Mapper 与 Binder

### `frameworks/native`（15）

- `e165b3ce7b`、`22d07f6451`：不清理上一帧仍被 legacy HWC 使用的资源。
- `6c594b43b7`：恢复关闭 backpressure propagation 的设备开关。
- `a1174fce87`：修复流媒体画面闪烁。
- `4ea48b5ed9`、`f6b91b19a0`：允许旧 no-BPF 内核禁用 GPU service。
- `a2198cc9dd`、`ce5b86b545`、`de72e66dbd`、`7e42d5e6dd`、
  `35d637c72f`：恢复 legacy RenderEngine 所需接口和行为。
- `9e85530078`：恢复 GLES RenderEngine。
- `ec40c480c4`：将旧 GLES 代码适配到新版 string API。
- `a8f87554ce`：Binder threadpool 缩容失败不致命。
- `53791426f8`：完成 Android 15 RenderEngine/SurfaceFlinger 接口适配。

### 配套 ABI

- `hardware/interfaces@5658e91f7f`：恢复 legacy HIDL mapper 到 GraphicBuffer 的
  兼容路径。
- `system/libhidl@2025ed3`：恢复旧服务构造映射。
- `system/libhwbinder@25a53a3`：启动后无法缩小 binder threadpool 时不崩溃。

## 8. Telephony、旧 Radio 与 RIL

### `frameworks/opt/telephony`（16）

- 恢复 deprecated IRadio `< 1.4`、旧 HAL version、legacy IWLAN 和 IOem/OEM
  hook 接口。
- 修复旧 modem 的 invalid subId、data detach、SPN/PLMN、2G signal strength、
  过长 baseband property、pre-1.4 preferred network type、1.0/1.1 CardStatus、
  无效 SMSC 等兼容问题。
- `3b6242ed98` 去重恢复后的 OEM hook 接口；`ee4a584d53` 将 legacy radio
  日志适配到 Android 15。

### 配套项目

- `frameworks/base` 与 `packages/services/Telephony` 各恢复 IRadio `< 1.4`
  引用；framework 同时恢复 legacy IWLAN。
- `hardware/ril` 4 个提交：RIL command bounds check、旧 modem 手动选网、RIL
  v6/v8/v9 和 IOem。
- `build/make@920456178` 将旧 MNC 格式开关送入 Android 15 Soong 配置。
- 设备侧继续通过后置 init override 为 `rild` 注入 ABI shim。

## 9. Wi-Fi、Bluetooth、USB 与 adb

### Legacy Wi-Fi 构建链

- `frameworks/opt/net/wifi` 5 个提交恢复 Make-backed QCOM Wi-Fi HAL 选择，最终
  使用 `OutputFilesProvider` 明确选择 qcwcn prebuilt。
- `external/wpa_supplicant_8@1b3d657c` 对 driver command 库使用 whole-archive，
  防止旧命令注册代码被链接器丢弃。
- `hardware/qcom-caf/wlan` 3 个提交修复 `u64` 格式、撤回冲突 TSF fixup，并使
  external QMI 与内建 QMI 路径互斥。
- `hardware/interfaces@3f5a46be` 保留 ultra-legacy vendor Wi-Fi HAL ABI。
- `hardware/lineage/interfaces` 10 个提交恢复 legacy Wi-Fi HIDL 1.0、旧动态接口
  创建/删除和 Android 15 编译兼容；USB basic HAL 继续覆盖 AOSP/QTI 实现。
- `packages/modules/Wifi@4b208d3e` 恢复 link-layer stats 支持计数器。
- `kernel/xiaomi/aries` 的 `IFA_FLAGS` backport 是 Android 15 IpClient 能正确处理
  3.4 内核地址通知的必要设备侧配套。

### Bluetooth 与 adb

- `packages/modules/Bluetooth` 2 个提交容忍 malformed vendor capability response，
  并在无法取得实时调度优先级时继续运行。
- `packages/modules/adb` 3 个提交恢复 legacy FunctionFS 和设备侧 USB transport。

## 10. SELinux、设备能力开关与电源

### SELinux

- `device/lineage/sepolicy` 4 个 revert 恢复 ultra-legacy QCOM、旧 GNSS/Wi-Fi
  service label 和 camera HAL1 policy。
- `system/sepolicy@f4326099b` 恢复 storaged 读取
  `/sys/block/mmcblk0/stat`；`c935a114d` 增加 Bluetooth vendor capabilities
  sysprop。

### `vendor/lineage`（7）

恢复以下设备能力开关：

- `TARGET_PROCESS_SDK_VERSION_OVERRIDE`
- `TARGET_DISABLE_POSTRENDER_CLEANUP`
- `TARGET_HAS_MEMFD_BACKPORT`
- `TARGET_USES_QCOM_BSP_LEGACY`
- `TARGET_SPECIFIC_CAMERA_PARAMETER_LIBRARY`

并让 kernel build task 支持额外 Clang 参数和 host `xz`。

### `vendor/qcom/opensource/power`（2）

- `83237e3`：恢复所有 ultra-legacy platform。
- `8858403`：录像编码期间保持 msm8960 全部 CPU online，避免旧 userspace
  hotplug 造成编码队列停顿；该改动不重新启用内核 `msm_mpdecision`。

## 11. 兼容链依赖关系

```text
Linux 3.4 no-BPF
  -> system/{bpf,netd,core}
  -> packages/modules/{Connectivity,DnsResolver,NetworkStack}
  -> frameworks/base

Legacy QCOM Wi-Fi
  -> build/soong makefile_goal + OutputFilesProvider
  -> frameworks/opt/net/wifi + external/wpa_supplicant_8
  -> hardware/{interfaces,lineage/interfaces,qcom-caf/wlan}
  -> kernel IFA_FLAGS notification backport

Legacy RIL
  -> build/make Soong config export
  -> frameworks/{base,opt/telephony}
  -> hardware/ril + packages/services/Telephony
  -> device rild LD_PRELOAD shim

Legacy graphics/media
  -> frameworks/native GLES RenderEngine + legacy mapper
  -> msm8960 display exported headers
  -> frameworks/av Audio 4.0 + HAL1 extension points
  -> device HAL3-on-HAL1 adapter + AIDL power boost
```

## 12. 相对 lineage-21.0 文档的主要变化

- 公共偏移从 33 个项目、151 个提交变为 32 个项目、140 个提交；manifest 从
  2 个提交变为 1 个，公共合计从 153 变为 141。
- `hardware/libhardware_legacy` 不再需要单独偏移；Android 15 的 Wi-Fi ABI 适配转移
  到 `hardware/interfaces`、`hardware/lineage/interfaces` 和 Soong provider 选择。
- `frameworks/base` 从 11 个补丁缩减为 4 个；旧 freezer 兼容主要由
  `system/core` 承担。
- `frameworks/av` 从 12 个变为 11 个；Android 14 的 64-bit native-window usage
  补丁不再需要，Audio 4.0 和 HAL1 注入点仍保留。
- `frameworks/native` 从 17 个变为 15 个，并增加 Android 15 RenderEngine API
  汇总适配。
- `frameworks/opt/telephony` 增至 16 个，增加恢复接口去重和 Android 15 日志适配；
  `hardware/ril` 缩为 4 个。
- no-BPF 主体仍保留，但 Android 15 新增 UID permission map 为空的显式回退，
  直接修复 SystemUI 查询网络信息时的远端 NPE。
- Android 15 的 `TimeService` 不能再依赖不存在的 non-Treble `sphal` namespace，
  JNI 依赖链改为 vendor APK 的 app-local native library。
- Camera 录像新增 frame ownership、AIDL power boost 和 daemon 就绪后重新枚举；
  这些均保留在设备仓库，避免扩大 framework fork。
- Wi-Fi 连接新增 Linux 3.4 `IFA_FLAGS` netlink backport；内核
  `msm_mpdecision` 未重新启用。

## 13. Xiaomi、内核与 msm8960 CAF 项目

### 当前分支快照

| 项目 | 比较基线 | 当前 HEAD | 新增提交 | 发布分支 |
|---|---|---|---:|---|
| `device/xiaomi/aries` | `lineage-21.0@2cefd1f` | `9b2e5d1e56ee` | 2 | `lineage-22.2` |
| `device/xiaomi/msm8960-common` | `lineage-21.0@aaa4744` | `3c776d2087e2` | 10 | `lineage-22.2` |
| `vendor/xiaomi/aries` | `lineage-21.0@2c20353` | `2c203538fdf1` | 0 | `lineage-22.2` |
| `vendor/xiaomi/msm8960-common` | `lineage-21.0@d065201` | `fd2d09d62431` | 1 | `lineage-22.2` |
| `kernel/xiaomi/aries` | `lineage-21.0@3928aab` | `1d43c6e1f33c` | 1 | `lineage-22.2` |
| `msm8960/audio` | `lineage-21.0-caf-msm8960@5f78e51` | `31a38acf7b6e` | 1 | `lineage-22.2-caf-msm8960` |
| `msm8960/display` | `lineage-21.0-caf-msm8960@26e087e` | `f0f3d37ce53a` | 1 | `lineage-22.2-caf-msm8960` |
| `msm8960/media` | `lineage-21.0-caf-msm8960@5714a78` | `5714a78c00c5` | 0 | `lineage-22.2-caf-msm8960` |

### 设备侧分类

- aries：vendor init/build prop 键迁移到 Android 15 Soong 配置。
- msm8960-common 基础构建：删除废弃 Binder bitness flag，适配 shim、Bluetooth、
  GPS 字符串生命周期、camera 编译接口、recovery pixel format，并显式标记 non-A/B。
- Camera：修复 HAL1 recording frame 所有权；录像 boost 迁移到 AIDL power HAL；
  legacy camera daemon ready 后重启 cameraserver 重新枚举。
- Legacy service ABI：在通用 service 定义后覆盖 `rild` 和 userspace
  `mpdecision`，恢复必要的 `LD_PRELOAD` shim。这里的 userspace service 与已删除的
  kernel `msm_mpdecision` governor 不同。
- Vendor TimeService：把 `libTimeService.so` 和 `libtime_genoff.so` 放入
  `vendor/app/TimeService/lib/arm`，由 APK class-loader namespace 加载。
- Kernel：IPv4/IPv6 地址通知增加 32-bit `IFA_FLAGS` attribute。
- CAF audio/display：删除 Android 15 clang 下无用的 `std` namespace 声明；导出
  SurfaceFlinger 需要的 legacy display headers。media 只建立新分支。

## 14. GitHub 发布映射

- Xiaomi device/vendor/kernel：`xiaomi-classic-dev/android_{device,vendor,kernel}_*`，
  分支 `lineage-22.2`。
- 通用基线：`tiger-cave/android_*`，分支 `lineage-22.2`。
- QCOM WLAN 的实际上游是 CAF 分支，因此发布到
  `tiger-cave/android_hardware_qcom_wlan:lineage-22.2-caf`。同仓库现有
  `lineage-22.2` 基于 AOSP WLAN 历史，不能强制覆盖或与 CAF 历史混合。
- msm8960 audio/display/media：对应 `tiger-cave/android_hardware_qcom_*`，分支
  `lineage-22.2-caf-msm8960`。
- manifest：`tiger-cave/android:lineage-22.2`。
- 本文：`tiger-cave/port_docs:lineage-22.2`。

## 15. 验证边界

- 本次审计验证了所有基线祖先关系、工作树清洁状态、目标 GitHub 仓库存在性以及
  目标分支是否可快进；发布过程不使用 force push。
- 此前增量构建已验证 `librenderengine`、`bootimage` 和包含 TimeService app-local
  JNI 的 `systemimage` 路径；设备已能进入系统。
- 本次文档/发布阶段没有重新执行完整 clean build，也不把一次成功启动等同于 radio、
  Wi-Fi、相机录像、休眠和长期稳定性全部通过。
- 建议后续补充可复现 local manifest，并分别留存 radio、Wi-Fi DHCP/IpClient、
  Camera3 encoder、suspend/resume 的专项验证记录。
