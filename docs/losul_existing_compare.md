# LOSUL vs current checkout commit differences

Base is each existing repository current `HEAD`; LOSUL is fetched into `refs/remotes/losul_compare/<path>` from `LineageOS-UL`. Missing paths are intentionally omitted from the detailed section.

## Summary

| Path | LOSUL ahead | Current ahead | Current HEAD | LOSUL HEAD |
|---|---:|---:|---|---|
| `art` | 3 | 98411 | `f192ca3ca279` | `e2c0e7664c1d` |
| `bionic` | 7 | 0 | `6e6ed4d6cd40` | `1f383abed28c` |
| `external/jemalloc_new` | 5 | 0 | `517ee63ccd3b` | `afdf1d8741db` |
| `external/perfetto` | 3 | 34387 | `90ce65714ac0` | `768816440b81` |
| `frameworks/av` | 41 | 4 | `8ad4e1d710fa` | `83fd5bcecf70` |
| `frameworks/base` | 44 | 107 | `5f6b8d6098f8` | `f4467403550e` |
| `frameworks/native` | 12 | 6 | `d9596a35d391` | `acc134abe724` |
| `frameworks/opt/telephony` | 4 | 2 | `5a6fad640313` | `215541e05b1a` |
| `hardware/lineage/interfaces` | 3 | 0 | `1a4cdcc71021` | `e0973f149ca9` |
| `hardware/ril` | 7 | 2196 | `decca067c5bc` | `f455917c22a1` |
| `hardware/qcom/audio` | 2 | 0 | `c23ba18f5fec` | `fb16934aebdd` |
| `hardware/qcom/display` | 42 | 110 | `bce1c8a57eb1` | `61afe404bdcc` |
| `hardware/qcom/media` | 22 | 96 | `900fdc81a13e` | `075f70c24c10` |
| `packages/inputmethods/LatinIME` | 10 | 0 | `e7667301e974` | `e218a71c0c92` |
| `packages/modules/adb` | 4 | 8441 | `ff1aa1f2309b` | `d37d905f6609` |
| `packages/apps/Nfc` | 12 | 3 | `6843411d7c04` | `d35765b96031` |
| `system/bpf` | 3 | 1111 | `bb1485f836d4` | `8a936bb877b9` |
| `system/core` | 5 | 0 | `1dd6bab94356` | `2fa0d41c7e8a` |
| `system/netd` | 2 | 0 | `bb0df47d330b` | `ae1f1bfcfa00` |
| `system/sepolicy` | 18 | 31936 | `3ad11c72adae` | `58c5a14336d0` |
| `vendor/lineage` | 12 | 3 | `48deacfcdcdd` | `41e277ea260a` |

## Skipped Missing Paths

- `device/qcom/sepolicy-legacy`
- `external/connectivity`
- `external/libnfc-nxp`
- `hardware/broadcom/nfc`
- `hardware/qcom-caf/msm8974/audio`
- `hardware/qcom-caf/msm8974/display`
- `hardware/qcom-caf/msm8974/media`
- `system/tools/dtbtool`

## Detailed Commits

### art

LOSUL: `LineageOS-UL/android_art` `refs/heads/lineage-19.1` -> `e2c0e7664c1de5efdb659bdd9787c1ada6b434db`
Current HEAD: `f192ca3ca279cadc41aecd225c6b4d555bce6360`
Ahead/behind: LOSUL +3, current +98411

Commits in `HEAD..LOSUL`:
- `9da36c978e` `9da36c978e6f8ec53b91901f9a118e15be35e6c4` 2022-04-22 Khalvat-M: Initial commit
- `81d3842213` `81d38422139cf7934c8193fa84aa4261a6ecaba6` 2022-04-22 Khalvat-M: minimal source of art
- `e2c0e7664c` `e2c0e7664c1de5efdb659bdd9787c1ada6b434db` 2019-09-24 Nicholas Lim: art: Conditionally remove version check for memfd_create()

Diffstat:
```
 README.md                | 1 +
 libartbase/Android.bp    | 5 ++++-
 libartbase/base/memfd.cc | 6 ++++++
 libartbase/base/memfd.h  | 3 +--
 4 files changed, 12 insertions(+), 3 deletions(-)
```

### bionic

LOSUL: `LineageOS-UL/android_bionic` `refs/heads/lineage-19.1` -> `1f383abed28ce60b73700250434c1b7488546655`
Current HEAD: `6e6ed4d6cd4081f0c755d2548a4752d9fcc157a2`
Ahead/behind: LOSUL +7, current +0

Commits in `HEAD..LOSUL`:
- `ccad47bb7` `ccad47bb7221627001965f695bc2788ca20ffc67` 2018-08-29 Danny Baumann: Implement per-process target SDK version override.
- `56e4ed04d` `56e4ed04d5f058601f906e7aa9eb9a725d170e8d` 2016-06-17 Tom Marshall: bionic: Sort and cache hosts file data for fast lookup
- `ec28f70b7` `ec28f70b7c1371e57d4566932c4ae9c4d92331ba` 2020-01-16 Tom Marshall: bionic: Support wildcards in cached hosts file
- `955a47799` `955a477992075aea647a312136484edb490a4faf` 2018-09-25 Ethan Chen: bionic: Squash of pre-P mutex behavior restoration
- `61206352d` `61206352debc3a3c4f6f80549311acdf02d64bad` 2021-11-26 Shubham Bhise: bionic: Make libstdc++ as product_available
- `23ba9e175` `23ba9e17544d65ec347e6c75aba08c3dfdb82c2d` 2022-11-26 z3DD3r: Revert "Add ability to build scudo-free 32-bit libc variant."
- `1f383abed` `1f383abed28ce60b73700250434c1b7488546655` 2021-03-20 Danny Lin: Switch to jemalloc memory allocator

Diffstat:
```
 libc/Android.bp                            |  51 +--
 libc/arch-x86_64/string/avx2-wmemset-kbl.S |   0
 libc/bionic/pthread_mutex.cpp              |  22 +-
 libc/dns/net/getaddrinfo.c                 |  10 +
 libc/dns/net/hosts_cache.c                 | 547 +++++++++++++++++++++++++++++
 libc/dns/net/hosts_cache.h                 |  23 ++
 libc/dns/net/sethostent.c                  |   7 +
 linker/Android.bp                          |   1 +
 linker/linker.cpp                          |  13 +-
 9 files changed, 620 insertions(+), 54 deletions(-)
```

### external/jemalloc_new

LOSUL: `LineageOS-UL/android_external_jemalloc_new` `refs/heads/lineage-19.1` -> `afdf1d8741db570a79528f7783036c81a0df37d8`
Current HEAD: `517ee63ccd3b2819ca8d6930d837b0ab1f54e3c2`
Ahead/behind: LOSUL +5, current +0

Commits in `HEAD..LOSUL`:
- `7da7a202` `7da7a2026c5b031df80e19d6c3de7042b157ce41` 2021-02-18 android-build-team Robot: Snap for 7152399 from 272ba2c4ea5cd6b704d905c6dcfc080fc5d88163 to sc-v2-release
- `6d4d27fd` `6d4d27fd2651ed114386b89c2d251b816a849460` 2021-02-21 android-build-team Robot: Snap for 7160059 from 517ee63ccd3b2819ca8d6930d837b0ab1f54e3c2 to sc-v2-release
- `ec3a405f` `ec3a405fc5490bcd546fe1ae52ad78784eb5973d` 2019-12-28 Park Ju Hyung: jemalloc: Always assume overcommitting memory
- `ba3ae7cb` `ba3ae7cb64401c60ce53616067271124426dbe39` 2019-10-14 Park Ju Hyung: jemalloc: Disable config parsing altogether
- `afdf1d87` `afdf1d8741db570a79528f7783036c81a0df37d8` 2019-10-14 Park Ju Hyung: jemalloc: Remove THP support

Diffstat:
```
 Android.bp                                         |  1 -
 include/jemalloc/internal/arena_stats.h            |  1 -
 include/jemalloc/internal/base_externs.h           |  5 +-
 include/jemalloc/internal/base_inlines.h           |  4 -
 include/jemalloc/internal/base_structs.h           |  4 -
 include/jemalloc/internal/base_types.h             | 26 ------
 include/jemalloc/internal/ctl.h                    |  1 -
 include/jemalloc/internal/jemalloc_internal_defs.h |  8 +-
 .../jemalloc/internal/jemalloc_internal_defs.h.in  |  6 --
 .../internal/jemalloc_internal_defs_host.h         |  6 --
 include/jemalloc/internal/pages.h                  | 15 ----
 include/jemalloc/internal/private_namespace.h      |  6 --
 include/jemalloc/internal/private_namespace_jet.h  |  6 --
 src/arena.c                                        |  5 +-
 src/base.c                                         | 98 +---------------------
 src/ctl.c                                          | 19 -----
 src/extent.c                                       |  3 -
 src/jemalloc.c                                     | 42 +---------
 src/pages.c                                        | 98 +---------------------
 src/stats.c                                        | 14 +---
 test/unit/base.c                                   | 24 ++----
 test/unit/mallctl.c                                |  2 -
 test/unit/pages.c                                  | 29 -------
 23 files changed, 20 insertions(+), 403 deletions(-)
```

### external/perfetto

LOSUL: `LineageOS-UL/android_external_perfetto` `refs/heads/lineage-19.1` -> `768816440b810a858600f0b0fa1efb5121ae93ef`
Current HEAD: `90ce65714ac0f62f2f1f0c01042c1b21de5caf57`
Ahead/behind: LOSUL +3, current +34387

Commits in `HEAD..LOSUL`:
- `ad2420ebdb` `ad2420ebdb136803e9a655c789b82663601c6524` 2022-04-22 Khalvat-M: Initial commit
- `4fddba9806` `4fddba9806b2db7bdfb9c57494aa32d0045921be` 2022-04-22 Khalvat-M: import minimal sources
- `768816440b` `768816440b810a858600f0b0fa1efb5121ae93ef` 2020-09-26 Wang Han: perfetto: Conditionally remove version check for memfd_create()

Diffstat:
```
 Android.bp                                     | 3 +++
 infra/ci/frontend/static/third_party/README.md | 1 -
 src/tracing/ipc/memfd.cc                       | 4 ++++
 src/tracing/ipc/posix_shared_memory.cc         | 9 +++++----
 4 files changed, 12 insertions(+), 5 deletions(-)
```

### frameworks/av

LOSUL: `LineageOS-UL/android_frameworks_av` `refs/heads/lineage-19.1` -> `83fd5bcecf703ee7b105d58c442c89fae0a8d494`
Current HEAD: `8ad4e1d710fab315ff7ce461eed1efa60f282828`
Ahead/behind: LOSUL +41, current +4

Commits in `HEAD..LOSUL`:
- `79733533ce` `79733533ce2a023c238cd6761d1870befb9623a0` 2021-10-28 Kyle Harrison: Camera: Restore camera HALv1 support [1/2]
- `44ea840bbe` `44ea840bbe86e53fea14219ee5603cea2fdc1cc1` 2017-05-11 Sauhard Pande: Camera: CameraHardwareInterface changes to support Extended FD
- `36ca5f0e12` `36ca5f0e12d2a7773db328e598f4f7e050ca2f4d` 2018-05-22 Mounika Reddy Tangirala: Camera: Miscellaneous fixes in QDataCallback and binder death scenarios.
- `8732693b8b` `8732693b8bb0d60833bca7e0692d6ae159bee9e1` 2021-10-27 Rashed Abdel-Tawab: camera: Only link and use vendor.qti.hardware.camera.device if specified
- `d10225eff7` `d10225eff7ddbc73f51c8d539c57a828b972fc42` 2015-12-15 Steve Kondik: nuplayer: Avoid crash when codec fails to load
- `84ee41c1db` `84ee41c1db5956e49ecd122daedd3ef05bca2818` 2013-05-01 Steve Kondik: camera: Don't segfault if we get a NULL parameter
- `be93212752` `be932127525327a1d21499c2f2674bbad08c237b` 2016-01-03 Ethan Chen: libstagefright: Support YVU420SemiPlanar camera format
- `71cc369eb2` `71cc369eb238c929d8c6f6d6ac9518f7195545d2` 2016-10-09 Arne Coucheron: stagefright: omx: Don't signal dataspace change on legacy QCOM
- `b96ace1d3d` `b96ace1d3df35e7c5e1d73dc9362f6c0d890bc10` 2017-12-31 Adrian DC: stagefright: ACodec: Resolve empty vendor parameters usage
- `6f71d0bb73` `6f71d0bb73ec3e88a53116c851777a85c4b14563` 2017-08-30 Manikanta Kanamarlapudi: libstagefright: Free buffers on observer died
- `f1be8939ae` `f1be8939ae3864b7abf3c65c82e979f2f39be34c` 2018-01-08 Milos Ratkovic: libstagefright: use 64-bit usage for native_window_set_usage
- `d19c10ed99` `d19c10ed995c827627be53efb59da9406ebd03dc` 2017-09-23 Bruno Martins: camera: include: Don't override possible overlayed header
- `e9ee8f742d` `e9ee8f742d1bf047aaf8272974994fd33857d33a` 2016-10-06 Simon Shields: camera/media: Support legacy HALv1 camera in mediaserver
- `5ce23e6232` `5ce23e6232b898d60bc9b3bdbad37911652a9f85` 2018-04-17 Milos Ratkovic: Camera: check metadata type before releasing frame
- `e9a946e82f` `e9a946e82f8d329bc1c49ef9e2664a6e9a5ab395` 2019-03-25 Priyanka Gujjula: libstagefright: Fix memory leak due to lock timeout
- `1e082c2671` `1e082c2671968a637e00bc99aa783e386ba4d648` 2020-10-15 Pig: camera: Allow devices to load custom CameraParameter code
- `8df4172632` `8df4172632a87aa51a964e8df56d1ced3849cddf` 2014-04-29 Susmitha Gummalla: Camera: Add support for preview frame fd
- `aaf62f6692` `aaf62f6692c7c69feed1fd3b5b772e3ac07a5d81` 2018-05-04 Paras Nagda: stagefright: add changes related to high-framerates in CameraSource
- `669e5afcfe` `669e5afcfe0aa03d7e8694b6ed7827b22593a033` 2017-09-17 Shilin Victor: libcameraservice: Don't pass NULL args on setCallbacks call
- `9aac364865` `9aac364865ccd00e2877c754ec24b81653111545` 2022-02-12 TARKZiM: Revert "Remove support for audio HAL V2 from the framework"
- `baeb6a7c70` `baeb6a7c70170471636d7350d70aa73671fde1cb` 2015-07-08 Shuzhen Wang: Camera: Add extensions to CameraClient
- `1220f837bc` `1220f837bce2c3e6e277967519ded8329edc6423` 2017-08-30 Manikanta Kanamarlapudi: libstagefright: Free buffers on observer died
- `72b1a73cf8` `72b1a73cf8c5ac258920c050686d8660ff4ec3d7` 2022-05-19 Santiago Seifert: Avoid read out of bounds
- `9fa0c89b2e` `9fa0c89b2e9b5f296e230e759027929ef538f2e3` 2022-09-06 Khalvat-M: Revert "camera: Only link and use vendor.qti.hardware.camera.device if specified"
- `dbf850bb98` `dbf850bb980f759f4ae36a02512cd998b5f4ff5f` 2022-09-06 Khalvat-M: Revert "Camera: Miscellaneous fixes in QDataCallback and binder death scenarios."
- `a92cd22cea` `a92cd22ceac3d9422217ae76eccb0f8d6c12cc9d` 2022-09-06 Khalvat-M: Revert "Camera: CameraHardwareInterface changes to support Extended FD"
- `0bba0e3288` `0bba0e3288b676f36e438f750e4b56c1b1391f1a` 2022-06-20 Iván Budnik: Fix Out of Bounds read in TextDescriptions.cpp
- `5fa2f976f4` `5fa2f976f4afb0da886e03540fe937fcfaceaf9d` 2022-11-20 z3DD3r: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `e33438f50b` `e33438f50b8854f27337e7fa143ba40c19bddc9c` 2022-12-14 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `a2cbd492a8` `a2cbd492a8e2bea0053eaf524157f246af711b14` 2023-02-19 Dmitry Gruzd: Merge branch 'LineageOS:lineage-19.1' into lineage-19.1
- `6c0869071d` `6c0869071db4a89787ff497e838bcc9415fd0904` 2020-01-04 Arne Coucheron: Enable legacy adaptive playback for QCOM_BSP_LEGACY
- `d71d2fdaea` `d71d2fdaea88d5447fcad3209febfc5b1b616821` 2023-03-25 Dmitry Gruzd: Merge branch 'LineageOS:lineage-19.1' into lineage-19.1
- `7c51b23b04` `7c51b23b0489c960e9409733d2b22a2d7940521e` 2023-06-11 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `30fdb404c7` `30fdb404c7df8caf200e11998f101cc8350f9957` 2023-07-11 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `96cbe2b537` `96cbe2b5372793d3773e8d403f7f795339973de7` 2023-09-18 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `09a2e84387` `09a2e84387164e5274a1cd7365808aa75dd2996e` 2023-11-15 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `27328daead` `27328daeadeb9ec3414d17f673937c117fe41b19` 2023-12-15 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `80e5488b9f` `80e5488b9f9203297e9d96ac12afeb8917e555ce` 2024-02-24 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `fd17a9fa73` `fd17a9fa73ea164f015896a6dbc5ff7068a23362` 2024-03-16 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `e596d92184` `e596d92184c79607c1c32486e6b1425b2f668e83` 2024-08-28 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `83fd5bcecf` `83fd5bcecf703ee7b105d58c442c89fae0a8d494` 2025-04-04 khalvat-M: Merge remote-tracking branch 'github/lineage-19.1' into lineage-19.1

