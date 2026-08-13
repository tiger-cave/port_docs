# LOSUL lineage-20.0 legacy compatibility analysis

Current aries applicability review:
`docs/aries_lineage20_delta_review.md`

Date: 2026-06-28

Source manifest:

- `https://github.com/LineageOS-UL/android/tree/lineage-20.0`
- `snippets/losul.xml` from `LineageOS-UL/android`, branch `lineage-20.0`

Target tree:

- `/home/guaiyihu/Android/lineage-20.0`
- Comparison base is each current local project `HEAD`, which represents this checkout of original LineageOS 20.0/AOSP-tag state.

Method:

- Fetched each LOSUL project branch into `refs/remotes/losul20/<path>` without changing checkouts.
- Used `git rev-list --left-right --count HEAD...LOSUL` for ahead/behind counts.
- Used `git log --no-merges HEAD..LOSUL` for actionable patch candidates.
- Matched commit titles against `/home/guaiyihu/Android/lineage-19.1/docs` to identify items already present in the 19.1 LOSUL migration record.

## Manifest Scope

LOSUL 20.0 adds or replaces these project groups:

### runtime-low-kernel-build

- `art`
- `bionic`
- `external/jemalloc_new`
- `external/perfetto`
- `frameworks/libs/net`
- `packages/modules/adb`
- `packages/modules/Connectivity`
- `packages/modules/NetworkStack`
- `system/bpf`
- `system/core`
- `system/netd`
- `system/sepolicy`
- `vendor/lineage`

### camera-media-framework

- `frameworks/av`
- `frameworks/base`
- `frameworks/native`
- `hardware/interfaces`
- `hardware/lineage/interfaces`

### radio-wifi-bluetooth-power

- `frameworks/opt/telephony`
- `hardware/ril`
- `hardware/qcom-caf/wlan`
- `packages/modules/Bluetooth`
- `packages/modules/Wifi`
- `vendor/qcom/opensource/power`

### qcom-legacy-hal

- `hardware/qcom/audio`
- `hardware/qcom/display`
- `hardware/qcom/media`
- `hardware/qcom-caf/msm8974/audio`
- `hardware/qcom-caf/msm8974/display`
- `hardware/qcom-caf/msm8974/media`

### nfc

- `hardware/broadcom/nfc`
- `packages/apps/Nfc`

### other

- `device/lineage/sepolicy`
- `device/qcom/sepolicy-legacy`
- `external/connectivity`
- `packages/inputmethods/LatinIME`
- `system/tools/dtbtool`

## Project Summary

