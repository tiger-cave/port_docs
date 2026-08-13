# LineageOS-UL 对照分析与实施跟踪

日期：2026-08-11

对照对象：

- 本地 LineageOS 21 精简移植：`docs/lineage21_baseline_port_conflicts.md`
- Android 13 精简来源：
  `/home/guaiyihu/Android/lineage-20.0/docs/lineage20_current_baseline_delta.md`
- 外部参考：`https://github.com/LineageOS-UL`

本文前六节保留第一次“只分析”阶段的判断和证据。用户随后授权按 UL 迁移，实施结果及
所有冲突取舍已追加到第七节；因此前文的“尚未应用”“后续实施边界”应按历史状态阅读。

## 1. 结论

当前移植不是“小范围补几处冲突”即可收口。75 个 Android 13 基线偏移已经基本重放，
但这个清单只描述“Android 13 当前树相对 Android 13 上游”的差异，无法描述下列另一类
必要变化：Android 13 上游本来支持、但 Android 14 上游已经删除的 ultra-legacy 能力。

LineageOS-UL 的 Android 14 manifest 正是在补后一类能力。结合 Xiaomi msm8960 Android 13
设备树，可确认当前至少有四条高耦合链不完整：

1. IRadio 1.0--1.3 / IOemHook；
2. HIDL 1.4 legacy Wi-Fi 及其 Make 构建链；
3. Linux 3.4 no-BPF / 部分 cgroup2 facade；
4. 旧 GLES RenderEngine、mapper 2.x 和 msm8960 CAF HAL。

因此，原冲突记录中“因为 Android 14 已删除调用点，所以跳过”的若干判断需要推翻。
正确做法应先恢复被 Android 14 删除的前置能力，再移植 Android 13 的 delta。

## 2. 编译暴露出的确定问题

停止编译前，`lineage_gsi_arm-ap2a-userdebug` 的定向构建运行至约 38%，在
`frameworks/opt/telephony` 失败：

- `android.hardware.radio.deprecated.V1_0` package 不可见；
- `IOemHook`、`IOemHookResponse`、`IOemHookIndication` 共报 7 个 Java 符号错误。

接口 HAL 和 `gen_java: true` 实际仍在 `hardware/interfaces/radio/deprecated/1.0`。直接原因是
当前 `frameworks/opt/telephony/Android.bp` 少了：

```bp
"android.hardware.radio.deprecated-V1.0-java-shallow",
```

LineageOS-UL 的 Android 14 telephony 分支保留了这项依赖。当前 IOemHook 移植因此可明确
判定为“不完整”，不是环境误报。

## 3. 冲突处理复核

### 3.1 明确正确或与 UL 等价的部分

- `art` memfd、`external/jemalloc_new` 三项和 `external/perfetto` memfd 与 UL 的 stable
  patch-id 完全一致。
- `system/netd` 的 no-BPF 与 cgroup/BPF 非致命处理，两项 patch-id 与 UL 完全一致。
- `hardware/ril` 的 command bounds、旧 manual selection、RIL v6/v8/v9、续行修复、
  IOem 五项 patch-id 与 UL 完全一致。
- `frameworks/av` 的 CAF 通话蓝牙、三 SCO fallback 和 legacy adaptive playback 与 UL
  patch-id 完全一致；其余六项是精简来源保留、UL 未收录的 media 修复，不构成冲突。
- `hardware/qcom-caf/common` 的落点迁移是正确的。UL 也把 pre-UM family、
  `TARGET_USES_QCOM_BSP_LEGACY`、legacy audio 和 gralloc usage 放在 qcom common；本地只是
  把 UL 的三次改动合并成一个 Android 14 适配提交。
- SurfaceFlinger 的 post-render cleanup 和 backpressure 插入点已按 Android 14 结构迁移，
  与来源开关语义一致；UL 采用更粗的全局关闭实现，不能据此判本地实现错误。
- Audio HAL 2.0 不应因 UL 存在就恢复。Xiaomi msm8960 当前设备 manifest 和 product package
  明确使用 Audio HIDL 4.0，符合精简文档的清理结论。

### 3.2 明确错误或不完整的部分

#### Telephony / IRadio

- 原处理把 `23f2a4e77f` 视为死代码并跳过，因为 Android 14 删除了 IRadio 1.0 回调链。
- 设备 manifest 实际声明 `android.hardware.radio@1.1`；UL 在
  `frameworks/base`、`frameworks/opt/telephony` 和 `packages/services/Telephony` 整体恢复
  IRadio 1.0--1.3。
- 结论：原跳过理由不成立。必须先恢复旧 IRadio framework 链，再移植 2G signal fixup；
  IOemHook 还必须补 Android.bp shallow Java 依赖。

#### legacy Wi-Fi

- 本地恢复的是 Android 14 删除前的 HIDL 1.6、`Android.bp`/Soong 实现，并据此跳过了
  Android 13 的动态 STA/AP interface 补丁。