Diffstat:
```
 camera/Android.bp                                  |   13 +-
 camera/Camera.cpp                                  |  127 +-
 camera/CameraParameters.cpp                        |    3 +
 camera/ICameraClient.cpp                           |   15 +-
 camera/ICameraRecordingProxy.cpp                   |   94 +-
 camera/ICameraRecordingProxyListener.cpp           |  180 +++
 camera/aidl/android/hardware/ICameraService.aidl   |   16 +-
 camera/include/camera/Camera.h                     |   14 +-
 camera/include/camera/CameraParameters2.h          |    2 +-
 camera/include/camera/ICameraRecordingProxy.h      |   40 +-
 .../include/camera/ICameraRecordingProxyListener.h |   61 +
 cmds/stagefright/record.cpp                        |   25 +
 drm/common/IDrmManagerService.cpp                  |    4 +-
 media/libaudiohal/Android.bp                       |    1 +
 media/libaudiohal/FactoryHalHidl.cpp               |    1 +
 media/libaudiohal/impl/Android.bp                  |   18 +
 .../libmediaplayerservice/StagefrightRecorder.cpp  |    3 +-
 media/libmediaplayerservice/nuplayer/NuPlayer.cpp  |    3 -
 media/libstagefright/ACodec.cpp                    |    1 +
 media/libstagefright/CameraSource.cpp              |  496 +++++++-
 media/libstagefright/CameraSourceTimeLapse.cpp     |   76 +-
 media/libstagefright/SurfaceUtils.cpp              |    7 +-
 media/libstagefright/bqhelper/Android.bp           |    1 +
 .../bqhelper/GraphicBufferSource.cpp               |    2 +
 .../include/media/stagefright/CameraSource.h       |   61 +-
 .../media/stagefright/CameraSourceTimeLapse.h      |   36 +-
 media/libstagefright/omx/Android.bp                |    1 +
 media/libstagefright/omx/OMXNodeInstance.cpp       |   11 +
 media/mediaserver/Android.bp                       |    3 +
 media/mediaserver/main_mediaserver.cpp             |   12 +
 media/ndk/NdkMediaCodec.cpp                        |   21 +-
 media/ndk/include/media/NdkMediaCodec.h            |   15 +-
 services/audiopolicy/service/Android.bp            |    1 -
 .../service/AudioPolicyInterfaceImpl.cpp           |    1 -
 .../audiopolicy/service/AudioPolicyService.cpp     |  141 ++-
 services/audiopolicy/service/AudioPolicyService.h  |   86 +-
 services/audiopolicy/service/AudioRecordClient.cpp |  221 ----
 services/audiopolicy/service/AudioRecordClient.h   |  109 --
 services/camera/libcameraservice/Android.bp        |    4 +
 .../camera/libcameraservice/CameraFlashlight.cpp   |  290 ++++-
 .../camera/libcameraservice/CameraFlashlight.h     |   55 +
 services/camera/libcameraservice/CameraService.cpp |  138 ++-
 services/camera/libcameraservice/CameraService.h   |   11 +-
 .../camera/libcameraservice/api1/CameraClient.cpp  | 1256 ++++++++++++++++++++
 .../camera/libcameraservice/api1/CameraClient.h    |  197 +++
 .../common/CameraProviderManager.cpp               |  199 +++-
 .../common/CameraProviderManager.h                 |   27 +
 .../device1/CameraHardwareInterface.cpp            |  822 +++++++++++++
 .../device1/CameraHardwareInterface.h              |  488 ++++++++
 49 files changed, 4906 insertions(+), 503 deletions(-)
```

### frameworks/base

LOSUL: `LineageOS-UL/android_frameworks_base` `refs/heads/lineage-19.1` -> `f4467403550e61f7e6cc05698aff538d4f4150ec`
Current HEAD: `5f6b8d6098f8d858d1450db45c350c7ba08ae455`
Ahead/behind: LOSUL +44, current +107

Commits in `HEAD..LOSUL`:
- `543a7ee8c187` `543a7ee8c1879cdbdf768616c8c7a111e4e80dcb` 2021-10-28 Kyle Harrison: Camera: Restore camera HALv1 support [2/2]
- `fb2891b561fe` `fb2891b561fe4c9601ef06a392f386b96a33ffbe` 2015-07-09 Sauhard Pande: Camera: Add feature extensions
- `31b4f34647f2` `31b4f34647f222235b99b6cfb74781c67484a736` 2021-10-16 Danny Lin: Add support for app signature spoofing
- `7d4e226fe682` `7d4e226fe682f7dd97102a6bdb4214ec05fd899e` 2021-12-14 Dominggoes Isakh: Hack: Ignore SensorPrivacyService Security Exception
- `6c68edbb746b` `6c68edbb746be7893732bfe601d4cc15230cc441` 2018-08-31 Danny Baumann: CameraServiceProxy: Loosen UID check conditionally
- `66f6ec99790e` `66f6ec99790e720d962d0c23abb43d7494e4e746` 2021-12-29 SagarMakhar: BiometricScheduler: Cancel operation if not idle
- `4707ea6c7f29` `4707ea6c7f294c5f40e3aa9755feaa11edde9e16` 2022-02-02 Wenhao Wang: DO NOT MERGE Suppress notifications when device enter lockdown
- `ef092eacf7e2` `ef092eacf7e29a9639badf490f9bfe354748db0f` 2022-05-07 Hui Yu: Make sure callingPackage belongs to callingUid when checking BG-FGS restrictions.
- `e93ccdc5fd26` `e93ccdc5fd26d2067adfdc0b642f8a9b76558fce` 2022-03-30 lucaslin: Clear mInterface before calling resetIkeState()
- `a017078aeda1` `a017078aeda18bf9fdeaa6f8bf1704473ee75800` 2022-04-22 Brian Julian: DO NOT MERGE. Add a permissions check to LocationManagerService.
- `c7ef0039a29b` `c7ef0039a29bebe623d22082f832b52860c2cdb7` 2022-04-29 Evan Severson: Disallow privileged apps to bypass location restriction
- `1c64b3d92233` `1c64b3d922330d2db75fc2a1ee03057e34fb2138` 2022-05-05 Evan Severson: Allow system server uid to bypass location restriction
- `f747a1c9ea40` `f747a1c9ea40be7ea1cb2d7259bf7f2a8bed7944` 2022-05-13 Evan Severson: Make CheckOp return allowed if any attr tag for a package is excluded
- `87d8188e6f0f` `87d8188e6f0ff660196184faf50b3b672f853b83` 2022-04-22 Raphael Kim: Remove package title from notification access confirmation intent
- `c9909d756011` `c9909d75601175bc0f4fe4e472db178b658b4754` 2022-03-08 Chiachang Wang: Stop using invalid URL to prevent unexpected crash
- `6831f652a7f9` `6831f652a7f97a8014a078f50d5d5c554c15065f` 2022-04-19 Makoto Onuki: Only allow the system server to connect to sync adapters
- `3a032189d12e` `3a032189d12eeaa9f6cbb5d451c98ca83660b6f6` 2022-09-04 Khalvat-M: Merge remote-tracking branch 'losul/lineage-19.1' into lineage-19.1
- `a46f446db8c9` `a46f446db8c92945484d188431179413c9c58f1b` 2022-01-16 SagarMakhar: Fix brightness slider curve for some devices
- `8c35f4014068` `8c35f40140682b721362c99a9ce81159089f3962` 2022-04-27 Manjeet Rulhania: Fix duplicate permission privilege escalation
- `cd71ed08a233` `cd71ed08a233e522af65de628fa86c9072d2874d` 2022-06-30 Manjeet Rulhania: Remove package name from SafetyNet logs
- `d36d879e8def` `d36d879e8def3421040c9ec86aa70547d12b373e` 2022-11-20 z3DD3r: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `c0072a103636` `c0072a103636a0a6bb89fa863d8caea8897a136b` 2022-12-14 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `ee58b5139ce2` `ee58b5139ce2e002d8dda78c522b9e293ba522ac` 2023-01-12 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `f756f274929a` `f756f274929a5fcfbda7ff644db12b0de1685018` 2023-02-19 Dmitry Gruzd: Merge branch 'LineageOS:lineage-19.1' into lineage-19.1
- `b7186e585ad3` `b7186e585ad3e57bc8b6e449f5d640e699ef8d4e` 2023-03-25 Dmitry Gruzd: Merge branch 'LineageOS:lineage-19.1' into lineage-19.1
- `20a14ba8ac67` `20a14ba8ac67548f64d228c0737e06d5f7464484` 2023-04-18 Dmitry Gruzd: Merge branch 'LineageOS:lineage-19.1' into lineage-19.1
- `fd5d2d4ac670` `fd5d2d4ac67016031dc6f0ff0051220248fc451b` 2023-05-11 Dmitry Gruzd: Merge branch 'LineageOS:lineage-19.1' into lineage-19.1
- `79a40fb6e9ca` `79a40fb6e9ca47c1e85d83b214969b0e9603d671` 2023-05-26 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `bbf6795a5d30` `bbf6795a5d30e27821362aa61a71ad2595f97d03` 2023-06-11 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `0306b39f758d` `0306b39f758d488fceff100db4bc9e2fac9ac8e6` 2023-07-11 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `95fc6442c6a9` `95fc6442c6a9cec50bc26c151fdb01f795b4da7c` 2023-07-18 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `3432278feaed` `3432278feaed6b87def4590c9c512a72f5882859` 2023-08-02 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `cb81ec43027d` `cb81ec43027d2b8eaab8e283d3863e3075addf1d` 2023-08-13 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `4ddad3c791c4` `4ddad3c791c4adfb0aebad4a90f65eddc7f78394` 2023-09-18 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `2576e2cb0fbb` `2576e2cb0fbb63b96c2499d567c7a1a4bafc4186` 2023-10-10 khalvat-M: Merge remote-tracking branch 'LineageO/lineage-19.1' into lineage-19.1
- `4ba953d4af5e` `4ba953d4af5eb41d462895b9ac9207bdc967af5e` 2023-11-06 khalvat-M: Merge remote-tracking branch 'LineageO/lineage-19.1' into lineage-19.1
- `45457a0996b9` `45457a0996b98f289e6ab4ab17299d4dd8d8f944` 2023-11-15 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `c807a22e86b5` `c807a22e86b58044cd18e19b3dfb247e71728a5f` 2023-12-15 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `9c34137abaac` `9c34137abaac9a78f0f330748b4e5716bc024a53` 2024-02-24 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `537c8c90efd3` `537c8c90efd3376c344d051eab5c5d7b2bb4f441` 2024-03-16 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `faff74c40fe9` `faff74c40fe90f4ab04ff2369c9a07e3a3ca66ad` 2024-05-07 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `3d209c61d0ac` `3d209c61d0ac33f5a39abf1f72e4ac310c9e9368` 2024-06-02 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `0da674c99248` `0da674c992480c0483b8cf33ef6ef6eff7557bf6` 2024-08-28 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `f4467403550e` `f4467403550e61f7e6cc05698aff538d4f4150ec` 2025-04-04 khalvat-M: Merge remote-tracking branch 'github/lineage-19.1' into lineage-19.1

