# LOSUL compatibility migration record

Date: 2026-06-12

Source manifest:

- `/home/guaiyihu/下载/android/snippets/losul.xml`
- Source branches are from `LineageOS-UL/*`, mostly `lineage-19.1`.

Target tree:

- `/home/guaiyihu/Android/lineage-19.1`
- Target local branch: `lineage-19.1` in each touched repository.

## Scope

This record covers the LOSUL compatibility patches migrated into the local LineageOS 19.1 checkout.

Whole-repository bootstrap commits were intentionally ignored, including commits titled like:

- `Initial commit`
- `import sources`
- `import minimal sources`
- `mimimal initial ...`
- `Snap for ...`
- `Merge ...`

The following groups were not migrated in this pass:

- `04-qcom-legacy-audio-display-media.diff`
- `05-optional-nxp-nfc.diff`

Missing repositories from `losul.xml` were also left untouched.

## User-Applied Runtime Patches

The following patches were already cherry-picked manually before the later migration pass.

### art

- `e2c0e7664c` art: Conditionally remove version check for memfd_create()

Local result:

- `837ba293a1` art: Conditionally remove version check for memfd_create()

### bionic

- `ccad47bb7` Implement per-process target SDK version override.
- `955a47799` bionic: Squash of pre-P mutex behavior restoration
- `61206352d` bionic: Make libstdc++ as product_available
- `23ba9e175` Revert "Add ability to build scudo-free 32-bit libc variant."
- `1f383abed` Switch to jemalloc memory allocator

Local results:

- `24fcbf121` Implement per-process target SDK version override.
- `2deabbb85` bionic: Squash of pre-P mutex behavior restoration
- `3062b259d` bionic: Make libstdc++ as product_available
- `fdba68e99` Revert "Add ability to build scudo-free 32-bit libc variant."
- `76a9852b8` Switch to jemalloc memory allocator

### external/jemalloc_new

- `ec3a405f` jemalloc: Always assume overcommitting memory
- `ba3ae7cb` jemalloc: Disable config parsing altogether
- `afdf1d87` jemalloc: Remove THP support

Local results:

- `6278f7dc` jemalloc: Always assume overcommitting memory
- `f6bbd2f5` jemalloc: Disable config parsing altogether
- `688f282a` jemalloc: Remove THP support

## Migrated Patches

### external/perfetto

- `768816440b` perfetto: Conditionally remove version check for memfd_create()

Local result:

- `87ab47c961` perfetto: Conditionally remove version check for memfd_create()

### packages/modules/adb

- `614f92cf` adb: Bring back support for legacy FunctionFS

Local result:

- `fbd885a8` adb: Bring back support for legacy FunctionFS

### system/bpf

- `8a936bb` Ignore bpf errors for < 4.9 kernels

Local result:

- `7ebf4a2` Ignore bpf errors for < 4.9 kernels

### system/netd

- `e3c9266d` Ignore netd errors for < 4.9 kernels
- `ae1f1bfc` netd: Allow devices to force-add directly-connected routes

Local results:

- `0cdec33d` Ignore netd errors for < 4.9 kernels
- `91aae185` netd: Allow devices to force-add directly-connected routes

### system/sepolicy

- `e1ca7e899` Fix storaged access to /sys/block/mmcblk0/stat after 48027a00
- `9c0571a0b` sepolicy: Treat proc-based DT fstab the same and sys-based
- `fb4121f8b` Allow init to write to /proc/cpu/alignment
- `b250c4eb4` sepolicy: allow recovery to operate devpts and kmsg
- `f8ad2c601` sepolicy: Add sdcard_posix_contextmount_type attribute
- `b566931c7` sepolicy: Add sdcard_posix_contextmount_type attribute to API 32
- `9cb71dc2c` sepolicy: Partial revert Add sdcard_posix_contextmount_type attribute

Local results:

- `5cd416417` Fix storaged access to /sys/block/mmcblk0/stat after 48027a00
- `e7d787fef` sepolicy: Treat proc-based DT fstab the same and sys-based
- `801fef9c3` Allow init to write to /proc/cpu/alignment
- `e7c555345` sepolicy: Add sdcard_posix_contextmount_type attribute
- `e641f28cb` sepolicy: Partial revert Add sdcard_posix_contextmount_type attribute