- Android 13 精简来源的最终树实际是 HIDL 1.4、`Android.mk`，并包含动态 interface；UL
  的最终树也是这套结构。
- 设备 product 明确打包 `android.hardware.wifi@1.0-service.legacy`，并使用 qcwcn 私有
  supplicant/hostapd driver command 库。
- 结论：当前 Wi-Fi 冲突解法方向错误。不能在 1.6 实现上把 1.4 补丁判断为“已有等价”；
  应按 UL 的 HIDL 1.4 最终树重做，并同时带上旧 Make/libwifi-hal 构建依赖。

#### RenderEngine texture

- 原处理因 Android 14 删除 `genTextures/deleteTextures` API 而跳过 `9ac36150a1`。
- Android 13 上游仍有 legacy GLES RenderEngine；Xiaomi 设备树设置
  `USE_OPENGL_RENDERER := true`，并使用 msm8960 HWC/gralloc。
- UL 不是单独补两个 API，而是以一组提交恢复完整 GLES RenderEngine，再恢复 texture
  API，并对 Android 14 Skia/SurfaceFlinger 做 fixup。
- 结论：原“无法也无需接入”不成立。texture 补丁需要 UL 的 GLES RenderEngine 前置链。

#### cgroup 创建失败

- 原处理认为 Android 14 的 `CgroupsAvailable()` 已覆盖无 cgroup 场景，因此跳过
  `system/core` 的非致命处理。
- Xiaomi 的 Linux 3.4 内核场景是“存在 root-only cgroup2 facade，但缺完整 controller”，
  `CgroupsAvailable()` 可以为真，随后 `createProcessGroup()` 仍失败并终止 service 启动。
- UL 同时修改 init 和 Zygote/ProcessList，使 create-process-group 失败非致命。
- 结论：原跳过判断不完整，至少需要 UL `system/core` 的 init 处理以及
  `frameworks/base` 的 Zygote/ProcessList 配套。

#### no-BPF

- 本地 `system/netd` 两项正确；Connectivity 已处理 `BpfHandler`、部分 BpfMap 调用点和
  qtaguid fallback。
- Android 14 又把 BPF 初始化分散到 `NetdUpdatable`、`netbpfload`、ClatCoordinator、
  DnsResolver、mDNS 和 Java BpfNetMaps。当前树仍可直接看到 `abort()` 路径。
- 本地 `system/bpf` 仅把 ELF load 失败变成成功返回；UL 还覆盖创建 sysfs BPF 子目录失败。
- 结论：当前 no-BPF 链明显不完整，必须按 Android 14 的新模块边界补齐，不能只保留
  Android 13 的四项 Connectivity delta。

## 4. 建议补充项（尚未应用）

### P0：会阻止编译或基本启动

1. **完整旧 Radio 链**
   - `frameworks/base`: 恢复 deprecated IRadio references；
   - `frameworks/opt/telephony`: 恢复 HAL 1.0--1.3、补 shallow Java 依赖；
   - `packages/services/Telephony`: 恢复旧 IRadio 调用；
   - 然后重放本地已跳过的 2G signal strength fixup，并保留 IOemHook 两个本地提交。
2. **重做 legacy Wi-Fi 链**
   - `hardware/lineage/interfaces`: 使用 UL/Android 13 的 HIDL 1.4 最终树；
   - 配套 `frameworks/opt/net/wifi`、`hardware/libhardware_legacy`、
     `external/wpa_supplicant_8` 和 `build/soong` 的旧 Make/libwifi-hal 支持；
   - 保留本地 basic USB override，不用 UL 覆盖它。
3. **补齐 Android 14 no-BPF/cgroup 链**
   - Connectivity 的 NetdUpdatable、netbpfload、Clat、DnsBpfHelper、mDNS、Java BpfNetMaps；
   - `packages/modules/DnsResolver` 的非致命初始化；
   - `system/bpf` 的所有早期失败路径；
   - `system/core` init 和 `frameworks/base` Zygote/ProcessList；
   - BPF-less kernel 下停用或降级 gpuservice。
4. **发布 msm8960 CAF HAL 和 manifest**
   - UL 有真正的 `lineage-21.0-caf-msm8960` audio/display/media 分支；
   - tiger-cave 当前没有这些 21.0 分支，现有 target snippet 无法发布；
   - 应先建立三分支，再启用 manifest，不能继续把它们留空。

### P1：硬件功能大概率依赖

1. **GLES RenderEngine 完整恢复**：采用 UL 的 Android 14 整体适配，不只恢复 texture
   两个方法；同时评估其 HWC backpressure 与本地 property 实现的重叠。
2. **旧 mapper/camera buffer importer**：UL `hardware/interfaces` 的 camera HandleImporter
   改为直接支持 mapper 2.0/3.0/4.0。设备 manifest 是 mapper 2.1 + camera provider 2.4，
   该改动具有直接相关性。