Diffstat:
```
 .../java/android/app/blob/BlobStoreManager.java    |   28 -
 .../com/android/server/blob/BlobStoreSession.java  |    7 -
 config/boot-image-profile.txt                      |    4 +
 config/preloaded-classes                           |    4 +
 core/api/current.txt                               |    2 +
 core/java/android/app/ActivityManager.java         |   21 +-
 .../android/app/ApplicationPackageManager.java     |    3 +-
 core/java/android/app/AutomaticZenRule.java        |    8 +-
 core/java/android/app/IActivityManager.aidl        |    2 -
 core/java/android/app/IActivityTaskManager.aidl    |    1 -
 core/java/android/app/INotificationManager.aidl    |    3 +-
 core/java/android/app/Notification.java            |   10 +-
 core/java/android/app/NotificationHistory.java     |    4 -
 core/java/android/app/NotificationManager.java     |    4 +-
 core/java/android/app/admin/DeviceAdminInfo.java   |    8 +-
 .../java/android/app/admin/PolicySizeVerifier.java |   71 -
 core/java/android/app/usage/UsageEvents.java       |    5 -
 core/java/android/appwidget/AppWidgetHostView.java |    4 +
 core/java/android/content/ContentProvider.java     |   29 +-
 core/java/android/content/pm/IPackageManager.aidl  |    5 +-
 core/java/android/content/pm/PackageManager.java   |    1 -
 core/java/android/content/pm/PackageParser.java    |    4 -
 .../parsing/component/ParsedPermissionUtils.java   |    3 -
 core/java/android/hardware/Camera.java             | 1564 +++++++++++++++++++-
 .../hardware/biometrics/BiometricPrompt.java       |   14 -
 .../android/hardware/biometrics/PromptInfo.java    |   20 -
 .../android/hardware/camera2/CameraManager.java    |  127 +-
 .../hardware/camera2/legacy/BurstHolder.java       |   90 ++
 .../hardware/camera2/legacy/CameraDeviceState.java |  362 +++++
 .../camera2/legacy/CameraDeviceUserShim.java       |  805 ++++++++++
 .../hardware/camera2/legacy/CaptureCollector.java  |  673 +++++++++
 .../hardware/camera2/legacy/GLThreadManager.java   |  264 ++++
 .../camera2/legacy/LegacyCameraDevice.java         |  886 +++++++++++
 .../camera2/legacy/LegacyExceptionUtils.java       |  138 ++
 .../camera2/legacy/LegacyFaceDetectMapper.java     |  265 ++++
 .../camera2/legacy/LegacyFocusStateMapper.java     |  321 ++++
 .../camera2/legacy/LegacyMetadataMapper.java       | 1532 +++++++++++++++++++
 .../hardware/camera2/legacy/LegacyRequest.java     |   67 +
 .../camera2/legacy/LegacyRequestMapper.java        |  688 +++++++++
 .../camera2/legacy/LegacyResultMapper.java         |  529 +++++++
 .../hardware/camera2/legacy/ParameterUtils.java    | 1099 ++++++++++++++
 .../hardware/camera2/legacy/PerfMeasurement.java   |  308 ++++
 .../camera2/legacy/RequestHandlerThread.java       |  113 ++
 .../hardware/camera2/legacy/RequestHolder.java     |  283 ++++
 .../hardware/camera2/legacy/RequestQueue.java      |  174 +++
 .../camera2/legacy/RequestThreadManager.java       | 1126 ++++++++++++++
 .../camera2/legacy/SizeAreaComparator.java         |   72 +
 .../camera2/legacy/SurfaceTextureRenderer.java     |  882 +++++++++++
 .../android/hardware/camera2/legacy/package.html   |    3 +
 .../camera2/params/StreamConfigurationMap.java     |    5 +-
 .../hardware/camera2/utils/SurfaceUtils.java       |  124 +-
 .../IInputMethodSessionWrapper.java                |   39 +-
 core/java/android/os/RecoverySystem.java           |    7 -
 .../service/notification/ZenModeConfig.java        |   42 +-
 .../android/view/inputmethod/InputMethodInfo.java  |   77 +-
 .../view/inputmethod/InputMethodManager.java       |   23 +-
 core/java/android/widget/RemoteViews.java          |   18 +-
 .../com/android/internal/app/ChooserActivity.java  |   86 +-
 .../internal/app/IntentForwarderActivity.java      |   27 +-
 .../internal/inputmethod/AbstractSafeList.java     |  127 --
 .../inputmethod/InputMethodInfoSafeList.aidl       |   19 -
 .../inputmethod/InputMethodInfoSafeList.java       |   83 --
 .../inputmethod/InputMethodSubtypeSafeList.aidl    |   19 -
 .../inputmethod/InputMethodSubtypeSafeList.java    |   87 --
 .../android/internal/view/IInputMethodManager.aidl |   10 +-
 .../internal/widget/LocalImageResolver.java        |   23 -
 core/jni/Android.bp                                |    3 +-
 core/jni/AndroidRuntime.cpp                        |    6 +-
 core/jni/android_hardware_Camera.cpp               |   99 +-
 ..._hardware_camera2_legacy_LegacyCameraDevice.cpp |  841 +++++++++++
 ...oid_hardware_camera2_legacy_PerfMeasurement.cpp |  335 +++++
 ...android_hardware_camera2_utils_SurfaceUtils.cpp |  229 ---
 core/res/AndroidManifest.xml                       |   15 +
 core/res/res/values/config.xml                     |    4 -
 core/res/res/values/lineage_config.xml             |   23 +
 core/res/res/values/lineage_symbols.xml            |   23 +
 core/res/res/values/policy_exempt_apps.xml         |   10 -
 core/res/res/values/strings.xml                    |   12 +
 core/res/res/values/symbols.xml                    |    4 -
 .../view/inputmethod/InputMethodInfoTest.java      |   87 --
 .../ChooserActivityCrossProfileIntentsTest.java    |   59 -
 .../internal/inputmethod/AbstractSafeListTest.java |   98 --
 .../inputmethod/InputMethodInfoSafeListTest.java   |  137 --
 .../InputMethodSubtypeSafeListTest.java            |  128 --
 data/etc/services.core.protolog.json               |    6 -
 graphics/java/android/graphics/ImageDecoder.java   |   89 +-
 .../shell/transition/DefaultTransitionHandler.java |    2 +-
 libs/androidfw/Android.bp                          |    1 -
 libs/androidfw/CursorWindow.cpp                    |    2 +-
 libs/androidfw/LoadedArsc.cpp                      |    8 +-
 libs/androidfw/ResourceTypes.cpp                   |   19 -
 libs/androidfw/tests/LoadedArsc_test.cpp           |   24 -
 libs/androidfw/tests/ResourceTypes_test.cpp        |  115 --
 media/java/android/media/browse/MediaBrowser.java  |   10 +-
 media/java/android/media/session/MediaSession.java |   23 +-
 .../android/service/media/MediaBrowserService.java |   12 -
 .../integration/CameraBinderTest.java              |   28 +
 .../mediaframeworktest/unit/CameraOpenTest.java    |   53 +
 mms/java/android/telephony/MmsManager.java         |   10 +-
 mms/java/com/android/internal/telephony/IMms.aidl  |   12 +-
 .../com/android/packageinstaller/InstallStart.java |   22 +-
 .../printspooler/model/RemotePrintDocument.java    |    2 +-
 .../settingslib/display/BrightnessUtils.java       |   33 +-
 .../keyguard/KeyguardUpdateMonitorCallback.java    |    7 +-
 .../systemui/appops/AppOpsControllerImpl.java      |   13 +-
 .../systemui/biometrics/AuthContainerView.java     |    5 -
 .../systemui/biometrics/AuthController.java        |   71 +-
 .../android/systemui/biometrics/AuthDialog.java    |    6 -
 .../systemui/keyguard/KeyguardViewMediator.java    |   18 +-
 .../android/systemui/qs/external/CustomTile.java   |   12 +-
 .../systemui/statusbar/StatusBarIconView.java      |   12 +-
 .../row/ExpandableNotificationRow.java             |    8 +-
 .../notification/row/NotificationGutsManager.java  |   10 -
 .../AccessibilityServiceConnection.java            |   10 -
 .../java/com/android/server/autofill/Helper.java   |   29 -
 .../android/server/autofill/RemoteFillService.java |    8 -
 .../com/android/server/autofill/ui/FillUi.java     |   14 +-
 .../com/android/server/autofill/ui/SaveUi.java     |    5 +-
 .../java/com/android/server/BatteryService.java    |   75 +-
 .../java/com/android/server/MmsServiceBroker.java  |   65 +-
 .../com/android/server/SensorPrivacyService.java   |    2 +-
 .../server/accounts/AccountManagerService.java     |  103 --
 .../android/server/am/ActivityManagerService.java  |   54 +-
 .../com/android/server/am/PendingIntentRecord.java |   19 -
 .../com/android/server/appop/AppOpsService.java    |  198 +--
 .../biometrics/sensors/BiometricScheduler.java     |   72 +-
 .../sensors/BiometricSchedulerOperation.java       |    4 +-
 .../biometrics/sensors/face/hidl/Face10.java       |    2 +-
 .../sensors/fingerprint/hidl/Fingerprint21.java    |    2 +-
 .../fingerprint/hidl/Fingerprint21UdfpsMock.java   |    6 +-
 .../android/server/camera/CameraServiceProxy.java  |    9 +-
 .../java/com/android/server/connectivity/Vpn.java  |    6 +-
 .../inputmethod/InputMethodManagerService.java     |   27 +-
 .../MultiClientInputMethodManagerService.java      |   15 +-
 .../location/provider/LocationProviderManager.java |    2 -
 .../server/media/MediaButtonReceiverHolder.java    |   88 +-
 .../android/server/media/MediaSessionRecord.java   |   11 +-
 .../android/server/media/MediaSessionService.java  |   19 +-
 .../server/notification/ConditionProviders.java    |    9 +-
 .../server/notification/ManagedServices.java       |   74 +-
 .../notification/NotificationManagerService.java   |   99 +-
 .../server/notification/NotificationRecord.java    |   39 +-
 .../server/notification/PermissionHelper.java      |   57 -
 .../server/notification/PreferencesHelper.java     |  160 +-
 .../server/notification/ZenModeConditions.java     |   52 +-
 .../java/com/android/server/pm/ApkChecksums.java   |    9 -
 .../android/server/pm/PackageInstallerService.java |    8 -
 .../android/server/pm/PackageInstallerSession.java |    2 +-
 .../android/server/pm/PackageManagerService.java   |   80 +-
 .../android/server/pm/UserRestrictionsUtils.java   |    3 +-
 .../permission/LegacyPermissionManagerService.java |    2 +-
 .../pm/permission/PermissionManagerService.java    |   19 +-
 .../PermissionManagerServiceInternal.java          |    2 +-
 .../verify/domain/DomainVerificationService.java   |    9 +-
 .../policy/keyguard/KeyguardServiceDelegate.java   |    3 -
 .../server/slice/SlicePermissionManager.java       |   14 -
 .../speech/RemoteSpeechRecognitionService.java     |    3 +-
 .../java/com/android/server/wm/ActivityRecord.java |    2 +-
 .../server/wm/ActivityStartInterceptor.java        |   96 +-
 .../com/android/server/wm/ActivityStarter.java     |   22 +-
 .../server/wm/ActivityTaskManagerService.java      |   34 +-
 .../java/com/android/server/wm/DisplayPolicy.java  |    8 +-
 .../com/android/server/wm/LockTaskController.java  |   39 -
 .../com/android/server/wm/SafeActivityOptions.java |   12 -
 .../core/java/com/android/server/wm/Session.java   |   10 +-
 .../android/server/wm/WindowManagerService.java    |   37 -
 .../java/com/android/server/wm/WindowState.java    |   23 -
 .../com/android/server/wm/WindowStateAnimator.java |    5 -
 .../devicepolicy/DevicePolicyManagerService.java   |  104 +-
 .../android/server/print/PrintManagerService.java  |   24 +-
 ...PackageManagerComponentLabelIconOverrideTest.kt |    5 -
 .../verify/domain/DomainVerificationPackageTest.kt |   25 -
 .../server/am/PendingIntentControllerTest.java     |   38 -
 .../servicestests/res/xml/device_admin_sample.xml  |    1 -
 .../devicepolicy/DevicePolicyManagerTest.java      |   21 +-
 .../com/android/server/pm/SuspendPackagesTest.java |   24 +-
 .../server/notification/ManagedServicesTest.java   |   37 -
 .../NotificationManagerServiceTest.java            |  200 ---
 .../notification/NotificationRecordTest.java       |   27 +-
 .../server/notification/PreferencesHelperTest.java |  127 +-
 .../server/notification/RoleObserverTest.java      |   33 +-
 .../server/notification/ZenModeConditionsTest.java |  163 --
 .../server/notification/ZenModeConfigTest.java     |   35 -
 .../server/notification/ZenModeHelperTest.java     |   42 +-
 .../server/wm/ActivityStartInterceptorTest.java    |   13 -
 .../android/server/wm/ActivityStarterTests.java    |  206 ---
 .../android/server/wm/DragDropControllerTests.java |    3 +-
 .../android/server/wm/LockTaskControllerTest.java  |   67 -
 .../server/wm/TaskLaunchParamsModifierTests.java   |   36 +
 .../server/wm/WindowManagerServiceTests.java       |  238 ---
 .../com/android/server/wm/WindowStateTests.java    |    3 -
 .../src/com/android/server/wm/WindowTestsBase.java |   10 -
 .../VoiceInteractionManagerService.java            |   39 +-
 .../internal/telephony/TelephonyPermissions.java   |    9 -
 194 files changed, 14592 insertions(+), 4913 deletions(-)
```

### frameworks/native

LOSUL: `LineageOS-UL/android_frameworks_native` `refs/heads/lineage-19.1` -> `acc134abe724dfaebaafd309490f697785d5d2a6`
Current HEAD: `d9596a35d391978fad41dc6ebad82750eabb7aa1`
Ahead/behind: LOSUL +12, current +6