Notes:

- `b250c4eb4` was empty/equivalent on the target tree and was skipped.
- `b566931c7` was empty/equivalent on the target tree and was skipped.

### frameworks/av

- `79733533ce` Camera: Restore camera HALv1 support [1/2]
- `84ee41c1db` camera: Don't segfault if we get a NULL parameter
- `be93212752` libstagefright: Support YVU420SemiPlanar camera format
- `71cc369eb2` stagefright: omx: Don't signal dataspace change on legacy QCOM
- `b96ace1d3d` stagefright: ACodec: Resolve empty vendor parameters usage
- `6f71d0bb73` libstagefright: Free buffers on observer died
- `f1be8939ae` libstagefright: use 64-bit usage for native_window_set_usage
- `d19c10ed99` camera: include: Don't override possible overlayed header
- `e9ee8f742d` camera/media: Support legacy HALv1 camera in mediaserver
- `5ce23e6232` Camera: check metadata type before releasing frame
- `e9a946e82f` libstagefright: Fix memory leak due to lock timeout
- `1e082c2671` camera: Allow devices to load custom CameraParameter code
- `8df4172632` Camera: Add support for preview frame fd
- `aaf62f6692` stagefright: add changes related to high-framerates in CameraSource
- `669e5afcfe` libcameraservice: Don't pass NULL args on setCallbacks call
- `9aac364865` Revert "Remove support for audio HAL V2 from the framework"
- `baeb6a7c70` Camera: Add extensions to CameraClient
- `1220f837bc` libstagefright: Free buffers on observer died
- `72b1a73cf8` Avoid read out of bounds
- `0bba0e3288` Fix Out of Bounds read in TextDescriptions.cpp
- `6c0869071d` Enable legacy adaptive playback for QCOM_BSP_LEGACY

Local results:

- `b8ecb00e44` Enable legacy adaptive playback for QCOM_BSP_LEGACY
- `320b71bd56` libstagefright: Free buffers on observer died
- `99edcab386` Camera: Add extensions to CameraClient
- `73502148f5` Revert "Remove support for audio HAL V2 from the framework"
- `5407ac8820` libcameraservice: Don't pass NULL args on setCallbacks call
- `72a77502f5` stagefright: add changes related to high-framerates in CameraSource
- `987f00cef9` Camera: Add support for preview frame fd
- `1d9e23ea8c` camera: Allow devices to load custom CameraParameter code
- `c1ae022c1b` libstagefright: Fix memory leak due to lock timeout
- `5186904690` Camera: check metadata type before releasing frame
- `daeaa0504f` camera/media: Support legacy HALv1 camera in mediaserver
- `dbe4ea25d0` camera: include: Don't override possible overlayed header

Notes:

- `72b1a73cf8` was empty/equivalent on the target tree and was skipped.
- `0bba0e3288` was empty/equivalent on the target tree and was skipped.
- `d10225eff7` was added later after checking final LOSUL net differences.

Conflict resolution:

- `services/camera/libcameraservice/Android.bp`
- Final LOSUL state does not keep `qti_camera_device_defaults`; that defaults module was introduced by an intermediate commit and later reverted.
- `qti_camera_device_defaults` was removed locally in `96a0544b45` to match LOSUL final state and avoid an undefined Soong defaults dependency.
- `no_cameraserver_defaults` remains in `libcameraservice` defaults.

Follow-up local results:

- `96a0544b45` camera: Drop stale qti camera defaults
- `483adbc551` nuplayer: Avoid crash when codec fails to load

Remaining `frameworks/av` net differences against LOSUL final branch are from target-side upstream/security commits that LOSUL does not contain, not from LOSUL compatibility patches:

- `8ad4e1d710` Fix vulnerability in drmserver
- `ea6f8806ba` [RESTRICT AUTOMERGE] Validate full attr chain for recording
- `d6e2bbb487` [RESTRICT AUTOMERGE] Move AudioRecordClient out of AudioPolicyService
- `8bccf44526` mediandk: clean up AMediaCodec_getInput/OutputBuffer semantics

