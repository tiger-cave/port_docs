# LOSUL necessary diff set

## 01-runtime-low-kernel-adb-sepolicy.diff
### art
- e2c0e7664c art: Conditionally remove version check for memfd_create()
### bionic
- ccad47bb7 Implement per-process target SDK version override.
- 955a47799 bionic: Squash of pre-P mutex behavior restoration
- 61206352d bionic: Make libstdc++ as product_available
- 23ba9e175 Revert "Add ability to build scudo-free 32-bit libc variant."
- 1f383abed Switch to jemalloc memory allocator
### external/jemalloc_new
- ec3a405f jemalloc: Always assume overcommitting memory
- ba3ae7cb jemalloc: Disable config parsing altogether
- afdf1d87 jemalloc: Remove THP support
### external/perfetto
- 768816440b perfetto: Conditionally remove version check for memfd_create()
### packages/modules/adb
- 614f92cf adb: Bring back support for legacy FunctionFS
### system/bpf
- 8a936bb Ignore bpf errors for < 4.9 kernels
### system/netd
- e3c9266d Ignore netd errors for < 4.9 kernels
- ae1f1bfc netd: Allow devices to force-add directly-connected routes
### system/sepolicy
- e1ca7e899 Fix storaged access to /sys/block/mmcblk0/stat after 48027a00
- 9c0571a0b sepolicy: Treat proc-based DT fstab the same and sys-based
- fb4121f8b Allow init to write to /proc/cpu/alignment
- b250c4eb4 sepolicy: allow recovery to operate devpts and kmsg
- f8ad2c601 sepolicy: Add sdcard_posix_contextmount_type attribute
- b566931c7 sepolicy: Add sdcard_posix_contextmount_type attribute to API 32
- 9cb71dc2c sepolicy: Partial revert Add sdcard_posix_contextmount_type attribute
## 02-camera-hal1-media-framework.diff
### frameworks/av
- 79733533ce Camera: Restore camera HALv1 support [1/2]
- 84ee41c1db camera: Don't segfault if we get a NULL parameter
- be93212752 libstagefright: Support YVU420SemiPlanar camera format
- 71cc369eb2 stagefright: omx: Don't signal dataspace change on legacy QCOM
- b96ace1d3d stagefright: ACodec: Resolve empty vendor parameters usage
- 6f71d0bb73 libstagefright: Free buffers on observer died
- f1be8939ae libstagefright: use 64-bit usage for native_window_set_usage
- d19c10ed99 camera: include: Don't override possible overlayed header
- e9ee8f742d camera/media: Support legacy HALv1 camera in mediaserver
- 5ce23e6232 Camera: check metadata type before releasing frame
- e9a946e82f libstagefright: Fix memory leak due to lock timeout
- 1e082c2671 camera: Allow devices to load custom CameraParameter code
- 8df4172632 Camera: Add support for preview frame fd
- aaf62f6692 stagefright: add changes related to high-framerates in CameraSource
- 669e5afcfe libcameraservice: Don't pass NULL args on setCallbacks call
- 9aac364865 Revert "Remove support for audio HAL V2 from the framework"
- baeb6a7c70 Camera: Add extensions to CameraClient
- 1220f837bc libstagefright: Free buffers on observer died
- 72b1a73cf8 Avoid read out of bounds
- 0bba0e3288 Fix Out of Bounds read in TextDescriptions.cpp
- 6c0869071d Enable legacy adaptive playback for QCOM_BSP_LEGACY
### frameworks/base
- 543a7ee8c187 Camera: Restore camera HALv1 support [2/2]
- fb2891b561fe Camera: Add feature extensions
- 6c68edbb746b CameraServiceProxy: Loosen UID check conditionally
### system/core
- b2e4ef672a Camera: Add feature extensions
### vendor/lineage
- 5b77ff27 soong: Update camera_in_mediaserver_defaults
## 03-radio-telephony-wifi-legacy.diff
### frameworks/opt/telephony
- e848271759 Avoid SubscriptionManager#getUriForSubscriptionId calls with invalid subIds
- 2b6d45d435 2G wants proper signal strength too
- 45ba039613 telephony: Squashed support for simactivation feature
- 215541e05b Telephony: Add option for using regular poll state for airplane mode
### hardware/ril
- f2d2bab libril: Bounds check s_commands
- 24c0cb7 libril: Fix manual network selection with old modem
- 4c02101 libril: Restore support for RIL v6, v8 and v9 stacks
- 4979b04 FR51015: Tuning of Binder buffer for rild.
- f455917 Make RIL command headers overlayable by devices.
### hardware/lineage/interfaces
- 2023118 wifi: 1.0-legacy: Add provision to create/remove dynamic interface(s).
## 04-qcom-legacy-audio-display-media.diff
### hardware/qcom/audio
- 606c447035 audio: Make CVD version retrieval nonfatal with ACDB v1
- fb16934aeb Revert "msm8x74: remove from top level makefile"
### hardware/qcom/display
- 2fd429cb5 msm8996: gralloc1: Allow sign conversion errors for kernel headers
- 8ae7c297f hwc: msm8084: Set ioprio for vsync thread
- 83acd6245 msm8084: Include what we use.
- 2e4e04ab7 msm8084: Use libhwui.so instead of libskia.so
- af9376942 msm8084: Add additional build flags to avoid errors
- bd65fa21e msm8084: display: Don't use gnu-oldstyle field designators
- bbbf159db msm8084: Use generated kernel headers
- c7ca36054 hwcomposer: Work around overzealous fortify checks
- 3b61fab67 libmemtrack: Add open method for msm8084.memtrack
- ebbe161e1 Add missing includes.
- 52897eb0e Make memtrack build with the VNDK.
- f9be55ce3 Revert "msm8974: deprecate msm8974"
- f8f6aaa52 display: add TARGET_PROVIDES_LIBLIGHT
- 07a23c484 msm8960: copybit: Fix type conversion error for GCC 4.7
- 7eb178a03 msm8974: Move QCOM HALs to vendor partition
- fecf7c227 msm8974: hwcomposer: Fix regression in hwc_sync
- 9ce4672e3 msm8974: libgralloc: Fix adding offset to the mapped base address
- 866a0f553 msm8974: libexternal should depend on libmedia
- 58a3553ce display: msm8974: Use generated kernel headers
- 83ed3dc70 display: msm8974: Add -Wno-error to compile with global -Werror.
- 076462ab7 display: inform compilers of deliberate switch fallthrough
- 9c033ffa6 msm8974: Modify gralloc0 implementation
- bdbd7f258 msm8960/8974: hwc: Refactor of allowing virtual displays to HWC
- 5a34d51fd msm8960/8974: hwc: Iterate through numDisplays in reset function
- 841667cbd msm8960/8974/8084: Include string.h where it is necessary
- 65a13b512 msm8084: Deprecate usage of cutils/log.h
- 7c8b13971 Make hwc_vsync thread realtime
- b7b9f3e90 msm8084: Add display headers lib
- 818ef1566 msm8084: hwcomposer: fix some build  warnings
- 29fb1e50d msm8974: IQService: Allow more processes to access IPC
- 34e3c9906 msm8974: libmemtrack: Add open method for msm8974.memtrack
- d20166125 hwc: Validate display ID in hwc interfaces
- 4ec59d971 msm8974: Don't use gnu-oldstyle field designators
- 2591a3e3c msm8974: Deprecate usage of cutils/log.h
- 55cdc8e73 msm8974: libmemtrack: Fix compilation warnings
- 06e4589b5 msm8974: Add display headers lib
- a7cf3dab9 msm8974: Move everything to vendor
- e1dff6bfb msm8974: libexternal: Fix compilation error
### hardware/qcom/media
- 99fb95c27 media: Use generated kernel headers
- 81fecb903 Revert "msm8974: remove from top level makefile"
- b06dbd5ee mm-video: venc: Correct a typo in variable name
- 60488c3d3 media: vdec: Include nativebase headers
- 76b0c8cd2 media: drop byte typedef
- 35e6621c8 media: inform compilers of deliberate switch fallthrough
- 2ff3e348a media: Fix build warnings
- f1c2ddbf8 Fix build error
- 0e5e45eb3 msm8974: media: Include display headers
- b37dc126c msm8974: mm-video-v4l2: vdec: Remove DivxDrm Decrypt support
- a34298a69 msm8974: media: Add media headers lib
- 4c1c087bb msm8974: Fix build warning
- 8f2abf187 msm8974: Fix compiler warnings
- a80a1fb19 mm-video-legacy: venc: update allocation-size check for meta-buffer
- 1a810c54d mm-video: venc: Use correct flag for buffer index selection
- 56165d284 mm-video: venc: update color format in port-def
- a7438742c mm-video: vidc: Remove hardcoding of BufCountActual
- bb191439f mm-video-legacy: venc: update metadata-type used for HAL1 based  recording
- 0ba3e0d46 libstagefrighthw: Remove padding in encoder_nativehandle_buffer_type
- 8d090f218 Fix duplicated OMX.qcom.audio.decoder.aac entry
- bdbf39af9 msm8974: Silence log spam
- 075f70c24 msm8974: Move everything to vendor
## 05-optional-nxp-nfc.diff
### packages/apps/Nfc
- faec2076 NFC: Restore legacy NXP stack
- 89d55857 nxp: jni: Forward-port the stack sources
- 0827e98a nxp: NativeNfcManager: Implement missing inherited abstract methods
- 37cc663f nxp: jni: use proper nativehelper headers
- 5be443f4 nxp: jni: Remove unused variables and functions
- 0f041c13 nxp: jni: Implement AOSP P abstract methods
- f7803674 nxp: Q api updates
- 0f93232f nxp: Add support for Android 11 API changes
- 4579929a nxp: Add support for Android 12 API changes