Commits in `HEAD..LOSUL`:
- `83ce920d7e` `83ce920d7edac575d60bd7e4d7a8b8be7dbe9b55` 2020-11-06 Arne Coucheron: SurfaceFlinger: Don't cleanup resources from previous frame
- `841295fce3` `841295fce3c302fb63168dafdfd049ac0d89943e` 2022-08-29 nyyu: SurfaceFlinger: Don't cleanup resources from previous frame on virtual display
- `21406131a7` `21406131a75ab5906bf3e61e27166708d85879f0` 2021-09-17 binzhang: sf: avoiding unnecessary frame skip to reduce janks.
- `4104e5b0fd` `4104e5b0fdd823c8b0b2dc0ba888ca1efb69ff42` 2021-12-12 Pierre-Hugues Husson: Mark accelerometer input as sensor exclusively if there are ABS axis
- `f207b85cc3` `f207b85cc367794f30246dfe60c570b1d1a6aeed` 2022-10-09 Adithya R: SF: Bring back support for disabling backpressure propagation
- `14b2f773dc` `14b2f773dc9a1bb0ea2b699b0447a11b5072fe58` 2023-04-18 Dmitry Gruzd: Merge branch 'LineageOS:lineage-19.1' into lineage-19.1
- `ac5e250790` `ac5e250790faaf1ae37c45f8f3d379ef9df387b3` 2023-05-11 Dmitry Gruzd: Merge branch 'LineageOS:lineage-19.1' into lineage-19.1
- `3ed24415ef` `3ed24415ef4a838a61b75320ea9d646074c35a01` 2023-09-18 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `4f7c8fbc0f` `4f7c8fbc0f3171e24eb998befcc628457435f9b7` 2023-10-10 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `dfd78c3f8f` `dfd78c3f8fea0a3d72bbaaf79003ebe22d510458` 2023-11-06 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `2b3726192e` `2b3726192e704bd5ef82d5938b6098000ff27ec4` 2023-12-15 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `acc134abe7` `acc134abe724dfaebaafd309490f697785d5d2a6` 2025-04-04 khalvat-M: Merge remote-tracking branch 'github/lineage-19.1' into lineage-19.1

Diffstat:
```
 libs/binder/Parcel.cpp                             | 36 ++++++++--------------
 libs/binder/tests/binderParcelTest.cpp             | 22 -------------
 libs/gui/WindowInfo.cpp                            | 26 +---------------
 libs/gui/tests/WindowInfo_test.cpp                 | 29 -----------------
 .../inputflinger/dispatcher/InputDispatcher.cpp    | 17 +++-------
 services/inputflinger/dispatcher/InputDispatcher.h |  2 +-
 services/inputflinger/reader/EventHub.cpp          |  8 ++++-
 services/surfaceflinger/Android.bp                 |  1 +
 services/surfaceflinger/EffectLayer.h              |  1 -
 services/surfaceflinger/SurfaceFlinger.cpp         | 19 +++++++-----
 services/surfaceflinger/SurfaceFlinger.h           |  1 +
 11 files changed, 40 insertions(+), 122 deletions(-)
```

### frameworks/opt/telephony

LOSUL: `LineageOS-UL/android_frameworks_opt_telephony` `refs/heads/lineage-19.1` -> `215541e05b1a094aacb10b9f051fdb960e943368`
Current HEAD: `5a6fad640313aff8b493a39467fe0d44c809dfc7`
Ahead/behind: LOSUL +4, current +2

Commits in `HEAD..LOSUL`:
- `e848271759` `e8482717593d7290efe883f00f2d5b02f221d2f8` 2020-06-11 Bruno Martins: Avoid SubscriptionManager#getUriForSubscriptionId calls with invalid subIds
- `2b6d45d435` `2b6d45d435c6ebc98cafb9820a44fb50e2c4dd16` 2019-10-29 Arne Coucheron: 2G wants proper signal strength too
- `45ba039613` `45ba03961385e76220d9e6ee952d9478dbb4d36b` 2017-09-06 Bruno Martins: telephony: Squashed support for simactivation feature
- `215541e05b` `215541e05b1a094aacb10b9f051fdb960e943368` 2016-09-19 Arne Coucheron: Telephony: Add option for using regular poll state for airplane mode

Diffstat:
```
 .../android/internal/telephony/BaseCommands.java   |  3 +-
 .../internal/telephony/CommandsInterface.java      | 11 ++---
 .../android/internal/telephony/GsmCdmaPhone.java   | 11 +++--
 src/java/com/android/internal/telephony/RIL.java   | 23 +++++++---
 .../internal/telephony/ServiceStateTracker.java    | 17 +++++++-
 .../telephony/cat/CommandParamsFactory.java        | 10 +----
 .../internal/telephony/cat/ResultException.java    |  3 +-
 .../internal/telephony/uicc/UiccProfile.java       | 51 ++++++++++++++++++++++
 .../util/NotificationChannelController.java        |  6 +++
 .../util/VoicemailNotificationSettingsUtil.java    | 22 ++++++++--
 .../telephony/SimulatedCommandsVerifier.java       |  3 +-
 11 files changed, 122 insertions(+), 38 deletions(-)
```

### hardware/lineage/interfaces

LOSUL: `LineageOS-UL/android_hardware_lineage_interfaces` `refs/heads/lineage-19.1` -> `e0973f149ca9f6d7591ce70a7e3ad8bc147a842f`
Current HEAD: `1a4cdcc71021c106a7ba56d33440569b9b2871f5`
Ahead/behind: LOSUL +3, current +0

Commits in `HEAD..LOSUL`:
- `2023118` `202311857d6908d5e78da46a4d01fe295444b57e` 2018-06-07 Purushottam Kushwaha: wifi: 1.0-legacy: Add provision to create/remove dynamic interface(s).
- `ef465b6` `ef465b6f82ce9adf9b4789ac0bf0151b0e85ce2e` 2022-12-14 Khalvat-M: Merge remote-tracking branch 'LineageOs/lineage-19.1' into lineage-19.1
- `e0973f1` `e0973f149ca9f6d7591ce70a7e3ad8bc147a842f` 2024-02-24 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1

Diffstat:
```
 wifi/1.0-legacy/wifi_chip.cpp | 101 +++++++++++++++++++++++++++++++-----------
 wifi/1.0-legacy/wifi_chip.h   |   4 ++
 2 files changed, 79 insertions(+), 26 deletions(-)
```

### hardware/ril

LOSUL: `LineageOS-UL/android_hardware_ril` `refs/heads/lineage-19.1` -> `f455917c22a10dfc4c79b1881bfc5b96560e5204`
Current HEAD: `decca067c5bc0e2eb0c824837506168151d98c10`
Ahead/behind: LOSUL +7, current +2196

Commits in `HEAD..LOSUL`:
- `c434fb5` `c434fb5b576d480a5ddafa89c6e8812178266952` 2022-04-22 Khalvat-M: Initial commit
- `38f6b26` `38f6b262b6107cfb7d072e11d748f21442987c72` 2022-04-22 Khalvat-M: import sources
- `f2d2bab` `f2d2baba33fe33b8b065df1986f999921eaf2c0f` 2018-06-26 Paul Keith: libril: Bounds check s_commands
- `24c0cb7` `24c0cb70531d9293ec07a3739dfa7a09ebe68f21` 2018-09-19 faust93: libril: Fix manual network selection with old modem
- `4c02101` `4c02101d0516c07dd080fd51e5c8e5e4bd46cee3` 2017-04-23 Adrian DC: libril: Restore support for RIL v6, v8 and v9 stacks
- `4979b04` `4979b0484a7f36694d99729daeabb86be95602af` 2018-07-19 Ruthwar Ambeer: FR51015: Tuning of Binder buffer for rild.
- `f455917` `f455917c22a10dfc4c79b1881bfc5b96560e5204` 2018-06-22 Danny Baumann: Make RIL command headers overlayable by devices.

Diffstat:
```
 README.md              |   1 +
 libril/Android.mk      |   4 ++
 libril/ril.cpp         |  22 ++++++-
 libril/ril_service.cpp | 154 +++++++++++++++++++++++++++++++++++++++++++++----
 rild/rild.c            |   2 +
 5 files changed, 169 insertions(+), 14 deletions(-)
```

### hardware/qcom/audio

LOSUL: `LineageOS-UL/android_hardware_qcom_audio` `refs/heads/lineage-19.1` -> `fb16934aebdd03e03e61184ea3b4ce6d6dc3b285`
Current HEAD: `c23ba18f5fec994489d0a296546cb0e7c294d157`
Ahead/behind: LOSUL +2, current +0

Commits in `HEAD..LOSUL`:
- `606c447035` `606c44703557eeb30d3bc9a8b000b099cfa4e74a` 2018-01-16 D. Andrei Măceș: audio: Make CVD version retrieval nonfatal with ACDB v1
- `fb16934aeb` `fb16934aebdd03e03e61184ea3b4ce6d6dc3b285` 2016-08-24 Chirayu Desai: Revert "msm8x74: remove from top level makefile"

Diffstat:
```
 Android.mk | 2 +-
 hal/acdb.c | 9 ++++++++-
 2 files changed, 9 insertions(+), 2 deletions(-)
```

### hardware/qcom/display

LOSUL: `LineageOS-UL/android_hardware_qcom_display` `refs/heads/lineage-19.1` -> `61afe404bdccca5e0a8dee2a98953ada85a5c7f6`
Current HEAD: `bce1c8a57eb18150f50313093550ff32e7cf84a1`
Ahead/behind: LOSUL +42, current +110

Commits in `HEAD..LOSUL`:
- `c4d6b604d` `c4d6b604d9430419c78c2213c875fa4473fb0870` 2020-07-01 android-build-team Robot: Snap for 6646601 from 16b6e209088b9c4fa86711a28a8ed84988f4fcc5 to rvc-qpr1-release
- `dc23dbfff` `dc23dbfff7c6ec06bd5788a7c15b6a1687492b9a` 2020-07-02 android-build-team Robot: Snap for 6649874 from 83d01ad781fdd9237f80ab96e3a25ba21221f75f to rvc-qpr1-release
- `2fd429cb5` `2fd429cb5f12e823c3bd6f970748df7fbf3270d9` 2018-09-30 Ethan Chen: msm8996: gralloc1: Allow sign conversion errors for kernel headers
- `8ae7c297f` `8ae7c297f306a715a7539631b897b8e4eb542138` 2017-11-30 Steve Kondik: hwc: msm8084: Set ioprio for vsync thread
- `83acd6245` `83acd6245558be28506e071a69f6b94da4655af4` 2017-12-12 Dan Albert: msm8084: Include what we use.
- `2e4e04ab7` `2e4e04ab7cf47c62ebab3d2373b01c8562a95008` 2018-02-27 Alexey Polyudov: msm8084: Use libhwui.so instead of libskia.so
- `af9376942` `af9376942ef16f075e504d69cdfda9c96fb18463` 2018-11-04 gabrielgagz: msm8084: Add additional build flags to avoid errors
- `bd65fa21e` `bd65fa21e67cd991afcddbe730ca232b4e2d93a2` 2016-09-25 Elektroschmock: msm8084: display: Don't use gnu-oldstyle field designators
- `bbbf159db` `bbbf159db72141b078b8e5c56361fa892e968f0a` 2016-09-11 Arne Coucheron: msm8084: Use generated kernel headers
- `c7ca36054` `c7ca360547de32fbdff1bea72ae53e907a889903` 2019-09-07 Tim Kryger: hwcomposer: Work around overzealous fortify checks
- `3b61fab67` `3b61fab67d13d672e2818076a6ed5fa8acada4d0` 2016-11-04 Ruchi Kandoi: libmemtrack: Add open method for msm8084.memtrack
- `ebbe161e1` `ebbe161e1ca9c265b95738a3f4c28603186ea2dc` 2017-10-16 Dan Albert: Add missing includes.
- `52897eb0e` `52897eb0ecbf6fc8db4f4e3b47e3faa174ac6aab` 2018-01-25 Steven Moreland: Make memtrack build with the VNDK.
- `f9be55ce3` `f9be55ce36a7a6f7c0c7bc8b22e3e0afa1513a9c` 2020-01-13 Chirayu Desai: Revert "msm8974: deprecate msm8974"
- `f8f6aaa52` `f8f6aaa52642ba7d51c0dd8315ea3dcb9c6eb09c` 2014-01-21 Giulio Cervera: display: add TARGET_PROVIDES_LIBLIGHT
- `07a23c484` `07a23c48412abe80cf4d5bc4047dd9c7d1e5fd42` 2016-09-24 Naseer Ahmen: msm8960: copybit: Fix type conversion error for GCC 4.7
- `7eb178a03` `7eb178a033eb9d26b48804e4f9579126c7f2ca35` 2017-02-24 Jiyong Park: msm8974: Move QCOM HALs to vendor partition
- `fecf7c227` `fecf7c227bd4383a461a3935bd0181f53ec64728` 2016-12-23 Alex Naidis: msm8974: hwcomposer: Fix regression in hwc_sync
- `9ce4672e3` `9ce4672e39a22c4b64fc828910ae09224f213f8f` 2017-10-09 Steve Pfetsch: msm8974: libgralloc: Fix adding offset to the mapped base address
- `866a0f553` `866a0f5539288e3a96482a9c23644e87bd771fc4` 2016-04-19 Christopher Wiley: msm8974: libexternal should depend on libmedia
- `58a3553ce` `58a3553cec89973954b3324698dae3533d98fc7a` 2018-10-21 Arne Coucheron: display: msm8974: Use generated kernel headers
- `83ed3dc70` `83ed3dc702b86e98dede1d7b59e44454d16049ff` 2018-01-02 Chih-Hung Hsieh: display: msm8974: Add -Wno-error to compile with global -Werror.
- `076462ab7` `076462ab7b75b95dd85e04b7188450954d3164c5` 2019-09-08 Alessandro Astone: display: inform compilers of deliberate switch fallthrough
- `9c033ffa6` `9c033ffa65776555e27143f22b7dcd0c0e6acfe8` 2019-05-01 Valerie Hau: msm8974: Modify gralloc0 implementation
- `bdbd7f258` `bdbd7f258e63291dd2170494c266d79ffd2a1d14` 2013-07-01 Amara Venkata Mastan Manoj Kumar: msm8960/8974: hwc: Refactor of allowing virtual displays to HWC
- `5a34d51fd` `5a34d51fdb7dbc9311e813ef21875bbdba1bef7e` 2020-01-10 Arne Coucheron: msm8960/8974: hwc: Iterate through numDisplays in reset function
- `841667cbd` `841667cbd745e5eb87452b8f4485d72edd9d8e53` 2018-08-19 Artem Borisov: msm8960/8974/8084: Include string.h where it is necessary
- `65a13b512` `65a13b512a0ccd2b1f9cbef0a99cf94761b1becb` 2020-04-30 Elektroschmock: msm8084: Deprecate usage of cutils/log.h
- `7c8b13971` `7c8b13971176bd39766867f44ca1d832b1a39604` 2018-03-28 Erik Wolsheimer: Make hwc_vsync thread realtime
- `b7b9f3e90` `b7b9f3e90089039aee03f7d026f4d30ee57b3486` 2020-11-15 Arne Coucheron: msm8084: Add display headers lib
- `818ef1566` `818ef15669802f4e2ccbbd5a8d806f6ef7a12a5e` 2020-04-30 Elektroschmock: msm8084: hwcomposer: fix some build  warnings
- `29fb1e50d` `29fb1e50d1f2b7cf2386ab168fcffd23450a4ba8` 2016-09-01 zaclimon: msm8974: IQService: Allow more processes to access IPC
- `d05a5b7ae` `d05a5b7aee0058647ee1103edacc505d1ca4a9ef` 2017-11-30 Steve Kondik: msm8974: hwc: Set ioprio for vsync thread
- `34e3c9906` `34e3c99065d4b87ec6c04854598a24014b418a30` 2016-11-04 Ruchi Kandoi: msm8974: libmemtrack: Add open method for msm8974.memtrack
- `d20166125` `d20166125e911ab1b23e4695fd4237821a14546e` 2015-10-22 Tom Marshall: hwc: Validate display ID in hwc interfaces
- `4ec59d971` `4ec59d971a8847432fb0265fbbec5ba160b9ce53` 2016-09-25 Elektroschmock: msm8974: Don't use gnu-oldstyle field designators
- `2591a3e3c` `2591a3e3cd77fcdec50fc897410a8df2df81b8f1` 2020-04-30 Elektroschmock: msm8974: Deprecate usage of cutils/log.h
- `55cdc8e73` `55cdc8e73e7938579bbb7f7ed03d1a50ae2adb4a` 2022-02-27 z3DD3r: msm8974: libmemtrack: Fix compilation warnings
- `06e4589b5` `06e4589b5f7bbd8304784c7e1b2419319f74178e` 2020-11-15 Arne Coucheron: msm8974: Add display headers lib
- `a7cf3dab9` `a7cf3dab9881e40550617febd03a68ace43cfa5f` 2022-04-11 z3DD3r: msm8974: Move everything to vendor
- `e1dff6bfb` `e1dff6bfbaec5f9e3359fec09ecf16434d31103f` 2022-11-19 z3DD3r: msm8974: libexternal: Fix compilation error
- `61afe404b` `61afe404bdccca5e0a8dee2a98953ada85a5c7f6` 2022-11-19 z3DD3r: Revert "msm8974: hwc: Set ioprio for vsync thread"