These were intentionally not reverted.

### frameworks/base

- `543a7ee8c187` Camera: Restore camera HALv1 support [2/2]
- `fb2891b561fe` Camera: Add feature extensions
- `6c68edbb746b` CameraServiceProxy: Loosen UID check conditionally

Local results:

- `23f78cc4ac3d` Camera: Restore camera HALv1 support [2/2]
- `57b205584a16` Camera: Add feature extensions
- `74cb54982023` CameraServiceProxy: Loosen UID check conditionally

Conflict resolution:

- `core/java/android/hardware/camera2/utils/SurfaceUtils.java`
- Kept HAL1 migration to `LegacyCameraDevice`.
- Preserved the target tree's privileged app high-speed surface check bypass using `persist.vendor.camera.privapp.list`.
- Removed obsolete native declarations from the old `SurfaceUtils` implementation.

### system/core

- `b2e4ef672a` Camera: Add feature extensions

Local result:

- `09942e3a96` Camera: Add feature extensions

### vendor/lineage

- `5b77ff27` soong: Update camera_in_mediaserver_defaults

Local result:

- `20054a56` soong: Update camera_in_mediaserver_defaults

### frameworks/opt/telephony

- `e848271759` Avoid SubscriptionManager#getUriForSubscriptionId calls with invalid subIds
- `2b6d45d435` 2G wants proper signal strength too
- `45ba039613` telephony: Squashed support for simactivation feature
- `215541e05b` Telephony: Add option for using regular poll state for airplane mode

Local results:

- `7bf5d01892` Avoid SubscriptionManager#getUriForSubscriptionId calls with invalid subIds
- `a8066dd6eb` 2G wants proper signal strength too
- `65bdf31e6f` telephony: Squashed support for simactivation feature
- `8f057790be` Telephony: Add option for using regular poll state for airplane mode

### hardware/ril

- `f2d2bab` libril: Bounds check s_commands
- `24c0cb7` libril: Fix manual network selection with old modem
- `4c02101` libril: Restore support for RIL v6, v8 and v9 stacks
- `4979b04` FR51015: Tuning of Binder buffer for rild.
- `f455917` Make RIL command headers overlayable by devices.

Local results:

- `9fa1112` libril: Bounds check s_commands
- `cfdb83e` libril: Fix manual network selection with old modem
- `3076c24` libril: Restore support for RIL v6, v8 and v9 stacks
- `3396908` FR51015: Tuning of Binder buffer for rild.
- `5a1068b` Make RIL command headers overlayable by devices.

### hardware/lineage/interfaces

- `2023118` wifi: 1.0-legacy: Add provision to create/remove dynamic interface(s).

Local result:

- `1ccf4fe` wifi: 1.0-legacy: Add provision to create/remove dynamic interface(s).

## Current Branch State

The following repositories were checked out to local branch `lineage-19.1` and ended clean after migration:

- `art`
- `bionic`
- `external/jemalloc_new`
- `external/perfetto`
- `packages/modules/adb`
- `system/bpf`
- `system/netd`
- `system/sepolicy`
- `frameworks/av`
- `frameworks/base`
- `system/core`
- `vendor/lineage`
- `frameworks/opt/telephony`
- `hardware/ril`
- `hardware/lineage/interfaces`

## Xiaomi Device Tree Import

Date: 2026-06-12

Source tree:

- `/home/guaiyihu/Android/lineage-18.1`

Target tree:

- `/home/guaiyihu/Android/lineage-19.1`

The following Xiaomi repositories were copied from the LineageOS 18.1 tree into the 19.1 tree with full `.git` history preserved, then checked out to new local branch `lineage-19.1`:

- `device/xiaomi/aries` at `240be15`
- `device/xiaomi/msm8960-common` at `9e6783b`
- `vendor/xiaomi/aries` at `2c20353`
- `vendor/xiaomi/msm8960-common` at `d0b9fdd`
- `kernel/xiaomi/aries` at `536bed616dc`