| Path | LOSUL branch | Exists locally | LOSUL ahead | Current ahead | Non-merge ahead | 19.1 matched | Notes |
|---|---|---:|---:|---:|---:|---:|---|
| `art` | `lineage-20.0` | yes | 1 | 0 | 1 | 1 | all non-merge patches already known from 19.1 docs |
| `bionic` | `lineage-20.0` | yes | 9 | 0 | 7 | 6 | mixed: 19.1 carry-over plus new 20.0 patches |
| `device/lineage/sepolicy` | `lineage-20.0` | yes | 11 | 0 | 2 | 0 | 20.0-only or not recorded in 19.1 docs |
| `device/qcom/sepolicy-legacy` | `lineage-20.0-legacy` | no | - | - | 0 | 0 | missing from current checkout; see missing-project section |
| `external/connectivity` | `lineage-20.0` | no | - | - | 0 | 0 | missing from current checkout; see missing-project section |
| `external/jemalloc_new` | `lineage-20.0` | yes | 7 | 0 | 3 | 3 | all non-merge patches already known from 19.1 docs |
| `external/perfetto` | `lineage-20.0` | yes | 1 | 0 | 1 | 1 | all non-merge patches already known from 19.1 docs |
| `frameworks/av` | `lineage-20.0` | yes | 55 | 7 | 45 | 17 | mixed: 19.1 carry-over plus new 20.0 patches |
| `frameworks/base` | `lineage-20.0` | yes | 59 | 144 | 29 | 6 | mixed: 19.1 carry-over plus new 20.0 patches |
| `frameworks/libs/net` | `lineage-20.0` | yes | 1 | 0 | 1 | 0 | 20.0-only or not recorded in 19.1 docs |
| `frameworks/native` | `lineage-20.0` | yes | 30 | 13 | 21 | 4 | mixed: 19.1 carry-over plus new 20.0 patches |
| `frameworks/opt/telephony` | `lineage-20.0` | yes | 17 | 3 | 8 | 4 | mixed: 19.1 carry-over plus new 20.0 patches |
| `hardware/broadcom/nfc` | `lineage-20.0` | no | - | - | 0 | 0 | missing from current checkout; see missing-project section |
| `hardware/interfaces` | `lineage-20.0` | yes | 18 | 0 | 5 | 0 | 20.0-only or not recorded in 19.1 docs |
| `hardware/lineage/interfaces` | `lineage-20.0` | yes | 15 | 0 | 7 | 1 | mixed: 19.1 carry-over plus new 20.0 patches |
| `hardware/ril` | `lineage-20.0` | yes | 8 | 1 | 8 | 5 | mixed: 19.1 carry-over plus new 20.0 patches |
| `hardware/qcom/audio` | `lineage-20.0` | yes | 2 | 0 | 2 | 2 | all non-merge patches already known from 19.1 docs |
| `hardware/qcom/display` | `lineage-20.0` | yes | 52 | 149 | 50 | 40 | mixed: 19.1 carry-over plus new 20.0 patches |
| `hardware/qcom/media` | `lineage-20.0` | yes | 22 | 120 | 22 | 22 | all non-merge patches already known from 19.1 docs |
| `hardware/qcom-caf/msm8974/audio` | `lineage-20.0-caf-msm8974` | no | - | - | 0 | 0 | missing from current checkout; see missing-project section |
| `hardware/qcom-caf/msm8974/display` | `lineage-20.0-caf-msm8974` | no | - | - | 0 | 0 | missing from current checkout; see missing-project section |
| `hardware/qcom-caf/msm8974/media` | `lineage-20.0-caf-msm8974` | no | - | - | 0 | 0 | missing from current checkout; see missing-project section |
| `hardware/qcom-caf/wlan` | `lineage-20.0-caf` | yes | 9 | 0 | 2 | 0 | 20.0-only or not recorded in 19.1 docs |
| `packages/apps/Nfc` | `lineage-20.0` | yes | 20 | 4 | 13 | 9 | evaluated, then reverted locally for aries because the device has no NFC |
| `packages/inputmethods/LatinIME` | `lineage-20.0` | yes | 11 | 0 | 3 | 3 | all non-merge patches already known from 19.1 docs |
| `packages/modules/adb` | `lineage-20.0` | yes | 2 | 1 | 1 | 1 | all non-merge patches already known from 19.1 docs |
| `packages/modules/Bluetooth` | `lineage-20.0` | yes | 6 | 21 | 1 | 0 | 20.0-only or not recorded in 19.1 docs |
| `packages/modules/Connectivity` | `lineage-20.0` | yes | 8 | 5 | 4 | 0 | 20.0-only or not recorded in 19.1 docs |
| `packages/modules/NetworkStack` | `lineage-20.0` | yes | 2 | 0 | 2 | 0 | 20.0-only or not recorded in 19.1 docs |
| `packages/modules/Wifi` | `lineage-20.0` | yes | 11 | 4 | 1 | 0 | 20.0-only or not recorded in 19.1 docs |
| `system/bpf` | `lineage-20.0` | yes | 2 | 0 | 2 | 0 | 20.0-only or not recorded in 19.1 docs |
| `system/core` | `lineage-20.0` | yes | 17 | 0 | 4 | 1 | mixed: 19.1 carry-over plus new 20.0 patches |
| `system/netd` | `lineage-20.0` | yes | 5 | 0 | 3 | 1 | mixed: 19.1 carry-over plus new 20.0 patches |
| `system/sepolicy` | `lineage-20.0` | yes | 19 | 0 | 7 | 4 | mixed: 19.1 carry-over plus new 20.0 patches |
| `system/tools/dtbtool` | `lineage-20.0` | no | - | - | 0 | 0 | missing from current checkout; see missing-project section |
| `vendor/lineage` | `lineage-20.0` | yes | 36 | 4 | 12 | 1 | mixed: 19.1 carry-over plus new 20.0 patches |
| `vendor/qcom/opensource/power` | `lineage-20.0` | yes | 2 | 0 | 1 | 0 | 20.0-only or not recorded in 19.1 docs |