Diffstat:
```
 Android.bp                                  |   43 -
 METADATA                                    |    3 -
 msm8084/Android.mk                          |   19 +-
 msm8084/common.mk                           |   18 +-
 msm8084/libcopybit/Android.mk               |   11 +-
 msm8084/libcopybit/copybit.cpp              |   22 +-
 msm8084/libcopybit/copybit_c2d.cpp          |   22 +-
 msm8084/libcopybit/software_converter.cpp   |    4 +-
 msm8084/libexternal/Android.mk              |    5 +-
 msm8084/libgralloc/Android.mk               |   15 +-
 msm8084/libgralloc/alloc_controller.cpp     |    2 +-
 msm8084/libgralloc/framebuffer.cpp          |    2 +-
 msm8084/libgralloc/gpu.h                    |    2 +-
 msm8084/libgralloc/gralloc.cpp              |   54 +-
 msm8084/libgralloc/gralloc_priv.h           |    2 +-
 msm8084/libgralloc/ionalloc.cpp             |    4 +-
 msm8084/libgralloc/mapper.cpp               |    2 +-
 msm8084/libhwcomposer/Android.mk            |   12 +-
 msm8084/libhwcomposer/hwc.cpp               |   55 +-
 msm8084/libhwcomposer/hwc_dump_layers.cpp   |   49 +-
 msm8084/libhwcomposer/hwc_dump_layers.h     |    2 +-
 msm8084/libhwcomposer/hwc_mdpcomp.cpp       |    2 +-
 msm8084/libhwcomposer/hwc_qclient.h         |    2 +-
 msm8084/libhwcomposer/hwc_virtual.cpp       |    2 +-
 msm8084/libhwcomposer/hwc_vsync.cpp         |   12 +-
 msm8084/liblight/Android.mk                 |    3 -
 msm8084/liblight/lights.c                   |    2 +-
 msm8084/libmemtrack/Android.mk              |    2 -
 msm8084/libmemtrack/memtrack_msm.c          |   55 +-
 msm8084/liboverlay/Android.mk               |    6 +-
 msm8084/liboverlay/overlayUtils.h           |    2 +-
 msm8084/libqdutils/Android.mk               |   15 +-
 msm8084/libqdutils/cb_swap_rect.h           |    2 +-
 msm8084/libqdutils/comptype.h               |    1 +
 msm8084/libqdutils/idle_invalidator.h       |    2 +-
 msm8084/libqdutils/mdp_version.cpp          |    3 +-
 msm8084/libqdutils/profiler.h               |    2 +-
 msm8084/libqdutils/qdMetaData.cpp           |    2 +-
 msm8084/libqservice/Android.mk              |   10 +-
 msm8084/libqservice/QService.h              |    2 +-
 msm8084/libvirtual/Android.mk               |    5 +-
 msm8226/Android.mk                          |    6 +-
 msm8226/common.mk                           |    2 +-
 msm8226/libcopybit/Android.mk               |    3 -
 msm8226/libexternal/Android.mk              |    2 -
 msm8226/libgralloc/Android.mk               |    6 -
 msm8226/libhwcomposer/Android.mk            |    2 -
 msm8226/libhwcomposer/hwc.cpp               |   29 +
 msm8226/liblight/Android.mk                 |    3 -
 msm8226/libmemtrack/Android.mk              |    2 -
 msm8226/liboverlay/Android.mk               |    2 -
 msm8226/libqdutils/Android.mk               |    5 +-
 msm8226/libqservice/Android.mk              |    2 -
 msm8226/libvirtual/Android.mk               |    2 -
 msm8909/Android.bp                          |   11 -
 msm8909/Android.mk                          |    6 +-
 msm8909/common.mk                           |    4 +-
 msm8909/gpu_tonemapper/Android.mk           |    2 -
 msm8909/gpu_tonemapper/glengine.cpp         |   57 +-
 msm8909/gralloc/Android.mk                  |    4 -
 msm8909/hdmi_cec/Android.mk                 |    2 -
 msm8909/libcopybit/Android.mk               |    3 -
 msm8909/libdisplayconfig/Android.mk         |    2 -
 msm8909/libdrmutils/Android.mk              |    2 -
 msm8909/libgralloc/Android.mk               |    6 -
 msm8909/liblight/Android.mk                 |    3 -
 msm8909/libmemtrack/Android.mk              |    2 -
 msm8909/libqdutils/Android.bp               |    9 -
 msm8909/libqservice/Android.bp              |   11 -
 msm8909/sdm/libs/core/Android.mk            |    2 -
 msm8909/sdm/libs/hwc/Android.mk             |    2 -
 msm8909/sdm/libs/hwc2/Android.mk            |    2 -
 msm8909/sdm/libs/utils/Android.mk           |    2 -
 msm8909w_3100/common.mk                     |    4 +-
 msm8909w_3100/gpu_tonemapper/Android.mk     |    2 -
 msm8909w_3100/gpu_tonemapper/glengine.cpp   |   57 +-
 msm8909w_3100/hdmi_cec/Android.mk           |    2 -
 msm8909w_3100/include/Android.mk            |    2 -
 msm8909w_3100/libcopybit/Android.mk         |    3 -
 msm8909w_3100/libdisplayconfig/Android.mk   |    2 -
 msm8909w_3100/libdrmutils/Android.mk        |    2 -
 msm8909w_3100/libgralloc/Android.mk         |    6 -
 msm8909w_3100/libgralloc1/Android.mk        |    4 -
 msm8909w_3100/liblight/Android.mk           |    3 -
 msm8909w_3100/libmemtrack/Android.mk        |    2 -
 msm8909w_3100/libqdutils/Android.mk         |    6 -
 msm8909w_3100/libqservice/Android.mk        |    2 -
 msm8909w_3100/sdm/libs/core/Android.mk      |    2 -
 msm8909w_3100/sdm/libs/hwc/Android.mk       |    2 -
 msm8909w_3100/sdm/libs/hwc2/Android.mk      |    2 -
 msm8909w_3100/sdm/libs/utils/Android.mk     |    2 -
 msm8960/Android.mk                          |    6 +-
 msm8960/common.mk                           |    2 +-
 msm8960/libcopybit/Android.mk               |    3 -
 msm8960/libcopybit/copybit_c2d.cpp          |    4 +-
 msm8960/libcopybit/software_converter.cpp   |    1 +
 msm8960/libexternal/Android.mk              |    2 -
 msm8960/libgenlock/Android.mk               |    2 -
 msm8960/libgralloc/Android.mk               |    6 -
 msm8960/libgralloc/ionalloc.cpp             |    1 +
 msm8960/libhwcomposer/Android.mk            |    2 -
 msm8960/libhwcomposer/hwc.cpp               |   41 +-
 msm8960/libhwcomposer/hwc_mdpcomp.cpp       |    2 +
 msm8960/libhwcomposer/hwc_utils.cpp         |    6 +-
 msm8960/libhwcomposer/hwc_utils.h           |   17 +-
 msm8960/liblight/Android.mk                 |    3 -
 msm8960/libmemtrack/Android.mk              |    2 -
 msm8960/liboverlay/Android.mk               |    2 -
 msm8960/libqdutils/Android.mk               |    5 +-
 msm8960/libqdutils/comptype.h               |    1 +
 msm8960/libqdutils/mdp_version.cpp          |    1 +
 msm8960/libqservice/Android.mk              |    2 -
 msm8960/libtilerenderer/Android.mk          |    2 -
 msm8974/Android.mk                          |   29 +
 msm8974/common.mk                           |   35 +
 msm8974/libcopybit/Android.mk               |   43 +
 msm8974/libcopybit/MODULE_LICENSE_APACHE2   |    0
 msm8974/libcopybit/NOTICE                   |  189 +++
 msm8974/libcopybit/c2d2.h                   |  683 +++++++++++
 msm8974/libcopybit/copybit.cpp              |  627 ++++++++++
 msm8974/libcopybit/copybit.h                |  287 +++++
 msm8974/libcopybit/copybit_c2d.cpp          | 1748 +++++++++++++++++++++++++++
 msm8974/libcopybit/copybit_priv.h           |   56 +
 msm8974/libcopybit/software_converter.cpp   |  263 ++++
 msm8974/libcopybit/software_converter.h     |   62 +
 msm8974/libexternal/Android.mk              |   13 +
 msm8974/libexternal/external.cpp            |  817 +++++++++++++
 msm8974/libexternal/external.h              |  105 ++
 msm8974/libgralloc/Android.mk               |   46 +
 msm8974/libgralloc/MODULE_LICENSE_APACHE2   |    0
 msm8974/libgralloc/NOTICE                   |  190 +++
 msm8974/libgralloc/alloc_controller.cpp     |  402 ++++++
 msm8974/libgralloc/alloc_controller.h       |   71 ++
 msm8974/libgralloc/fb_priv.h                |   59 +
 msm8974/libgralloc/framebuffer.cpp          |  412 +++++++
 msm8974/libgralloc/gpu.cpp                  |  401 ++++++
 msm8974/libgralloc/gpu.h                    |   75 ++
 msm8974/libgralloc/gr.h                     |  104 ++
 msm8974/libgralloc/gralloc.cpp              |  115 ++
 msm8974/libgralloc/gralloc_priv.h           |  248 ++++
 msm8974/libgralloc/ionalloc.cpp             |  232 ++++
 msm8974/libgralloc/ionalloc.h               |   74 ++
 msm8974/libgralloc/mapper.cpp               |  411 +++++++
 msm8974/libgralloc/memalloc.h               |   89 ++
 msm8974/libhwcomposer/Android.mk            |   27 +
 msm8974/libhwcomposer/hwc.cpp               |  765 ++++++++++++
 msm8974/libhwcomposer/hwc_ad.cpp            |  262 ++++
 msm8974/libhwcomposer/hwc_ad.h              |   67 +
 msm8974/libhwcomposer/hwc_copybit.cpp       |  637 ++++++++++
 msm8974/libhwcomposer/hwc_copybit.h         |   90 ++
 msm8974/libhwcomposer/hwc_fbupdate.cpp      |  337 ++++++
 msm8974/libhwcomposer/hwc_fbupdate.h        |   85 ++
 msm8974/libhwcomposer/hwc_mdpcomp.cpp       | 1315 ++++++++++++++++++++
 msm8974/libhwcomposer/hwc_mdpcomp.h         |  242 ++++
 msm8974/libhwcomposer/hwc_qclient.cpp       |  111 ++
 msm8974/libhwcomposer/hwc_qclient.h         |   68 ++
 msm8974/libhwcomposer/hwc_uevents.cpp       |  213 ++++
 msm8974/libhwcomposer/hwc_utils.cpp         | 1219 +++++++++++++++++++
 msm8974/libhwcomposer/hwc_utils.h           |  416 +++++++
 msm8974/libhwcomposer/hwc_vsync.cpp         |  183 +++
 msm8974/liblight/Android.mk                 |   29 +
 msm8974/liblight/NOTICE                     |  190 +++
 msm8974/liblight/lights.c                   |  329 +++++
 msm8974/libmemtrack/Android.mk              |   28 +
 msm8974/libmemtrack/kgsl.c                  |  129 ++
 msm8974/libmemtrack/memtrack_msm.c          |   92 ++
 msm8974/libmemtrack/memtrack_msm.h          |   24 +
 msm8974/liboverlay/Android.mk               |   21 +
 msm8974/liboverlay/mdpWrapper.h             |  361 ++++++
 msm8974/liboverlay/overlay.cpp              |  397 ++++++
 msm8974/liboverlay/overlay.h                |  279 +++++
 msm8974/liboverlay/overlayCtrl.cpp          |   90 ++
 msm8974/liboverlay/overlayCtrlData.h        |  274 +++++
 msm8974/liboverlay/overlayMdp.cpp           |  344 ++++++
 msm8974/liboverlay/overlayMdp.h             |  438 +++++++
 msm8974/liboverlay/overlayMdpRot.cpp        |  265 ++++
 msm8974/liboverlay/overlayMdssRot.cpp       |  294 +++++
 msm8974/liboverlay/overlayMem.h             |  211 ++++
 msm8974/liboverlay/overlayRotator.cpp       |  187 +++
 msm8974/liboverlay/overlayRotator.h         |  250 ++++
 msm8974/liboverlay/overlayUtils.cpp         |  487 ++++++++
 msm8974/liboverlay/overlayUtils.h           |  834 +++++++++++++
 msm8974/liboverlay/overlayWriteback.cpp     |  255 ++++
 msm8974/liboverlay/overlayWriteback.h       |  118 ++
 msm8974/liboverlay/pipes/overlay3DPipe.h    |  465 +++++++
 msm8974/liboverlay/pipes/overlayGenPipe.cpp |  179 +++
 msm8974/liboverlay/pipes/overlayGenPipe.h   |  101 ++
 msm8974/libqdutils/Android.mk               |   27 +
 msm8974/libqdutils/comptype.cpp             |   33 +
 msm8974/libqdutils/comptype.h               |   82 ++
 msm8974/libqdutils/idle_invalidator.cpp     |   92 ++
 msm8974/libqdutils/idle_invalidator.h       |   60 +
 msm8974/libqdutils/mdp_version.cpp          |  171 +++
 msm8974/libqdutils/mdp_version.h            |  120 ++
 msm8974/libqdutils/profiler.cpp             |  190 +++
 msm8974/libqdutils/profiler.h               |  108 ++
 msm8974/libqdutils/qdMetaData.cpp           |   95 ++
 msm8974/libqdutils/qdMetaData.h             |   94 ++
 msm8974/libqservice/Android.mk              |   17 +
 msm8974/libqservice/IQClient.cpp            |   75 ++
 msm8974/libqservice/IQClient.h              |   53 +
 msm8974/libqservice/IQService.cpp           |  166 +++
 msm8974/libqservice/IQService.h             |   69 ++
 msm8974/libqservice/QService.cpp            |   87 ++
 msm8974/libqservice/QService.h              |   59 +
 msm8994/Android.mk                          |    5 +-
 msm8994/common.mk                           |    2 +-
 msm8994/libcopybit/Android.mk               |    3 -
 msm8994/libgralloc/Android.mk               |    6 -
 msm8994/libhdmi/Android.mk                  |    2 -
 msm8994/libhwcomposer/Android.mk            |    2 -
 msm8994/libhwcomposer/hwc.cpp               |   33 +
 msm8994/libhwcomposer/hwc_vsync.cpp         |    3 +-
 msm8994/liblight/Android.mk                 |    3 -
 msm8994/libmemtrack/Android.mk              |    2 -
 msm8994/liboverlay/Android.mk               |    2 -
 msm8994/libqdutils/Android.mk               |    5 +-
 msm8994/libqservice/Android.mk              |    2 -
 msm8996/Android.mk                          |    5 +-
 msm8996/common.mk                           |    2 +-
 msm8996/hdmi_cec/Android.mk                 |    2 -
 msm8996/libcopybit/Android.mk               |    6 -
 msm8996/libgralloc/Android.mk               |    9 -
 msm8996/libgralloc1/Android.mk              |    7 +-
 msm8996/libgralloc1/gr_buf_mgr.cpp          |    4 +-
 msm8996/liblight/Android.mk                 |    3 -
 msm8996/libmemtrack/Android.mk              |    2 -
 msm8996/libqdutils/Android.mk               |    5 +-
 msm8996/libqservice/Android.mk              |    2 -
 msm8996/sdm/libs/core/Android.mk            |    2 -
 msm8996/sdm/libs/hwc/Android.mk             |    2 -
 msm8996/sdm/libs/hwc2/Android.mk            |    2 -
 msm8996/sdm/libs/utils/Android.mk           |    2 -
 msm8998/Android.mk                          |    5 +-
 msm8998/common.mk                           |   26 +-
 msm8998/gpu_tonemapper/Android.mk           |   11 +-
 msm8998/gpu_tonemapper/glengine.cpp         |   57 +-
 msm8998/hdmi_cec/Android.mk                 |    2 -
 msm8998/include/Android.mk                  |    9 +-
 msm8998/libcopybit/Android.mk               |    7 +
 msm8998/libdrmutils/Android.mk              |    4 +-
 msm8998/libgralloc1/Android.mk              |    4 +-
 msm8998/liblight/Android.mk                 |    3 -
 msm8998/libmemtrack/Android.mk              |    2 -
 msm8998/libqdutils/Android.mk               |    9 +-
 msm8998/libqservice/Android.mk              |    9 +-
 msm8998/sdm/libs/core/Android.mk            |   31 +-
 msm8998/sdm/libs/hwc2/Android.mk            |    2 -
 msm8998/sdm/libs/utils/Android.mk           |   18 +-
 249 files changed, 22794 insertions(+), 618 deletions(-)
```