These repositories were copied as independent git working trees. They were not added through `repo sync` in this pass.

## MSM8960 CAF HAL Import

The LineageOS 18.1 manifest defines msm8960 CAF HAL repositories as separate projects:

- `hardware/qcom-caf/msm8960/audio`
- `hardware/qcom-caf/msm8960/display`
- `hardware/qcom-caf/msm8960/media`

These were not imported as a single flat directory. To preserve commit history, each HAL was copied as its own git repository and checked out to local branch `lineage-19.1-caf-8960`.

The source `.git` entries were repo-managed symlinks into the 18.1 `.repo/projects` directory. During import they were dereferenced and copied into real `.git` directories in the 19.1 tree, so the imported repositories do not depend on the 18.1 checkout.

Imported repositories:

- `hardware/qcom-caf/msm8960/audio` at `7d62e7d4cc`
- `hardware/qcom-caf/msm8960/display` at `51325414db`
- `hardware/qcom-caf/msm8960/media` at `a6a907091`

The top-level pickup file was also copied:

- `hardware/qcom-caf/msm8960/Android.mk`

Rationale:

- Keep `audio`, `display`, and `media` history separate, matching the Lineage CAF project layout.
- Avoid a history-less snapshot commit for the whole `hardware/qcom-caf/msm8960` directory.
- Use a 19.1 branch name that follows existing Lineage CAF branch naming: `lineage-19.1-caf-8960`.

## Auxiliary Reports

Generated during analysis:

- `/tmp/losul_existing_compare.md`
- `/tmp/losul_nonmerge_commit_contents.md`
- `/tmp/losul_necessary_diffs/README.md`

## Aries Camera HAL1 Shim Runtime Note

Date: 2026-06-13

Observed issue:

- Camera2 sometimes switches to the front camera UI state but still opens the rear camera.
- Preview can appear as a 4:3 frame (`960x720`) inside the portrait UI instead of using a 16:9 preview path.

Important evidence:

- When broken, `dumpsys media.camera` showed corrupted cached static info:
  - `device@1.0/legacy/0`: `Facing: Back`, `Orientation: 0`
  - `device@1.0/legacy/1`: `Facing: Front`, `Orientation: 75`
- The HAL itself still enumerated the kernel/media-controller data correctly:
  - camera 0: back, `sensor_mount_angle: 90`
  - camera 1: front, `sensor_mount_angle: 270`
- After a real `cameraserver` restart, `dumpsys media.camera` returned to the expected values:
  - `device@1.0/legacy/0`: `Facing: Back`, `Orientation: 90`
  - `device@1.0/legacy/1`: `Facing: Front`, `Orientation: 270`
- Opening Camera2 after that still used `CameraId{Api2='0',Api1:0}` for the current back camera state and configured:
  - picture: `3264x2448`
  - preview: `960x720`

Temporary recovery:

```sh
adb shell killall cameraserver
```

`init` should restart `cameraserver` automatically. Verify with:

```sh
adb shell pidof cameraserver
adb shell dumpsys media.camera
```

Interpretation:

- Kernel camera probe order and HAL media-controller enumeration are not the root cause of the corrupted `0/75` static info.
- The failure appears to be runtime state or cache pollution in the Android 12 camera provider / HAL1 legacy shim path.
- The Lineage legacy HIDL provider under `hardware/lineage/interfaces/camera` is not active in the current build. The current product packages use:
  - `android.hardware.camera.provider@2.4-impl`
  - `camera.device@1.0-impl`
- The Lineage legacy HIDL implementation mainly changes old HAL callback handling; it does not directly fix camera ID selection or preview aspect ratio.

HAL-only follow-up candidates:

- Make `QualcommCamera2.cpp` / `QCameraHAL.cpp` return stable camera info for aries:
  - camera 0: back, orientation 90
  - camera 1: front, orientation 270, or a test override if front transform crashes
- Prefer 16:9 picture and preview sizes in the HAL parameter path:
  - prefer `3264x1836` or `1920x1080` for picture
  - prefer `1280x720` for preview
- Avoid changing Camera2 app or framework code for this issue unless explicitly allowed later.