3. **自定义 CameraParameters 链**：设备树仍声明
   `TARGET_SPECIFIC_CAMERA_PARAMETER_LIBRARY := camera_parameters_xiaomi_msm8960`，并确实定义
   该静态库；当前 Android 14 `frameworks/av`/`vendor/lineage` 没有消费这个变量。UL 同时
   恢复两端 hook，应作为相机 bring-up 前置，而不是按“Android 13 delta 为零”忽略。
4. **legacy sepolicy labels**：UL 在 `device/lineage/sepolicy` 额外恢复 GNSS、Wi-Fi、camera
   legacy service labels；本地只恢复了 ultra-legacy QCOM platform 选择。
5. **构建系统兼容**：UL `build/make` 关闭 compressed APEX，`build/soong` 恢复
   `makefile_goal` 并加入若干 legacy tool workaround。旧 Android.mk HAL 真正加入产品后需
   同步验证。
6. **libhidl/libhwbinder ABI 容错**：UL 恢复旧 constructor-map 符号，并把 binder threadpool
   shrink fatal 改为日志。是否必需应以 msm8960 proprietary blob 的未解析符号/运行日志为
   准，不建议无证据全摘。

### P2：目前不建议盲目补

- Audio HAL 2.0：设备明确使用 4.0。
- rild hwbinder mmap 扩大：精简来源已主动删除；UL 有类似提交，但不应反向加入。
- NFC/NXP、LatinIME、通用 UI 动画、亮度、GPS rollover 等：UL 面向多个 ultra-legacy
  平台，不能仅因存在就视为 Xiaomi 2 必需项。
- Camera HAL1 全局 framework 回退：设备已有 HAL3-on-HAL1 adapter；先补 mapper 和自定义
  CameraParameters，再根据实际相机编译/运行错误判断。

## 5. 三个 msm8960 CAF HAL 的直接对照

Android 13 tiger-cave HEAD 与 UL Android 14 msm8960 分支共享很近的祖先，适合作为 U 适配
参考，而不是从当前通用 qcom HAL 重新造分支：

| HAL | Android 13 source-only | UL Android 14-only |
|---|---|---|
| audio | `d54450c22b` typedef 修复 | `f59a991b32` Android U build fix |
| display | `ddc9cb920c` importBuffer 校验、`797b391fd0` S 依赖、`a2530589e3` libvirtual | `88a6326407` String c_str、`200c6dd6fc` U build、`1fdaa33519`/`205b6dcf40` 依赖清理、`2b37dc5d63` libvirtual |
| media | `9889833622` logical constant 修复 | `6d75cc8454` move to vendor |

建议以 UL 的 U 分支为 Android 14 载体，再逐项审查 Android 13 source-only 提交；不要把
通用 `hardware/qcom/{audio,display,media}` 当成 msm8960 分支替代品。

## 6. 后续实施边界

本报告只给出复核结论。当前补丁 commit、工作树和 manifest 均未按 UL 结果修改。若继续
实施，建议按 P0 的四条依赖链分组重做，每组独立提交，并把“Android 13 delta”与
“Android 14 删除能力恢复”在提交信息中分开，避免再次把前置恢复误当成重复/空提交。

## 7. 后续实施结论

P0 四组与有设备证据的 P1 项已经实施：旧 Radio、legacy Wi-Fi、Android 14 no-BPF/cgroup、
msm8960 CAF HAL、GLES RenderEngine、old mapper、CameraParameters、camera vendor 扩展、
legacy sepolicy、libhidl/libhwbinder、compressed APEX/makefile goal 等均已迁入。详细 commit
映射和冲突解法统一记录在 `docs/lineage21_baseline_port_conflicts.md` 的
“LineageOS-UL 补充迁移结果”一节。

实施时没有把 UL 当成可无条件覆盖本地树的上游：

- 每次发生偏移先检查父提交和 stable patch-id；display 的 libvirtual 重构确认是重复提交
  后跳过，依赖冲突则按完整父链的最终状态解决。
- UL 的 NetdUpdatable property 判断存在反向逻辑，本地追加修复，没有照抄错误最终树。
- UL 对 NetworkStack 的后续策略会对所有内核停用 TCP polling，本地只对 `< 4.4` 停用。
- UL 的旧 Radio 提交把 OEM 方法留空，本地保留了已经恢复的完整 IOemHook 方法体。
- 没有设备 product/manifest/property 证据的 Audio 2.0、NFC、sysbta/eSCO、GNSS legacy、
  GPS/sensor/UI hack 仍保持未应用。

LineageOS-UL 的 Android 14 manifest 只提供 msm8960 CAF HAL 和公共 framework/platform
兼容项，没有 Xiaomi aries/msm8960 device/vendor/kernel 仓库。五个 Xiaomi 仓库因此从
20.0 工作区逐 tree 复制；截至本次只读检查，`tiger-cave` 对应仓库/分支仍不足以写入可同步
manifest。没有执行编译或 push。