### hardware/qcom/media

LOSUL: `LineageOS-UL/android_hardware_qcom_media` `refs/heads/lineage-19.1` -> `075f70c24c10173a861bd84cdd08926783f6680b`
Current HEAD: `900fdc81a13e8fe1ab495aab58b160a3777bf075`
Ahead/behind: LOSUL +22, current +96

Commits in `HEAD..LOSUL`:
- `99fb95c27` `99fb95c279f470e9eef6394dafe1f3a5a5666514` 2018-10-03 razorloves: media: Use generated kernel headers
- `81fecb903` `81fecb903db5db17171697919f53a9f2a07aeb47` 2017-08-27 Chirayu Desai: Revert "msm8974: remove from top level makefile"
- `b06dbd5ee` `b06dbd5ee247bf9f605018c489f00a8264b58c97` 2013-10-21 Deepak Verma: mm-video: venc: Correct a typo in variable name
- `60488c3d3` `60488c3d36e39b3b2b37ffbb30cc7bcc7aa09663` 2017-11-01 Rashed Abdel-Tawab: media: vdec: Include nativebase headers
- `76b0c8cd2` `76b0c8cd21c16d203ce1d7a5783ee21baa6d5c30` 2019-09-08 Alessandro Astone: media: drop byte typedef
- `35e6621c8` `35e6621c860816699a14cdc39211d05575fc7012` 2020-02-06 Elektroschmock: media: inform compilers of deliberate switch fallthrough
- `2ff3e348a` `2ff3e348ae46b5bfea3a7e733ea1820c520dcc57` 2020-09-22 Elektroschmock: media: Fix build warnings
- `f1c2ddbf8` `f1c2ddbf8c6f88d591e9f7a96bf70f753bc5e641` 2018-08-09 Lalit Kansara: Fix build error
- `0e5e45eb3` `0e5e45eb343cd503f4d72b3b79c17f887d42ddd4` 2020-11-15 Arne Coucheron: msm8974: media: Include display headers
- `b37dc126c` `b37dc126c3716a36cb87d895137751c44b1533ad` 2015-04-29 Abdulla Anam: msm8974: mm-video-v4l2: vdec: Remove DivxDrm Decrypt support
- `a34298a69` `a34298a69fba20ee986fff1e41282fe5dbc9dba8` 2020-11-15 Arne Coucheron: msm8974: media: Add media headers lib
- `4c1c087bb` `4c1c087bbaa21349d3fc2686dc7849455f9e3b8e` 2020-11-29 Elektroschmock: msm8974: Fix build warning
- `8f2abf187` `8f2abf1879e48068b86d57d8d67d799623a7157a` 2022-02-27 z3DD3r: msm8974: Fix compiler warnings
- `a80a1fb19` `a80a1fb19f80c113fdb4d4a2f691c627b7b1fcd0` 2016-09-11 Praveen Chavan: mm-video-legacy: venc: update allocation-size check for meta-buffer
- `1a810c54d` `1a810c54db88feda460f76f5dad16d7e01ee0c0e` 2014-09-30 Leena Winterrowd: mm-video: venc: Use correct flag for buffer index selection
- `56165d284` `56165d2848a37460b28c741d294e7a304d23371a` 2014-12-16 Praveen Chavan: mm-video: venc: update color format in port-def
- `a7438742c` `a7438742c2139e6c67ba6171945b1764a67abf76` 2013-07-23 Deva Ramasubramanian: mm-video: vidc: Remove hardcoding of BufCountActual
- `bb191439f` `bb191439ffa08a659978c999aab1df16a0883923` 2016-04-19 Praveen Chavan: mm-video-legacy: venc: update metadata-type used for HAL1 based  recording
- `0ba3e0d46` `0ba3e0d46c4a75c782f9cbacae90242b926e7451` 2016-06-09 Surajit Podder: libstagefrighthw: Remove padding in encoder_nativehandle_buffer_type
- `8d090f218` `8d090f21824e33457fc87f88af1f7cd38b7a8567` 2015-12-04 Keith Mok: Fix duplicated OMX.qcom.audio.decoder.aac entry
- `bdbf39af9` `bdbf39af9f518bc14137de6990272f09dc40b173` 2022-05-23 z3DD3r: msm8974: Silence log spam
- `075f70c24` `075f70c24c10173a861bd84cdd08926783f6680b` 2022-05-23 z3DD3r: msm8974: Move everything to vendor

Diffstat:
```
 Android.mk                                         |   6 +-
 METADATA                                           |   3 -
 msm8974/libc2dcolorconvert/Android.mk              |   7 +-
 msm8974/libstagefrighthw/Android.mk                |  15 ++-
 msm8974/libstagefrighthw/QComOMXMetadata.h         |   8 ++
 msm8974/mm-core/Android.mk                         |  46 ++-------
 msm8974/mm-core/omxcore/Android.mk                 |   8 +-
 msm8974/mm-core/src/8084/qc_registry_table.c       |  16 ----
 .../mm-core/src/8084/qc_registry_table_android.c   |  16 ----
 msm8974/mm-core/src/8226/qc_registry_table.c       |  13 ---
 .../mm-core/src/8226/qc_registry_table_android.c   |  13 ---
 msm8974/mm-core/src/8610/qc_registry_table.c       |  13 ---
 .../mm-core/src/8610/qc_registry_table_android.c   |  13 ---
 .../mm-core/src/8960/qc_registry_table_android.c   |  16 ----
 msm8974/mm-core/src/8974/qc_registry_table.c       |  13 ---
 .../mm-core/src/8974/qc_registry_table_android.c   |  13 ---
 msm8974/mm-core/src/msm8952/registry_table.c       |  13 ---
 .../mm-core/src/msm8952/registry_table_android.c   |  13 ---
 msm8974/mm-core/src/msm8992/registry_table.c       |  16 ----
 .../mm-core/src/msm8992/registry_table_android.c   |  16 ----
 msm8974/mm-core/src/msm8994/registry_table.c       |  16 ----
 .../mm-core/src/msm8994/registry_table_android.c   |  16 ----
 msm8974/mm-core/src/plutonium/registry_table.c     |  16 ----
 .../mm-core/src/plutonium/registry_table_android.c |  16 ----
 msm8974/mm-video-legacy/DivxDrmDecrypt/Android.mk  |   3 +-
 msm8974/mm-video-legacy/vidc/vdec.mk               |  17 ++--
 msm8974/mm-video-legacy/vidc/venc.mk               |  18 ++--
 .../mm-video-legacy/vidc/venc/inc/omx_video_base.h |  11 ++-
 .../vidc/venc/inc/video_encoder_device_copper.h    |   2 +-
 .../vidc/venc/src/omx_video_base.cpp               |  72 +++++++++-----
 .../vidc/venc/src/omx_video_encoder.cpp            |   3 +-
 .../vidc/venc/src/video_encoder_device.cpp         |   8 +-
 .../vidc/venc/src/video_encoder_device_copper.cpp  |  12 +--
 msm8974/mm-video-v4l2/Android.mk                   |   1 -
 msm8974/mm-video-v4l2/DivxDrmDecrypt/Android.mk    |  30 ------
 .../DivxDrmDecrypt/inc/DivXDrmDecrypt.h            |  49 ----------
 .../DivxDrmDecrypt/src/DivXDrmDecrypt.cpp          | 105 ---------------------
 msm8974/mm-video-v4l2/vidc/vdec.mk                 |  28 +++---
 msm8974/mm-video-v4l2/vidc/vdec/inc/mp4_utils.h    |   3 +-
 msm8974/mm-video-v4l2/vidc/vdec/inc/omx_vdec.h     |  10 --
 .../mm-video-v4l2/vidc/vdec/inc/omx_vdec_hevc.h    |  10 --
 .../mm-video-v4l2/vidc/vdec/src/omx_vdec_hevc.cpp  |  56 +----------
 .../vidc/vdec/src/omx_vdec_hevc_swvdec.cpp         |  43 +--------
 .../vidc/vdec/src/omx_vdec_msm8974.cpp             |  63 +------------
 msm8974/mm-video-v4l2/vidc/venc.mk                 |   8 +-
 .../vidc/venc/inc/video_encoder_device_v4l2.h      |   2 +-
 .../vidc/venc/src/omx_video_encoder.cpp            |   2 +-
 .../vidc/venc/src/video_encoder_device.cpp         |  10 +-
 .../vidc/venc/src/video_encoder_device_v4l2.cpp    |  12 +--
 msm8996/libc2dcolorconvert/Android.mk              |   3 -
 msm8996/libstagefrighthw/Android.mk                |   4 +-
 msm8996/mm-core/Android.mk                         |   9 --
 msm8996/mm-core/src/8952/registry_table.c          |  13 ---
 msm8996/mm-core/src/8952/registry_table_android.c  |  13 ---
 msm8996/mm-core/src/titanium/registry_table.c      |  13 ---
 .../mm-core/src/titanium/registry_table_android.c  |  13 ---
 msm8996/mm-video-v4l2/vidc/common/Android.mk       |   3 -
 msm8996/mm-video-v4l2/vidc/vdec/Android.mk         |   9 --
 msm8996/mm-video-v4l2/vidc/venc/Android.mk         |   9 --
 msm8996/videopp/Android.mk                         |   3 -
 msm8998/libc2dcolorconvert/Android.mk              |   7 +-
 msm8998/libstagefrighthw/Android.mk                |  12 ++-
 msm8998/mm-core/Android.mk                         |  61 +++++++-----
 msm8998/mm-video-v4l2/vidc/common/Android.mk       |   5 +-
 msm8998/mm-video-v4l2/vidc/vdec/Android.mk         |   8 +-
 msm8998/mm-video-v4l2/vidc/venc/Android.mk         |  13 +--
 66 files changed, 220 insertions(+), 897 deletions(-)
```

### packages/inputmethods/LatinIME

LOSUL: `LineageOS-UL/android_packages_inputmethods_LatinIME` `refs/heads/lineage-19.1` -> `e218a71c0c928fc2448e4b4342e31053cf099dd7`
Current HEAD: `e7667301e9740c8a7e780ec6d4529cb8ae6bd3e7`
Ahead/behind: LOSUL +10, current +0