## Carry-over From 19.1

The following major 19.1 LOSUL groups are present again in LOSUL 20.0 by commit-title match:

- Runtime / low-kernel: `art` memfd, `bionic` target SDK override / hosts cache / pre-P mutex / jemalloc switch, `external/jemalloc_new`, `external/perfetto`, `packages/modules/adb`, parts of `system/netd` and `system/sepolicy`.
- Camera HAL1 / media: many `frameworks/av` HAL1, legacy `CameraSource`, QCOM_BSP_LEGACY, `frameworks/base` HAL1 shim / feature extensions, `system/core` camera feature extensions, and `vendor/lineage` camera soong defaults.
- Radio / telephony: `frameworks/opt/telephony` regular poll state, 2G signal, invalid subId guard, simactivation; `hardware/ril` legacy RIL v6/v8/v9 and command header overlay support.
- QCOM legacy HALs: `hardware/qcom/audio`, `hardware/qcom/display`, and `hardware/qcom/media` contain the same msm8974/msm8084/msm8960 legacy build and runtime patch families listed in the 19.1 necessary diff set.
- Optional NXP NFC: LOSUL `packages/apps/Nfc` contains the 19.1 NXP stack restoration series plus Android 13-specific follow-ups. This is device-specific and was reverted locally for aries because aries has no NFC hardware.

## New Or Not Recorded In 19.1

Important LOSUL 20.0 additions not covered by the 19.1 migration docs:

- `vendor/lineage`: restores removed product flags such as `TARGET_HAS_MEMFD_BACKPORT`, `TARGET_PROCESS_SDK_VERSION_OVERRIDE`, `TARGET_HAS_LEGACY_CAMERA_HAL1`, `TARGET_USES_QCOM_BSP_LEGACY`, `TARGET_SPECIFIC_CAMERA_PARAMETER_LIBRARY`, `TARGET_NEEDS_NETD_DIRECT_CONNECT_RULE`, `TARGET_DISABLE_POSTRENDER_CLEANUP`, plus pre-UM QCOM support.
- BPF-less / old-kernel support expanded beyond 19.1: `frameworks/libs/net`, `packages/modules/Connectivity`, `packages/modules/NetworkStack`, `system/bpf`, `system/netd`, and `system/core` add no-BPF and cgroup-v1/cgroup-v2 compatibility handling.
- Android 13 camera regressions are reverted in bulk: `frameworks/av` and `frameworks/base` revert override-to-portrait, stream use-case, slowJpegMode, PreviewFrameSpacer, Blob header, camera injection, readout timestamp, and related camera service changes.
- Audio HAL 2.0 support is restored through `frameworks/av` and `hardware/interfaces`.
- `frameworks/base` adds cgroup v1 freezer compatibility and disables some modern UI/rendering behaviors by default; not all of these are strictly old-device bringup patches.
- `frameworks/native` includes SurfaceFlinger/libgui/libbinder compatibility and performance patches; only the SurfaceFlinger cleanup/backpressure subset overlaps with 19.1 docs.
- `hardware/lineage/interfaces` has Android 13 fixes for legacy Wi-Fi HIDL and old camera interface buildability.
- `packages/modules/Bluetooth`, `packages/modules/Wifi`, `hardware/qcom-caf/wlan`, and `vendor/qcom/opensource/power` have small legacy-device-specific additions.
- `build/soong` is replaced in the LOSUL main manifest, but it is not listed in `snippets/losul.xml`; it should be checked separately before any migration.

