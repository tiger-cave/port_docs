# LineageOS 19.1 Legacy Port Notes

This repository records the LineageOS 19.1 legacy-device compatibility work for the msm8960/aries port.

Branch:

- `lineage-19.1`

## Scope

The imported records focus on compatibility changes needed on top of a LineageOS 19.1 baseline.

The qcom HAL repositories are tracked separately:

- `hardware/qcom-caf/msm8960/audio`
- `hardware/qcom-caf/msm8960/display`
- `hardware/qcom-caf/msm8960/media`

Those HAL repositories should use branch:

- `lineage-19.1-caf-8960`

This document summarizes the non-HAL framework/system-side work.

## Main Change Groups

### Runtime and old-kernel compatibility

Repositories:

- `art`
- `bionic`
- `external/jemalloc_new`
- `external/perfetto`
- `packages/modules/adb`
- `system/bpf`
- `system/netd`
- `system/sepolicy`

Purpose:

- Relax `memfd_create()` version assumptions for older kernels.
- Restore compatibility behavior needed by pre-P userspace and legacy libc expectations.
- Switch runtime allocation behavior back to jemalloc-oriented assumptions.
- Restore legacy FunctionFS support in adb.
- Avoid hard failures from BPF/netd features that require newer kernels.
- Add SELinux allowances and compatibility policy needed by old device trees and kernels.

### Camera HAL1 and legacy media framework

Repositories:

- `frameworks/av`
- `frameworks/base`
- `system/core`
- `vendor/lineage`

Purpose:

- Restore camera HAL1 framework support.
- Allow legacy camera HAL usage through mediaserver-era paths where needed.
- Add camera feature extension hooks used by device-side legacy camera code.
- Keep `camera_in_mediaserver_defaults` aligned with the legacy camera model.
- Preserve target-side security/upstream fixes rather than reverting them to match LOSUL exactly.

Important local follow-up:

- `frameworks/av`: removed stale `qti_camera_device_defaults` usage after checking LOSUL final state.
- `frameworks/av`: added NuPlayer crash avoidance when codec loading fails.

### Radio, telephony, and legacy wifi

Repositories:

- `frameworks/opt/telephony`
- `hardware/ril`
- `hardware/lineage/interfaces`

Purpose:

- Restore old RIL stack compatibility, including RIL v6/v8/v9 handling.
- Fix manual network selection for old modems.
- Tune rild Binder buffer behavior.
- Make RIL command headers overlayable by devices.
- Add legacy wifi dynamic interface handling.

### Build system compatibility

Repository:

- `build/soong`

Purpose:

- Backport the sharded javac classpath fix:
  - `Prepend header jar for sharded javac compilation`

This fixes failures where framework source methods exist, but javac resolves a stripped stub class first during sharded compilation.

Observed symptom:

- `HwAudioSource.java` failed to resolve methods such as `AudioPatch.sources()`, `AudioPatch.sinks()`, `AudioPortConfig.port()`, and `AudioPort.activeConfig()`.

### SurfaceFlinger behavior

Repository:

- `frameworks/native`

Purpose:

- Restore/adjust SurfaceFlinger behavior around backpressure propagation, frame cleanup, virtual display cleanup, and jank reduction.

This group is separate from the LOSUL camera/runtime migration and should remain documented as a local display/runtime behavior change.

## Imported Detailed Records

The original generated and hand-maintained records are kept under `docs/`:

- `docs/losul-migration-record.md`
- `docs/losul_necessary_diffs_README.md`
- `docs/losul_existing_compare.md`
- `docs/losul_nonmerge_commit_contents.md`

Recommended reading order:

1. `docs/losul-migration-record.md`
2. `docs/losul_necessary_diffs_README.md`
3. `docs/losul_existing_compare.md`
4. `docs/losul_nonmerge_commit_contents.md`

## Documentation Gaps To Keep In Mind

The imported migration record is useful, but some sections reflect the state at the time they were written.

Known follow-up items:

- Add final GitHub publishing notes once all `tiger-cave` repositories are verified.
- Refresh Xiaomi device/vendor/kernel HEAD references if those repositories become part of the published port scope.
- Keep `build/soong` and `frameworks/native` documented separately from LOSUL-derived patch groups.