Commits in `HEAD..LOSUL`:
- `b2b474fe97` `b2b474fe9713bbdd08c54a90e8cbe381b34ed1e7` 2015-06-25 wangjing: LatinIME: Fix to English dictionary can be added after deleting
- `08c35abb29` `08c35abb292e370a5228478be29432959e33ff16` 2018-03-06 suyan yang: Latin IME bug with deleted text will reappear after screen orientation changes
- `639222efe3` `639222efe3631713832c65e864eb1a6a5fe171a6` 2020-06-09 Pranav Vashi: Fix NPE in KeyboardTheme
- `0cb55d9090` `0cb55d9090af569783b37dcb0c272ac7dd35ef59` 2021-07-20 Pranav Vashi: LatinIME: Add libjni_latinimegoogle for swype
- `b9c591b4aa` `b9c591b4aaeaa352c91ba7b445f0727a85b78f63` 2015-06-17 Shaun Eaton: Add 5th number row to keyboard.
- `3fdab90f9d` `3fdab90f9d558cddc8a9256f72c1ca7b3bcb75d6` 2015-06-22 Shaun Eaton: Fixing layouts and adding 5th row to QWERTZ.
- `7140d454b4` `7140d454b433f3988473eb715d92adf00c6f5dab` 2019-04-04 azg: Update rows_east_slavic.xml
- `2ce296a897` `2ce296a897b5134e67d0b23d74bf3321a4316d7d` 2022-06-12 Pranav Vashi: LatinIME: Default to Material You theme
- `d7b9c16f0e` `d7b9c16f0e11a606b067dfad5265bf74f7dd99aa` 2023-11-06 khalvat-M: Merge remote-tracking branch 'LineageO/lineage-19.1' into lineage-19.1
- `e218a71c0c` `e218a71c0c928fc2448e4b4342e31053cf099dd7` 2025-04-04 khalvat-M: Merge remote-tracking branch 'github/lineage-19.1' into lineage-19.1

Diffstat:
```
 java/Android.bp                                    |  23 ++++
 java/assets/lib/libjni_latinimegoogle.so           | Bin 0 -> 943652 bytes
 java/assets/lib64/libjni_latinimegoogle.so         | Bin 0 -> 1112352 bytes
 java/res/xml-sw600dp/rowkeys_qwerty0.xml           |   6 +
 java/res/xml-sw600dp/rowkeys_qwerty0_left5.xml     |   9 ++
 java/res/xml-sw600dp/rowkeys_qwerty0_right5.xml    |   9 ++
 java/res/xml-sw600dp/rowkeys_qwertz0.xml           |   6 +
 java/res/xml-sw600dp/rowkeys_qwertz0_left5.xml     |   9 ++
 java/res/xml-sw600dp/rowkeys_qwertz0_right5.xml    |   9 ++
 java/res/xml-sw600dp/rows_arabic.xml               |   9 ++
 java/res/xml-sw600dp/rows_armenian_phonetic.xml    |   9 ++
 java/res/xml-sw600dp/rows_azerty.xml               |   9 ++
 java/res/xml-sw600dp/rows_bengali.xml              |   9 ++
 java/res/xml-sw600dp/rows_bulgarian.xml            |   9 ++
 java/res/xml-sw600dp/rows_bulgarian_bds.xml        |   9 ++
 java/res/xml-sw600dp/rows_colemak.xml              |   9 ++
 java/res/xml-sw600dp/rows_dvorak.xml               |   9 ++
 java/res/xml-sw600dp/rows_east_slavic.xml          |   9 ++
 java/res/xml-sw600dp/rows_farsi.xml                |   9 ++
 java/res/xml-sw600dp/rows_georgian.xml             |   9 ++
 java/res/xml-sw600dp/rows_greek.xml                |   9 ++
 java/res/xml-sw600dp/rows_hebrew.xml               |   9 ++
 java/res/xml-sw600dp/rows_hindi.xml                |   9 ++
 java/res/xml-sw600dp/rows_hindi_compact.xml        |   9 ++
 java/res/xml-sw600dp/rows_kannada.xml              |   9 ++
 java/res/xml-sw600dp/rows_khmer.xml                |   9 ++
 java/res/xml-sw600dp/rows_lao.xml                  |   9 ++
 java/res/xml-sw600dp/rows_malayalam.xml            |   9 ++
 java/res/xml-sw600dp/rows_marathi.xml              |   9 ++
 java/res/xml-sw600dp/rows_mongolian.xml            |   9 ++
 java/res/xml-sw600dp/rows_nepali_romanized.xml     |   9 ++
 java/res/xml-sw600dp/rows_nepali_traditional.xml   |   9 ++
 java/res/xml-sw600dp/rows_nordic.xml               |   9 ++
 java/res/xml-sw600dp/rows_qwerty.xml               | 144 ++++++---------------
 java/res/xml-sw600dp/rows_qwertz.xml               |   9 ++
 java/res/xml-sw600dp/rows_sinhala.xml              |   9 ++
 java/res/xml-sw600dp/rows_south_slavic.xml         |   9 ++
 java/res/xml-sw600dp/rows_spanish.xml              |   9 ++
 java/res/xml-sw600dp/rows_swiss.xml                |   9 ++
 java/res/xml-sw600dp/rows_symbols.xml              |  11 +-
 java/res/xml-sw600dp/rows_symbols_shift.xml        |  11 +-
 java/res/xml-sw600dp/rows_tamil.xml                |   9 ++
 java/res/xml-sw600dp/rows_telugu.xml               |   9 ++
 java/res/xml-sw600dp/rows_thai.xml                 |   9 ++
 java/res/xml/rowkeys_armenian_phonetic1.xml        |  40 +++---
 java/res/xml/rowkeys_azerty1.xml                   |  40 +++---
 java/res/xml/rowkeys_bulgarian1.xml                |  40 +++---
 java/res/xml/rowkeys_bulgarian_bds1.xml            |  40 +++---
 java/res/xml/rowkeys_colemak1.xml                  |  44 +++----
 java/res/xml/rowkeys_dvorak1.xml                   |  28 ++--
 java/res/xml/rowkeys_east_slavic1.xml              |  40 +++---
 java/res/xml/rowkeys_georgian1.xml                 |  80 ++++++------
 java/res/xml/rowkeys_greek1.xml                    |  44 +++----
 java/res/xml/rowkeys_hebrew1.xml                   |  48 +++----
 java/res/xml/rowkeys_hindi1.xml                    |  40 +++---
 java/res/xml/rowkeys_hindi_compact1.xml            |  40 +++---
 java/res/xml/rowkeys_kannada1.xml                  |  40 +++---
 java/res/xml/rowkeys_khmer1.xml                    |  40 +++---
 java/res/xml/rowkeys_lao1.xml                      |  36 +++---
 java/res/xml/rowkeys_malayalam1.xml                |  40 +++---
 java/res/xml/rowkeys_marathi1.xml                  |  40 +++---
 java/res/xml/rowkeys_mongolian1.xml                |  40 +++---
 java/res/xml/rowkeys_nepali_romanized1.xml         |  40 +++---
 java/res/xml/rowkeys_nepali_traditional1.xml       |  40 +++---
 java/res/xml/rowkeys_qwerty0.xml                   |   6 +
 java/res/xml/rowkeys_qwerty0_left5.xml             |   9 ++
 java/res/xml/rowkeys_qwerty0_right5.xml            |   9 ++
 java/res/xml/rowkeys_qwerty1.xml                   |  55 +++++++-
 java/res/xml/rowkeys_qwertz0.xml                   |   6 +
 java/res/xml/rowkeys_qwertz0_left5.xml             |   9 ++
 java/res/xml/rowkeys_qwertz0_right5.xml            |   9 ++
 java/res/xml/rowkeys_qwertz1.xml                   |  40 +++---
 java/res/xml/rowkeys_sinhala1.xml                  |  40 +++---
 java/res/xml/rowkeys_south_slavic1.xml             |  40 +++---
 java/res/xml/rowkeys_symbols0.xml                  |  14 ++
 java/res/xml/rowkeys_symbols1.xml                  |  71 ++--------
 java/res/xml/rowkeys_tamil1.xml                    |  40 +++---
 java/res/xml/rowkeys_telugu1.xml                   |  40 +++---
 java/res/xml/rowkeys_thai1.xml                     |  36 +++---
 java/res/xml/rows_arabic.xml                       |   6 +
 java/res/xml/rows_armenian_phonetic.xml            |   6 +
 java/res/xml/rows_azerty.xml                       |   6 +
 java/res/xml/rows_bengali.xml                      |   6 +
 java/res/xml/rows_bulgarian.xml                    |   6 +
 java/res/xml/rows_bulgarian_bds.xml                |   6 +
 java/res/xml/rows_colemak.xml                      |   6 +
 java/res/xml/rows_dvorak.xml                       |   8 +-
 java/res/xml/rows_east_slavic.xml                  |   6 +
 java/res/xml/rows_farsi.xml                        |   6 +
 java/res/xml/rows_georgian.xml                     |   6 +
 java/res/xml/rows_greek.xml                        |   6 +
 java/res/xml/rows_hebrew.xml                       |   6 +
 java/res/xml/rows_hindi.xml                        |   6 +
 java/res/xml/rows_hindi_compact.xml                |   6 +
 java/res/xml/rows_kannada.xml                      |   6 +
 java/res/xml/rows_khmer.xml                        |   6 +
 java/res/xml/rows_lao.xml                          |   6 +
 java/res/xml/rows_malayalam.xml                    |   6 +
 java/res/xml/rows_marathi.xml                      |   6 +
 java/res/xml/rows_mongolian.xml                    |   6 +
 java/res/xml/rows_nepali_romanized.xml             |   6 +
 java/res/xml/rows_nepali_traditional.xml           |   6 +
 java/res/xml/rows_nordic.xml                       |   6 +
 java/res/xml/rows_qwerty.xml                       |   6 +
 java/res/xml/rows_qwertz.xml                       |   6 +
 java/res/xml/rows_sinhala.xml                      |   6 +
 java/res/xml/rows_south_slavic.xml                 |   6 +
 java/res/xml/rows_spanish.xml                      |   6 +
 java/res/xml/rows_swiss.xml                        |   6 +
 java/res/xml/rows_symbols.xml                      |   8 +-
 java/res/xml/rows_symbols_shift.xml                |   8 +-
 java/res/xml/rows_tamil.xml                        |   6 +
 java/res/xml/rows_telugu.xml                       |   6 +
 java/res/xml/rows_thai.xml                         |   6 +
 .../dictionarypack/DictionaryProvider.java         |   3 +-
 .../inputmethod/keyboard/KeyboardTheme.java        |   4 +-
 .../inputmethod/latin/inputlogic/InputLogic.java   |  12 ++
 117 files changed, 1306 insertions(+), 718 deletions(-)
```

### packages/modules/adb

LOSUL: `LineageOS-UL/android_packages_modules_adb` `refs/heads/lineage-19.1` -> `d37d905f6609b7522ba017a21c4d9b8e4491b6a2`
Current HEAD: `ff1aa1f2309bcd12750fb4838ea4ca25fe644042`
Ahead/behind: LOSUL +4, current +8441

Commits in `HEAD..LOSUL`:
- `c00ecb55` `c00ecb55c1b9370cf458065e91e34d94c92b5195` 2022-04-22 Khalvat-M: Initial commit
- `62547ea7` `62547ea7872737965a993319b2acf5c9ff2bd783` 2022-04-22 Khalvat-M: import sources
- `614f92cf` `614f92cfc4355173ddc9d401a3d7722bc405a113` 2021-10-07 Arne Coucheron: adb: Bring back support for legacy FunctionFS
- `d37d905f` `d37d905f6609b7522ba017a21c4d9b8e4491b6a2` 2022-06-07 Michael Bestas: Merge tag 'android-12.1.0_r7' into staging/lineage-19.1_merge-android-12.1.0_r7

Diffstat:
```
 Android.bp            |   9 +-
 daemon/auth.cpp       |   6 +-
 daemon/usb.cpp        |  26 +++-
 daemon/usb_dummy.cpp  |  42 +++++++
 daemon/usb_legacy.cpp | 327 ++++++++++++++++++++++++++++++++++++++++++++++++++
 daemon/usb_legacy.h   |  68 +++++++++++
 transport.cpp         |   2 +
 transport.h           |   8 +-
 transport_legacy.cpp  | 212 ++++++++++++++++++++++++++++++++
 9 files changed, 690 insertions(+), 10 deletions(-)
```

### packages/apps/Nfc

LOSUL: `LineageOS-UL/android_packages_apps_Nfc` `refs/heads/lineage-19.1` -> `d35765b96031546a606eceb00d75aacde97c9ebc`
Current HEAD: `6843411d7c04139033dc38dd3dc5ed0a72bf8b1a`
Ahead/behind: LOSUL +12, current +3

Commits in `HEAD..LOSUL`:
- `faec2076` `faec20769052b5d142fbc64a9b01739fc20b392d` 2017-04-10 Adrian DC: NFC: Restore legacy NXP stack
- `89d55857` `89d55857d15a551cf9bc35aca4051e2c096028f7` 2017-04-05 Adrian DC: nxp: jni: Forward-port the stack sources
- `0827e98a` `0827e98a905fff8d17679813286511dd832dec0e` 2017-11-02 Bruno Martins: nxp: NativeNfcManager: Implement missing inherited abstract methods
- `37cc663f` `37cc663f6aa4e5c57f1e31d38c3abba0f6665900` 2017-07-18 Steven Moreland: nxp: jni: use proper nativehelper headers
- `5be443f4` `5be443f4677cc86e77e1c14eeb8984febc98bee2` 2018-03-10 Adrian DC: nxp: jni: Remove unused variables and functions
- `0f041c13` `0f041c13215968c26394ad2551d7b29837452649` 2018-08-11 Adrian DC: nxp: jni: Implement AOSP P abstract methods
- `f7803674` `f7803674eaced2be189e78c0d7803656a933b269` 2019-09-15 Alessandro Astone: nxp: Q api updates
- `0f93232f` `0f93232f46c4a7eaddb3f0b59d2910f66a994460` 2020-12-29 Adrian DC: nxp: Add support for Android 11 API changes
- `4579929a` `4579929a42b70e270cd10bc6d94a68fedb250a27` 2021-10-17 TARKZiM: nxp: Add support for Android 12 API changes
- `3d4bf0f7` `3d4bf0f7634fe453d8205d2a5f26bbcd92e57ed9` 2023-08-30 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `743cfabd` `743cfabdb7d97a5194d6b1ce4232b95198cd7275` 2023-09-18 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `d35765b9` `d35765b96031546a606eceb00d75aacde97c9ebc` 2024-02-24 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1