## Local Port Decisions

- `packages/apps/Nfc`: initially ported LOSUL's legacy NXP NFC stack, but aries has no NFC hardware. The port introduced an unconditional legacy `nxp/jni/Android.mk` module, `libnfc_jni`, which depends on missing legacy `libnfc`/NXP stack pieces and breaks even `mka bootimage` during Make parsing. The local `packages/apps/Nfc` repository was reset back to original LineageOS 20.0 (`m/lineage-20.0`). Do not port the LOSUL NFC series for aries unless NFC hardware support is intentionally added together with the matching legacy NXP dependencies.

## Missing Projects In Current Tree

These LOSUL manifest projects do not exist in this local 20.0 checkout:

| Path | LOSUL branch | Upstream comparison | Notes |
|---|---|---|---|
| `device/qcom/sepolicy-legacy` | `lineage-20.0-legacy` | LOSUL +637, upstream +1666 | comparison is noisy because current checkout has no matching project path |
| `external/connectivity` | `lineage-20.0` | no matching LineageOS branch fetched | LOSUL-only or absent from original LineageOS 20.0 manifest/branches |
| `hardware/broadcom/nfc` | `lineage-20.0` | no matching LineageOS branch fetched | LOSUL-only or absent from original LineageOS 20.0 manifest/branches |
| `hardware/qcom-caf/msm8974/audio` | `lineage-20.0-caf-msm8974` | no matching LineageOS branch fetched | LOSUL-only or absent from original LineageOS 20.0 manifest/branches |
| `hardware/qcom-caf/msm8974/display` | `lineage-20.0-caf-msm8974` | no matching LineageOS branch fetched | LOSUL-only or absent from original LineageOS 20.0 manifest/branches |
| `hardware/qcom-caf/msm8974/media` | `lineage-20.0-caf-msm8974` | no matching LineageOS branch fetched | LOSUL-only or absent from original LineageOS 20.0 manifest/branches |
| `system/tools/dtbtool` | `lineage-20.0` | no matching LineageOS branch fetched | LOSUL-only or absent from original LineageOS 20.0 manifest/branches |

## Practical Migration Order

Recommended order if porting into this `lineage-20.0` tree:

1. Runtime/build flags first: `vendor/lineage`, `art`, `bionic`, `external/jemalloc_new`, `external/perfetto`, `packages/modules/adb`. These provide the conditionals and allocator/syscall behavior that other patches assume.
2. Low-kernel BPF/cgroup path: `frameworks/libs/net`, `packages/modules/Connectivity`, `packages/modules/NetworkStack`, `system/bpf`, `system/core`, `system/netd`, `system/sepolicy`. This is broader in 20.0 than in 19.1.
3. Camera HAL1 stack: `frameworks/av`, `frameworks/base`, `hardware/interfaces`, `hardware/lineage/interfaces`, `system/core`, `vendor/lineage`. Expect conflicts because LOSUL reverts many Android 13 camera framework changes.
4. Radio/Wi-Fi/Bluetooth: `frameworks/opt/telephony`, `hardware/ril`, `hardware/lineage/interfaces`, `packages/modules/Wifi`, `packages/modules/Bluetooth`, `hardware/qcom-caf/wlan`.
5. QCOM legacy HALs remain device-specific, matching the 19.1 migration record. For aries/msm8960, prefer importing the msm8960 CAF HAL repos already used in 19.1 rather than blindly taking msm8974 LOSUL paths. Skip LOSUL NXP NFC for aries because the device has no NFC hardware.

## Caveats

- A title match to 19.1 means the same patch family appears in LOSUL 20.0; it does not guarantee it applies cleanly to this local checkout.
- Current-ahead counts are not revert instructions. They usually represent upstream LineageOS/AOSP security or maintenance commits that LOSUL did not merge.
- Missing project analysis is less precise because there is no local project HEAD to compare against.