Diffstat:
```
 Android.bp                                         |   18 +
 nxp/Android.mk                                     |    3 +
 nxp/jni/Android.mk                                 |   35 +
 nxp/jni/com_android_nfc.cpp                        |  515 ++++
 nxp/jni/com_android_nfc.h                          |  274 +++
 ..._android_nfc_NativeLlcpConnectionlessSocket.cpp |  252 ++
 .../com_android_nfc_NativeLlcpServiceSocket.cpp    |  230 ++
 nxp/jni/com_android_nfc_NativeLlcpSocket.cpp       |  448 ++++
 nxp/jni/com_android_nfc_NativeNfcManager.cpp       | 2463 ++++++++++++++++++++
 nxp/jni/com_android_nfc_NativeNfcTag.cpp           | 1226 ++++++++++
 nxp/jni/com_android_nfc_NativeP2pDevice.cpp        |  475 ++++
 nxp/jni/com_android_nfc_list.cpp                   |  213 ++
 nxp/jni/com_android_nfc_list.h                     |   49 +
 .../nfc/dhimpl/NativeLlcpConnectionlessSocket.java |   78 +
 .../nfc/dhimpl/NativeLlcpServiceSocket.java        |   53 +
 .../com/android/nfc/dhimpl/NativeLlcpSocket.java   |   99 +
 .../com/android/nfc/dhimpl/NativeNfcManager.java   |  478 ++++
 nxp/src/com/android/nfc/dhimpl/NativeNfcTag.java   |  832 +++++++
 .../com/android/nfc/dhimpl/NativeP2pDevice.java    |   83 +
 src/com/android/nfc/NfcService.java                |   47 +-
 .../nfc/cardemulation/HostEmulationManager.java    |   27 -
 21 files changed, 7829 insertions(+), 69 deletions(-)
```

### system/bpf

LOSUL: `LineageOS-UL/android_system_bpf` `refs/heads/lineage-19.1` -> `8a936bb877b9b2295ca71164db40fe493251197f`
Current HEAD: `bb1485f836d496570a337f6d7b809a3e44191f71`
Ahead/behind: LOSUL +3, current +1111

Commits in `HEAD..LOSUL`:
- `c65ad51` `c65ad517a5323962a1a9b1c00951dd88ca6e3704` 2022-04-19 Khalvat-M: Initial commit
- `1168cde` `1168cdeec572e60f51d69bd75763d0ec8073b646` 2022-04-19 Khalvat-M: mimimal initial android-12.1.0_r4
- `8a936bb` `8a936bb877b9b2295ca71164db40fe493251197f` 2021-07-10 SagarMakhar: Ignore bpf errors for < 4.9 kernels

Diffstat:
```
 README.md               |  1 +
 bpfloader/BpfLoader.cpp | 27 ++++++++++++++++-----------
 2 files changed, 17 insertions(+), 11 deletions(-)
```

### system/core

LOSUL: `LineageOS-UL/android_system_core` `refs/heads/lineage-19.1` -> `2fa0d41c7e8ae62375725b7426dfce9ef758c591`
Current HEAD: `1dd6bab94356caa929a505fe5059954536b21a0a`
Ahead/behind: LOSUL +5, current +0

Commits in `HEAD..LOSUL`:
- `b2e4ef672a` `b2e4ef672a6fb0a7db72ec1a4ae072c30f439515` 2015-06-24 Sauhard Pande: Camera: Add feature extensions
- `633828eeda` `633828eeda53e45aba2bc01e9b0183de8a80aa53` 2023-02-19 Dmitry Gruzd: Merge branch 'LineageOS:lineage-19.1' into lineage-19.1
- `c41ab09532` `c41ab0953288a54f99eb759e92d11ff105922257` 2023-08-02 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `feb19c5469` `feb19c54695ccba0691e1f217f5deae3092af97b` 2024-02-24 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `2fa0d41c7e` `2fa0d41c7e8ae62375725b7426dfce9ef758c591` 2025-04-04 khalvat-M: Merge remote-tracking branch 'github/lineage-19.1' into lineage-19.1

Diffstat:
```
 libsystem/include/system/camera.h | 53 ++++++++++++++++++++++++++++++++++++++-
 1 file changed, 52 insertions(+), 1 deletion(-)
```

### system/netd

LOSUL: `LineageOS-UL/android_system_netd` `refs/heads/lineage-19.1` -> `ae1f1bfcfa0091e8783fb0457164be5bd76668de`
Current HEAD: `bb0df47d330bed1f1bfa59ffa54834da4c87b043`
Ahead/behind: LOSUL +2, current +0

Commits in `HEAD..LOSUL`:
- `e3c9266d` `e3c9266d2c149f02704268c3a5a0fe1f78b5ae3b` 2021-10-05 SagarMakhar: Ignore netd errors for < 4.9 kernels
- `ae1f1bfc` `ae1f1bfcfa0091e8783fb0457164be5bd76668de` 2018-09-01 Lukas0610: netd: Allow devices to force-add directly-connected routes

Diffstat:
```
 server/Android.bp          |  5 ++++-
 server/Controllers.cpp     |  5 ++++-
 server/RouteController.cpp | 24 ++++++++++++++++++++++++
 server/RouteController.h   |  3 +++
 4 files changed, 35 insertions(+), 2 deletions(-)
```

### system/sepolicy

LOSUL: `LineageOS-UL/android_system_sepolicy` `refs/heads/lineage-19.1` -> `58c5a14336d09b5009bc6c24fd0a0af6c9ff3994`
Current HEAD: `3ad11c72adae8f5aaf231c18d49bfe673095f43d`
Ahead/behind: LOSUL +18, current +31936

Commits in `HEAD..LOSUL`:
- `7be737429` `7be7374290fc2e40c058e1e9611eae740c1d89ed` 2022-04-22 Khalvat-M: Initial commit
- `1d1b1973e` `1d1b1973e2962a26443cb847b7d1b2d37a1503f9` 2022-04-22 Khalvat-M: import minimal sources
- `e1ca7e899` `e1ca7e899d7334433a579943807b991357cf17d7` 2018-09-25 Vladimir Oltean: Fix storaged access to /sys/block/mmcblk0/stat after 48027a00
- `9c0571a0b` `9c0571a0b79fa975c5c49ce148401b570aff38bc` 2020-11-12 Kevin F. Haggerty: sepolicy: Treat proc-based DT fstab the same and sys-based
- `fb4121f8b` `fb4121f8b76f6820a989493b61afadfb6e0ea41a` 2020-11-12 Kevin F. Haggerty: Allow init to write to /proc/cpu/alignment
- `e47167824` `e471678247d796d8b76d9f7979d733f844da4dac` 2022-06-07 Michael Bestas: Merge tag 'android-12.1.0_r7' into staging/lineage-19.1_merge-android-12.1.0_r7
- `b250c4eb4` `b250c4eb47486dce7c5579a660281a05529a8c4b` 2021-06-03 xiaohuin: sepolicy: allow recovery to operate devpts and kmsg
- `1ee3a34b6` `1ee3a34b65edbd64b0d9afe276ca46512ad91fdc` 2022-05-14 Aaron Kling: Give mediaprovider_app mlstrustedsubject
- `f8ad2c601` `f8ad2c60111e1218360c8eb05f3eff8991385071` 2020-04-07 LuK1337: sepolicy: Add sdcard_posix_contextmount_type attribute
- `34739aef2` `34739aef20dc71382cb29d2300410d905edba981` 2022-06-23 Nolen Johnson: Re-order inclusion of mlstrustedsubject to avoid issues
- `b566931c7` `b566931c72d865a07034a246376270e870945cf1` 2022-06-23 Nolen Johnson: sepolicy: Add sdcard_posix_contextmount_type attribute to API 32
- `9cb71dc2c` `9cb71dc2ca3598b160762b19f8c36eba6e7efe2d` 2022-06-24 Aaron Kling: sepolicy: Partial revert Add sdcard_posix_contextmount_type attribute
- `e38c3a86e` `e38c3a86edf4ba534e5457c5fcddf7fdc8fbc215` 2022-07-17 Nolen Johnson: private: Exempt system_app from adbd_config_prop neverallow
- `dc611dc7d` `dc611dc7d10ae2825673d2f50c787a1f5ca65b2a` 2022-07-19 nift4: fixup! private: Exempt system_app from adbd_config_prop neverallow
- `f656c9413` `f656c9413c5436f5a739442b281432a945acd483` 2022-02-16 Thiébaud Weksteen: Partial Associate hal_service_type with all HAL services
- `a0b2ff338` `a0b2ff3384698a21e7786d359afbca50dd27ec93` 2024-02-21 LuK1337: fixup! Partial Associate hal_service_type with all HAL services
- `8cbaeac80` `8cbaeac806df1bbd74f680c3a1c199c7e96bef51` 2024-06-25 Nikolay Elenkov: RESTRICT AUTOMERGE Allow system_server to call IKeystoreMaintenance.deleteAllKeys()
- `58c5a1433` `58c5a14336d09b5009bc6c24fd0a0af6c9ff3994` 2024-06-25 Nikolay Elenkov: fixup! RESTRICT AUTOMERGE Allow system_server to call IKeystoreMaintenance.deleteAllKeys()

Diffstat:
```
 README.md                                              | 1 +
 prebuilts/api/29.0/private/compat/26.0/26.0.ignore.cil | 1 +
 prebuilts/api/29.0/private/compat/27.0/27.0.ignore.cil | 1 +
 prebuilts/api/29.0/private/compat/28.0/28.0.ignore.cil | 1 +
 prebuilts/api/29.0/private/storaged.te                 | 5 +++++
 prebuilts/api/29.0/public/file.te                      | 1 +
 prebuilts/api/30.0/private/compat/26.0/26.0.ignore.cil | 1 +
 prebuilts/api/30.0/private/compat/27.0/27.0.ignore.cil | 1 +
 prebuilts/api/30.0/private/compat/28.0/28.0.ignore.cil | 1 +
 prebuilts/api/30.0/private/compat/29.0/29.0.ignore.cil | 1 +
 prebuilts/api/30.0/private/storaged.te                 | 5 +++++
 prebuilts/api/30.0/public/file.te                      | 1 +
 prebuilts/api/31.0/private/compat/26.0/26.0.ignore.cil | 1 +
 prebuilts/api/31.0/private/compat/27.0/27.0.ignore.cil | 1 +
 prebuilts/api/31.0/private/compat/28.0/28.0.ignore.cil | 1 +
 prebuilts/api/31.0/private/compat/29.0/29.0.ignore.cil | 1 +
 prebuilts/api/31.0/private/compat/30.0/30.0.ignore.cil | 1 +
 prebuilts/api/31.0/private/storaged.te                 | 5 +++++
 prebuilts/api/31.0/public/file.te                      | 1 +
 prebuilts/api/32.0/private/compat/26.0/26.0.ignore.cil | 3 +++
 prebuilts/api/32.0/private/compat/27.0/27.0.ignore.cil | 3 +++
 prebuilts/api/32.0/private/compat/28.0/28.0.ignore.cil | 3 +++
 prebuilts/api/32.0/private/compat/29.0/29.0.ignore.cil | 3 +++
 prebuilts/api/32.0/private/compat/30.0/30.0.ignore.cil | 3 +++
 prebuilts/api/32.0/private/compat/31.0/31.0.ignore.cil | 3 +++
 prebuilts/api/32.0/private/genfs_contexts              | 2 ++
 prebuilts/api/32.0/private/storaged.te                 | 5 +++++
 prebuilts/api/32.0/public/file.te                      | 3 +++
 prebuilts/api/32.0/public/init.te                      | 2 ++
 prebuilts/api/32.0/public/ueventd.te                   | 3 +++
 prebuilts/api/32.0/public/uncrypt.te                   | 3 +++
 prebuilts/api/32.0/public/update_engine_common.te      | 3 +++
 prebuilts/api/32.0/public/vold.te                      | 3 +++
 private/compat/26.0/26.0.ignore.cil                    | 3 +++
 private/compat/27.0/27.0.ignore.cil                    | 3 +++
 private/compat/28.0/28.0.ignore.cil                    | 3 +++
 private/compat/29.0/29.0.ignore.cil                    | 3 +++
 private/compat/30.0/30.0.ignore.cil                    | 3 +++
 private/compat/31.0/31.0.ignore.cil                    | 3 +++
 private/genfs_contexts                                 | 2 ++
 private/storaged.te                                    | 5 +++++
 public/file.te                                         | 3 +++
 public/init.te                                         | 2 ++
 public/ueventd.te                                      | 3 +++
 public/uncrypt.te                                      | 3 +++
 public/update_engine_common.te                         | 3 +++
 public/vold.te                                         | 3 +++
 47 files changed, 115 insertions(+)
```

### vendor/lineage

LOSUL: `LineageOS-UL/android_vendor_lineage` `refs/heads/lineage-19.1` -> `41e277ea260ac0246f2e735dcba8985e50ac0d39`
Current HEAD: `48deacfcdcdd6338c5b1cf88e53364db92adf854`
Ahead/behind: LOSUL +12, current +3

Commits in `HEAD..LOSUL`:
- `5b77ff27` `5b77ff279ffe0bef6fef1fa57bc9db5b006feb7b` 2021-10-27 Kyle Harrison: soong: Update camera_in_mediaserver_defaults
- `1f7bb2e1` `1f7bb2e157a954d80d0721d31a82153ea161a817` 2023-01-12 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `daed832d` `daed832dd6301cc63da1624eb4364dcba35b8655` 2023-02-19 z3DD3r: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `2002103c` `2002103c28ddfb42d7b2c31fa1dd941e8712860c` 2023-03-25 z3DD3r: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `e45e9ef3` `e45e9ef39a7848ed8e485e6cff43bd2df61ade5d` 2023-04-25 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `c2630193` `c263019338640b936d8c89e2f015c3e1de2d3df2` 2023-05-25 Khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `bb57a933` `bb57a933bef10cc2a63cc1d2b21a9e4aab79b775` 2023-07-11 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `dabfc792` `dabfc7928ea1b8915ac1be6edc9a5cc41c4493af` 2023-07-27 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `a7fb4387` `a7fb43870077dd62d348196e27d2ba5daa6ddbcb` 2023-11-06 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `a86bcc95` `a86bcc9560ce514591dbf2039a4837ba276dc1ac` 2023-12-11 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `540d4fc2` `540d4fc2ba3c1bdcb33372b6d4547355f92673a0` 2024-02-24 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1
- `41e277ea` `41e277ea260ac0246f2e735dcba8985e50ac0d39` 2024-05-07 khalvat-M: Merge remote-tracking branch 'LineageOS/lineage-19.1' into lineage-19.1

Diffstat:
```
 build/envsetup.sh       |   2 +-
 build/soong/Android.bp  |   1 +
 build/tools/repopick.py | 498 ++++++++++++++++++++++++++++++++++++++++++++++++
 config/common.mk        |   5 -
 4 files changed, 500 insertions(+), 6 deletions(-)
```
