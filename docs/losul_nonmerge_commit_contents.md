# LOSUL non-merge commit contents

## art

### `9da36c978e` Initial commit

- full: `9da36c978e6f8ec53b91901f9a118e15be35e6c4`
- date/author: 2022-04-22 Khalvat-M

Files:
- `A	README.md`

Stat:
```
README.md | 1 +
 1 file changed, 1 insertion(+)
```

### `81d3842213` minimal source of art

- full: `81d38422139cf7934c8193fa84aa4261a6ecaba6`
- date/author: 2022-04-22 Khalvat-M

Files:
- `A	.clang-format`
- `A	.gitignore`
- `A	Android.bp`
- `A	Android.mk`
- `A	CPPLINT.cfg`
- `A	CleanSpec.mk`
- `A	METADATA`
- `A	MODULE_LICENSE_APACHE2`
- `A	NOTICE`
- `A	OWNERS`
- `A	PREUPLOAD.cfg`
- `A	TEST_MAPPING`
- `A	adbconnection/Android.bp`
- `A	adbconnection/adbconnection.cc`
- `A	adbconnection/adbconnection.h`
- `A	benchmark/Android.bp`
- `A	benchmark/const-class/info.txt`
- `A	benchmark/const-class/src/ConstClassBenchmark.java`
- `A	benchmark/const-string/info.txt`
- `A	benchmark/const-string/src/ConstStringBenchmark.java`
- `A	benchmark/jni-perf/info.txt`
- `A	benchmark/jni-perf/perf_jni.cc`
- `A	benchmark/jni-perf/src/JniPerfBenchmark.java`
- `A	benchmark/jni_loader.cc`
- `A	benchmark/jobject-benchmark/info.txt`
- `A	benchmark/jobject-benchmark/jobject_benchmark.cc`
- `A	benchmark/jobject-benchmark/src/JObjectBenchmark.java`
- `A	benchmark/micro-native/micro_native.cc`
- `A	benchmark/scoped-primitive-array/info.txt`
- `A	benchmark/scoped-primitive-array/scoped_primitive_array.cc`
- `A	benchmark/scoped-primitive-array/src/ScopedPrimitiveArrayBenchmark.java`
- `A	benchmark/string-indexof/info.txt`
- `A	benchmark/string-indexof/src/StringIndexOfBenchmark.java`
- `A	benchmark/stringbuilder-append/info.txt`
- `A	benchmark/stringbuilder-append/src/StringBuilderAppendBenchmark.java`
- `A	benchmark/type-check/info.txt`
- `A	benchmark/type-check/src/TypeCheckBenchmark.java`
- `A	build/Android.bp`
- `A	build/Android.common.mk`
- `A	build/Android.common_build.mk`
- `A	build/Android.common_path.mk`
- `A	build/Android.common_test.mk`
- `A	build/Android.cpplint.mk`
- `A	build/Android.gtest.mk`
- `A	build/README.md`
- `A	build/SoongConfig.bp`
- `A	build/apex/Android.bp`
- `A	build/apex/art_apex_test.py`
- `A	build/apex/com.android.art.avbpubkey`
- `A	build/apex/com.android.art.pem`
- `A	build/apex/com.android.art.pk8`
- `A	build/apex/com.android.art.x509.pem`
- `A	build/apex/linker.config.json`
- `A	build/apex/manifest-art.json`
- `A	build/apex/runtests.sh`
- `A	build/apex/test_apex_manifest.json`
- `A	build/art.go`
- `A	build/boot/Android.bp`
- `A	build/boot/boot-image-profile.txt`
- `A	build/boot/hiddenapi/OWNERS`
- `A	build/boot/hiddenapi/hiddenapi-blocked.txt`
- `A	build/boot/hiddenapi/hiddenapi-max-target-o-low-priority.txt`
- `A	build/boot/hiddenapi/hiddenapi-unsupported-packages.txt`
- `A	build/boot/preloaded-classes`
- `A	build/build-art-module.sh`
- `A	build/codegen.go`
- `A	build/makevars.go`
- `A	build/sdk/Android.bp`
- `A	cmdline/Android.bp`
- `A	cmdline/README.md`
- `A	cmdline/cmdline.h`
- `A	cmdline/cmdline_parse_result.h`
- `A	cmdline/cmdline_parser.h`
- `A	cmdline/cmdline_parser_test.cc`
- `A	cmdline/cmdline_result.h`
- `A	cmdline/cmdline_type_parser.h`
- `A	cmdline/cmdline_types.h`
- `A	cmdline/detail/cmdline_debug_detail.h`
- `A	cmdline/detail/cmdline_parse_argument_detail.h`
- `A	cmdline/detail/cmdline_parser_detail.h`
- ... 8877 more

Stat:
```
 tools/stream-trace-converter.py                    |   210 +
 tools/symbolize.sh                                 |    75 +
 tools/test_presubmit.py                            |   159 +
 tools/tracefast-plugin/Android.bp                  |   103 +
 tools/tracefast-plugin/tracefast.cc                |   173 +
 tools/veridex/Android.bp                           |    64 +
 tools/veridex/Android.mk                           |    73 +
 tools/veridex/README.md                            |    14 +
 tools/veridex/api_list_filter.h                    |    74 +
 tools/veridex/appcompat.sh                         |    81 +
 tools/veridex/class_filter.h                       |    48 +
 tools/veridex/flow_analysis.cc                     |   799 +
 tools/veridex/flow_analysis.h                      |   228 +
 tools/veridex/hidden_api.cc                        |    94 +
 tools/veridex/hidden_api.h                         |   121 +
 tools/veridex/hidden_api_finder.cc                 |   262 +
 tools/veridex/hidden_api_finder.h                  |    64 +
 tools/veridex/precise_hidden_api_finder.cc         |   123 +
 tools/veridex/precise_hidden_api_finder.h          |    67 +
 tools/veridex/resolver.cc                          |   314 +
 tools/veridex/resolver.h                           |   100 +
 tools/veridex/veridex.cc                           |   347 +
 tools/veridex/veridex.h                            |   116 +
 tools/wrap-logcat.py                               |    64 +
 8957 files changed, 1173645 insertions(+)
```

### `e2c0e7664c` art: Conditionally remove version check for memfd_create()

- full: `e2c0e7664c1de5efdb659bdd9787c1ada6b434db`
- date/author: 2019-09-24 Nicholas Lim

Message body:
>  * This check is redundant as devices that lack
>    the memfd_create syscall will fail to boot
>    regardless of the check.
> This conditionally reverts commit 51f89d9.
> Change-Id: Ife2cebde713e14bd787f48628092650866e2ac09
> (cherry picked from commit dd1d9ba1851d96a8d4f55cd8e983fcee1519d953)

Files:
- `M	libartbase/Android.bp`
- `M	libartbase/base/memfd.cc`
- `M	libartbase/base/memfd.h`

Stat:
```
libartbase/Android.bp    | 5 ++++-
 libartbase/base/memfd.cc | 6 ++++++
 libartbase/base/memfd.h  | 3 +--
 3 files changed, 11 insertions(+), 3 deletions(-)
```

## bionic

### `ccad47bb7` Implement per-process target SDK version override.

- full: `ccad47bb7221627001965f695bc2788ca20ffc67`
- date/author: 2018-08-29 Danny Baumann

Files:
- `M	libc/arch-x86_64/string/avx2-wmemset-kbl.S`
- `M	linker/Android.bp`
- `M	linker/linker.cpp`

Stat:
```
libc/arch-x86_64/string/avx2-wmemset-kbl.S |  0
 linker/Android.bp                          |  1 +
 linker/linker.cpp                          | 13 ++++++++++++-
 3 files changed, 13 insertions(+), 1 deletion(-)
```

### `56e4ed04d` bionic: Sort and cache hosts file data for fast lookup

- full: `56e4ed04d5f058601f906e7aa9eb9a725d170e8d`
- date/author: 2016-06-17 Tom Marshall

Message body:
> The hosts file is normally searched linearly.  This is very slow when
> the file is large.  To mitigate this, read the hosts file and sort the
> entries in an in-memory cache.  When an address is requested via
> gethostbyname or getaddrinfo, binary search the cache.
> In case where the cache is not available, return a suitable error code
> and fall back to the existing lookup code.
> This has been written to behave as much like the existing lookup code as
> possible.  But note bionic and glibc differ in behavior for some corner
> cases.  Choose the most standard compliant behavior for these where
> possible.  Otherwise choose the behavior that seems most reasonable.
> RM-290
> Change-Id: I3b322883cbc48b0d76a0ce9d149b59faaac1dc58
> (cherry picked from commit ed4c3a6bd449a4ed70645071a440ae146f194116)
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `M	libc/dns/net/getaddrinfo.c`
- `A	libc/dns/net/hosts_cache.c`
- `A	libc/dns/net/hosts_cache.h`
- `M	libc/dns/net/sethostent.c`

Stat:
```
libc/dns/net/getaddrinfo.c |  10 +
 libc/dns/net/hosts_cache.c | 520 +++++++++++++++++++++++++++++++++++++++++++++
 libc/dns/net/hosts_cache.h |  23 ++
 libc/dns/net/sethostent.c  |   7 +
 4 files changed, 560 insertions(+)
```

### `ec28f70b7` bionic: Support wildcards in cached hosts file

- full: `ec28f70b7c1371e57d4566932c4ae9c4d92331ba`
- date/author: 2020-01-16 Tom Marshall

Message body:
> If an exact name is not found in the hosts file and the host name
> contains at least one dot, search for entries of the form "*.domain",
> where domain is the portion of the host name after the first dot.  If
> that is not found, repeat using the domain.
> Example: a.b.c.example.com would search for the following in turn:
> 	a.b.c.example.com
> 	*.b.c.example.com
> 	*.c.example.com
> 	*.example.com
> 	*.com
> Change-Id: I4b0bb81699151d5b371850daebf785e35ec9b180
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `M	libc/dns/net/hosts_cache.c`

Stat:
```
libc/dns/net/hosts_cache.c | 29 ++++++++++++++++++++++++++++-
 1 file changed, 28 insertions(+), 1 deletion(-)
```

### `955a47799` bionic: Squash of pre-P mutex behavior restoration

- full: `955a477992075aea647a312136484edb490a4faf`
- date/author: 2018-09-25 Ethan Chen

Message body:
> This is a squash of the following commits:
> Author: Ethan Chen <intervigil@gmail.com>
> Date:   Tue Sep 25 00:11:05 2018 -0700
>     Actually restore pre-P mutex behavior
>     Apps built against versions < P may not actually expect the EBUSY return
>     code, and may crash or otherwise misbehave. Check for target SDK
>     versions earlier than P when performing the IsMutexDestroyed check so
>     any invocation of HandleUsingDestroyedMutex is bypassed and pre-P mutex
>     behavior is restored.
>     See 9e989f12d1186231d97dac6d038db7955acebdf3 for the change that
>     introduced this new behavior.
>     Change-Id: I45f8882c9527c63eed1ef5820a5004b8958d58ea
> Author: nx111 <gd.zhangdz@gmail.com>
> Date:   Wed Oct 3 16:58:19 2018 +0800
>     bionic: Use legacy pthread_mutex_init() behavior on pre-P API levels
>     * Google's changes to pthread_mutex_init is breaking RIL
>       on certain Samsung devices like klte and hlte
>     * To resolve this, add a check for their new additions
>       to only apply the new behavior for P and higher APIs
>     Change-Id: I41335c5c436fa28a66d044e6634466556dfd7f95

Files:
- `M	libc/bionic/pthread_mutex.cpp`

Stat:
```
libc/bionic/pthread_mutex.cpp | 22 ++++++++++++++--------
 1 file changed, 14 insertions(+), 8 deletions(-)
```

### `61206352d` bionic: Make libstdc++ as product_available

- full: `61206352debc3a3c4f6f80549311acdf02d64bad`
- date/author: 2021-11-26 Shubham Bhise

Message body:
>  * Required for libjni_latinimegoogle
>    Build error : https://www.toptal.com/developers/hastebin/iruvelewuf.less
> Change-Id: I7b1d9062e687457208f6fbe9692931693dd8a2f4

Files:
- `M	libc/Android.bp`

Stat:
```
libc/Android.bp | 1 +
 1 file changed, 1 insertion(+)
```

### `23ba9e175` Revert "Add ability to build scudo-free 32-bit libc variant."

- full: `23ba9e17544d65ec347e6c75aba08c3dfdb82c2d`
- date/author: 2022-11-26 z3DD3r

Message body:
> This reverts commit 6e6ed4d6cd4081f0c755d2548a4752d9fcc157a2.

Files:
- `M	libc/Android.bp`

Stat:
```
libc/Android.bp | 54 +++++++++---------------------------------------------
 1 file changed, 9 insertions(+), 45 deletions(-)
```

### `1f383abed` Switch to jemalloc memory allocator

- full: `1f383abed28ce60b73700250434c1b7488546655`
- date/author: 2021-03-20 Danny Lin

Message body:
> Overall, jemalloc performs significantly better than Scudo in Bionic's
> real-world memory_replay traces (all times in milliseconds):
> +----------------+-------+----------+
> |     Trace      | Scudo | jemalloc |
> +----------------+-------+----------+
> |      SQL       |   27  |    21    |
> | Angry Birds 2  |  2236 |   1501   |
> |     Camera     |  4251 |   979    |
> |  Candy Crush   |  2197 |   1325   |
> |     Gmail      |  594  |   463    |
> |      Maps      |  434  |   344    |
> |     Photos     |  1330 |   477    |
> |      PUBG      |  666  |   416    |
> | surfaceflinger |  221  |   192    |
> | system_server  |  1921 |   1416   |
> |    SystemUI    |  102  |    79    |
> |    YouTube     |  363  |   294    |
> +----------------+-------+----------+
> jemalloc also tends to use slightly less memory than Scudo for most
> traces. These tests were conducted on desktop x86 Linux with glibc and

Files:
- `M	libc/Android.bp`

Stat:
```
libc/Android.bp | 4 ----
 1 file changed, 4 deletions(-)
```

## external/jemalloc_new

### `7da7a202` Snap for 7152399 from 272ba2c4ea5cd6b704d905c6dcfc080fc5d88163 to sc-v2-release

- full: `7da7a2026c5b031df80e19d6c3de7042b157ce41`
- date/author: 2021-02-18 android-build-team Robot

Message body:
> Change-Id: Ia08d834cfaa07bbb470c0d7d9d48d390aa8fa6cf

Stat:
```
Android.bp | 33 +++++++++++++++++++++++++++++++++
 1 file changed, 33 insertions(+)
```

### `6d4d27fd` Snap for 7160059 from 517ee63ccd3b2819ca8d6930d837b0ab1f54e3c2 to sc-v2-release

- full: `6d4d27fd2651ed114386b89c2d251b816a849460`
- date/author: 2021-02-21 android-build-team Robot

Message body:
> Change-Id: Ic692f219b4157e7eecd7bf865d382e8fadd80c5f

### `ec3a405f` jemalloc: Always assume overcommitting memory

- full: `ec3a405fc5490bcd546fe1ae52ad78784eb5973d`
- date/author: 2019-12-28 Park Ju Hyung

Message body:
> Minor optimization
> z3DD3r: Adopted for jemalloc 5.1.0
> Signed-off-by: Park Ju Hyung <qkrwngud825@gmail.com>

Files:
- `M	src/pages.c`

Stat:
```
src/pages.c | 22 +---------------------
 1 file changed, 1 insertion(+), 21 deletions(-)
```

### `ba3ae7cb` jemalloc: Disable config parsing altogether

- full: `ba3ae7cb64401c60ce53616067271124426dbe39`
- date/author: 2019-10-14 Park Ju Hyung

Message body:
> This is never used on Android.
> Remove it for faster initialization and lighter libc.so.
> z3DD3r: Adopted for jemalloc 5.1.0
> Signed-off-by: Park Ju Hyung <qkrwngud825@gmail.com>

Files:
- `M	src/jemalloc.c`

Stat:
```
src/jemalloc.c | 4 +++-
 1 file changed, 3 insertions(+), 1 deletion(-)
```

### `afdf1d87` jemalloc: Remove THP support

- full: `afdf1d8741db570a79528f7783036c81a0df37d8`
- date/author: 2019-10-14 Park Ju Hyung

Message body:
> This is not explored on Android properly and no one should use it until
> proper scientific testing.
> Moreover, THP is broken with all recent Qualcomm devices due to
> speculative page faults.
> z3DD3r: Adopted for jemalloc 5.1.0
> Signed-off-by: Park Ju Hyung <qkrwngud825@gmail.com>

Files:
- `M	Android.bp`
- `M	include/jemalloc/internal/arena_stats.h`
- `M	include/jemalloc/internal/base_externs.h`
- `M	include/jemalloc/internal/base_inlines.h`
- `M	include/jemalloc/internal/base_structs.h`
- `M	include/jemalloc/internal/base_types.h`
- `M	include/jemalloc/internal/ctl.h`
- `M	include/jemalloc/internal/jemalloc_internal_defs.h`
- `M	include/jemalloc/internal/jemalloc_internal_defs.h.in`
- `M	include/jemalloc/internal/jemalloc_internal_defs_host.h`
- `M	include/jemalloc/internal/pages.h`
- `M	include/jemalloc/internal/private_namespace.h`
- `M	include/jemalloc/internal/private_namespace_jet.h`
- `M	src/arena.c`
- `M	src/base.c`
- `M	src/ctl.c`
- `M	src/extent.c`
- `M	src/jemalloc.c`
- `M	src/pages.c`
- `M	src/stats.c`
- `M	test/unit/base.c`
- `M	test/unit/mallctl.c`
- `D	test/unit/pages.c`

Stat:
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
 src/jemalloc.c                                     | 38 ---------
 src/pages.c                                        | 76 -----------------
 src/stats.c                                        | 14 +---
 test/unit/base.c                                   | 24 ++----
 test/unit/mallctl.c                                |  2 -
 test/unit/pages.c                                  | 29 -------
 23 files changed, 16 insertions(+), 381 deletions(-)
```

## external/perfetto

### `ad2420ebdb` Initial commit

- full: `ad2420ebdb136803e9a655c789b82663601c6524`
- date/author: 2022-04-22 Khalvat-M

Files:
- `A	README.md`

Stat:
```
README.md | 1 +
 1 file changed, 1 insertion(+)
```

### `4fddba9806` import minimal sources

- full: `4fddba9806b2db7bdfb9c57494aa32d0045921be`
- date/author: 2022-04-22 Khalvat-M

Files:
- `A	.clang-format`
- `A	.clang-tidy`
- `A	.gitattributes`
- `A	.github/pull_request_template.md`
- `A	.gitignore`
- `A	.gn`
- `A	.style.yapf`
- `A	Android.bp`
- `A	Android.bp.extras`
- `A	BUILD`
- `A	BUILD.extras`
- `A	BUILD.gn`
- `A	CHANGELOG`
- `A	DIR_METADATA`
- `A	LICENSE`
- `A	METADATA`
- `A	MODULE_LICENSE_APACHE2`
- `A	OWNERS`
- `A	PRESUBMIT.py`
- `A	PerfettoIntegrationTests.xml`
- `A	README.chromium`
- `M	README.md`
- `A	TEST_MAPPING`
- `A	WORKSPACE`
- `A	bazel/BUILD`
- `A	bazel/deps.bzl`
- `A	bazel/jsoncpp.BUILD`
- `A	bazel/linenoise.BUILD`
- `A	bazel/proto_gen.bzl`
- `A	bazel/rules.bzl`
- `A	bazel/sqlite.BUILD`
- `A	bazel/standalone/README.md`
- `A	bazel/standalone/perfetto_cfg.bzl`
- `A	bazel/zlib.BUILD`
- `A	build_overrides/build.gni`
- `A	buildtools/.find-ignore`
- `A	buildtools/.gitignore`
- `A	buildtools/Android.mk`
- `A	buildtools/BUILD.gn`
- `A	buildtools/README.md`
- `A	buildtools/libbacktrace_config/backtrace-supported.h`
- `A	buildtools/libbacktrace_config/config.h`
- `A	codereview.settings`
- `A	debian/README.source`
- `A	debian/changelog`
- `A	debian/compat`
- `A	debian/control`
- `A	debian/copyright`
- `A	debian/gitlab-ci.yml`
- `A	debian/perfetto-docs.docs`
- `A	debian/perfetto.install`
- `A	debian/postinst`
- `A	debian/postrm`
- `A	debian/rules`
- `A	debian/traced-perf.service`
- `A	debian/traced-probes.service`
- `A	debian/traced.service`
- `A	debian/triggers`
- `A	docs/.gitignore`
- `A	docs/.nojekyll`
- `A	docs/README.md`
- `A	docs/_coverpage.md`
- `A	docs/analysis/metrics.md`
- `A	docs/analysis/trace-processor.md`
- `A	docs/case-studies/memory.md`
- `A	docs/concepts/buffers.md`
- `A	docs/concepts/clock-sync.md`
- `A	docs/concepts/config.md`
- `A	docs/concepts/detached-mode.md`
- `A	docs/concepts/service-model.md`
- `A	docs/contributing/build-instructions.md`
- `A	docs/contributing/chrome-branches.md`
- `A	docs/contributing/common-tasks.md`
- `A	docs/contributing/embedding.md`
- `A	docs/contributing/getting-started.md`
- `A	docs/contributing/sdk-releasing.md`
- `A	docs/contributing/testing.md`
- `A	docs/data-sources/android-log.md`
- `A	docs/data-sources/atrace.md`
- `A	docs/data-sources/battery-counters.md`
- ... 5753 more

Stat:
```
 ui/src/tracks/cpu_slices/common.ts                 |    27 +
 ui/src/tracks/cpu_slices/controller.ts             |   148 +
 ui/src/tracks/cpu_slices/frontend.ts               |   274 +
 ui/src/tracks/debug_slices/common.ts               |    22 +
 ui/src/tracks/debug_slices/controller.ts           |   102 +
 ui/src/tracks/debug_slices/frontend.ts             |    55 +
 ui/src/tracks/expected_frames/common.ts            |    34 +
 ui/src/tracks/expected_frames/controller.ts        |   125 +
 ui/src/tracks/expected_frames/frontend.ts          |    28 +
 ui/src/tracks/heap_profile/common.ts               |    25 +
 ui/src/tracks/heap_profile/controller.ts           |    68 +
 ui/src/tracks/heap_profile/frontend.ts             |   154 +
 ui/src/tracks/process_scheduling/common.ts         |    34 +
 ui/src/tracks/process_scheduling/controller.ts     |   166 +
 ui/src/tracks/process_scheduling/frontend.ts       |   164 +
 ui/src/tracks/process_summary/common.ts            |    30 +
 ui/src/tracks/process_summary/controller.ts        |   132 +
 ui/src/tracks/process_summary/frontend.ts          |    97 +
 ui/src/tracks/thread_state/common.ts               |    30 +
 ui/src/tracks/thread_state/controller.ts           |   160 +
 ui/src/tracks/thread_state/frontend.ts             |   146 +
 ui/tsconfig.base.json                              |    26 +
 ui/tsconfig.json                                   |    20 +
 ui/tslint.json                                     |    74 +
 5833 files changed, 458524 insertions(+), 1 deletion(-)
```

### `768816440b` perfetto: Conditionally remove version check for memfd_create()

- full: `768816440b810a858600f0b0fa1efb5121ae93ef`
- date/author: 2020-09-26 Wang Han

Message body:
>  * Every kernel should backport this, but we make sure the
>    fallback work if some device does not backport it.
> Change-Id: I26af49e3f2bd8846fcc6fc6af0d43ccad21ae223

Files:
- `M	Android.bp`
- `M	src/tracing/ipc/memfd.cc`
- `M	src/tracing/ipc/posix_shared_memory.cc`

Stat:
```
Android.bp                             | 3 +++
 src/tracing/ipc/memfd.cc               | 4 ++++
 src/tracing/ipc/posix_shared_memory.cc | 9 +++++----
 3 files changed, 12 insertions(+), 4 deletions(-)
```

## frameworks/av

### `79733533ce` Camera: Restore camera HALv1 support [1/2]

- full: `79733533ce2a023c238cd6761d1870befb9623a0`
- date/author: 2021-10-28 Kyle Harrison

Message body:
> Revert "Camera: remove the camera device version check during statusCallback"
> This reverts commit b8259798dc04226eb09114527cb124060fbf335b.
> Revert "Camera: Remove old recording path support"
> This reverts commit b8ed8efe811cf64d4afb190fb1f522a29be27bcf.
> Revert "Camera: Remove all camera HALv1 code"
> This reverts commit a976df84a463b83f5093ee34e00a726779f34308.
> Adapt to changes in camera2 api since the removal of HALv1 support.
> Change-Id: I4f1f505be8aaf97f5c68856806823c529a5d5ec9

Files:
- `M	camera/Android.bp`
- `M	camera/Camera.cpp`
- `M	camera/ICameraRecordingProxy.cpp`
- `A	camera/ICameraRecordingProxyListener.cpp`
- `M	camera/aidl/android/hardware/ICameraService.aidl`
- `M	camera/include/camera/Camera.h`
- `M	camera/include/camera/ICameraRecordingProxy.h`
- `A	camera/include/camera/ICameraRecordingProxyListener.h`
- `M	cmds/stagefright/record.cpp`
- `M	media/libstagefright/CameraSource.cpp`
- `M	media/libstagefright/CameraSourceTimeLapse.cpp`
- `M	media/libstagefright/include/media/stagefright/CameraSource.h`
- `M	media/libstagefright/include/media/stagefright/CameraSourceTimeLapse.h`
- `M	services/camera/libcameraservice/Android.bp`
- `M	services/camera/libcameraservice/CameraFlashlight.cpp`
- `M	services/camera/libcameraservice/CameraFlashlight.h`
- `M	services/camera/libcameraservice/CameraService.cpp`
- `M	services/camera/libcameraservice/CameraService.h`
- `A	services/camera/libcameraservice/api1/CameraClient.cpp`
- `A	services/camera/libcameraservice/api1/CameraClient.h`
- `M	services/camera/libcameraservice/common/CameraProviderManager.cpp`
- `M	services/camera/libcameraservice/common/CameraProviderManager.h`
- `A	services/camera/libcameraservice/device1/CameraHardwareInterface.cpp`
- `A	services/camera/libcameraservice/device1/CameraHardwareInterface.h`

Stat:
```
camera/Android.bp                                  |    1 +
 camera/Camera.cpp                                  |  127 +-
 camera/ICameraRecordingProxy.cpp                   |   94 +-
 camera/ICameraRecordingProxyListener.cpp           |  180 +++
 camera/aidl/android/hardware/ICameraService.aidl   |   16 +-
 camera/include/camera/Camera.h                     |   14 +-
 camera/include/camera/ICameraRecordingProxy.h      |   40 +-
 .../include/camera/ICameraRecordingProxyListener.h |   61 +
 cmds/stagefright/record.cpp                        |   25 +
 media/libstagefright/CameraSource.cpp              |  478 +++++++-
 media/libstagefright/CameraSourceTimeLapse.cpp     |   67 +-
 .../include/media/stagefright/CameraSource.h       |   61 +-
 .../media/stagefright/CameraSourceTimeLapse.h      |   36 +-
 services/camera/libcameraservice/Android.bp        |    3 +
 .../camera/libcameraservice/CameraFlashlight.cpp   |  272 ++++-
 .../camera/libcameraservice/CameraFlashlight.h     |   55 +
 services/camera/libcameraservice/CameraService.cpp |  130 ++-
 services/camera/libcameraservice/CameraService.h   |   11 +-
 .../camera/libcameraservice/api1/CameraClient.cpp  | 1227 ++++++++++++++++++++
 .../camera/libcameraservice/api1/CameraClient.h    |  194 ++++
 .../common/CameraProviderManager.cpp               |  199 +++-
 .../common/CameraProviderManager.h                 |   27 +
 .../device1/CameraHardwareInterface.cpp            |  818 +++++++++++++
 .../device1/CameraHardwareInterface.h              |  488 ++++++++
 24 files changed, 4507 insertions(+), 117 deletions(-)
```

### `44ea840bbe` Camera: CameraHardwareInterface changes to support Extended FD

- full: `44ea840bbe86e53fea14219ee5603cea2fdc1cc1`
- date/author: 2017-05-11 Sauhard Pande

Message body:
> Added QDataCallback definition to pass the extended QCameraFrameMetadata
> fields from HIDL to framework.
> Change-Id: Idece64f22dd6ee3713c7db658b8583854086a1d8

Files:
- `M	services/camera/libcameraservice/Android.bp`
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.cpp`
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.h`

Stat:
```
services/camera/libcameraservice/Android.bp                |  1 +
 .../libcameraservice/device1/CameraHardwareInterface.cpp   | 14 ++++++++++++++
 .../libcameraservice/device1/CameraHardwareInterface.h     |  7 ++++++-
 3 files changed, 21 insertions(+), 1 deletion(-)
```

### `36ca5f0e12` Camera: Miscellaneous fixes in QDataCallback and binder death scenarios.

- full: `36ca5f0e12d2a7773db328e598f4f7e050ca2f4d`
- date/author: 2018-05-22 Mounika Reddy Tangirala

Message body:
> This is a squash of following changes:
>                       Change-ID                          Subject
>    ------------------------------------------------------------------------------
> 1) I6fc5fa6e01c002bc46be058fcd977be14cae0270    CameraService: Fix deadlock in binder death cleanup
> 2) I7239f6eb6a9dec67393e11b83d0ef6c986215940    Camera: CameraHardwareInterface: Releasing mHIDLMemoryMapLock in QdataCallback
> 3) I3fbe4ad836c2abbd512e3728cf49f9424b726ba0	Camera:CameraService: Added lock on mHIDLMemPoolId in QDataCallback
> CRs-Fixed: 2246547
> CameraService: Fix deadlock in binder death cleanup
> Issue:
> In the event of a binder death, there is a chance of deadlock
> due to recursive lock acquisition in the death handling sequence.
> Fix:
> Clear evicted client list before acquiring service lock.
> Change-Id: I6fc5fa6e01c002bc46be058fcd977be14cae0270
> Camera: CameraHardwareInterface: Releasing mHIDLMemoryMapLock in QdataCallback
> Issue: Camera is getting stuck due to mHIDLMemoryMapLock when called for
>        QDataCallback then  unregister  memory from HAL.
> Solution: Releasing mHIDLMemoryMapLock after reading mHIDLMemoryMap variable
> Change-Id: I7239f6eb6a9dec67393e11b83d0ef6c986215940
> Camera:CameraService: Added lock on mHIDLMemPoolId in QDataCallback..

Files:
- `M	services/camera/libcameraservice/CameraService.cpp`
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.cpp`

Stat:
```
services/camera/libcameraservice/CameraService.cpp          |  3 ++-
 .../libcameraservice/device1/CameraHardwareInterface.cpp    | 13 +++++++++----
 2 files changed, 11 insertions(+), 5 deletions(-)
```

### `8732693b8b` camera: Only link and use vendor.qti.hardware.camera.device if specified

- full: `8732693b8bb0d60833bca7e0692d6ae159bee9e1`
- date/author: 2021-10-27 Rashed Abdel-Tawab

Message body:
> Set TARGET_USES_QTI_CAMERA_DEVICE to link and use
> This commit squashes:
>   camera: Convert lineage product variables to soong config variables
>   Change-Id: Id55eef9838964a420f0eb100e0e9eaee9611ce51
> Change-Id: I3a82412190b8918248bdd7a1d823777debd67173

Files:
- `M	services/camera/libcameraservice/Android.bp`
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.cpp`
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.h`

Stat:
```
services/camera/libcameraservice/Android.bp                       | 2 +-
 .../camera/libcameraservice/device1/CameraHardwareInterface.cpp   | 2 ++
 .../camera/libcameraservice/device1/CameraHardwareInterface.h     | 8 ++++++++
 3 files changed, 11 insertions(+), 1 deletion(-)
```

### `d10225eff7` nuplayer: Avoid crash when codec fails to load

- full: `d10225eff7ddbc73f51c8d539c57a828b972fc42`
- date/author: 2015-12-15 Steve Kondik

Message body:
>  * Remove unnecessary check condition.
> Change-Id: I3267a0c13165d74a2ea90333b42f000b51ace98b

Files:
- `M	media/libmediaplayerservice/nuplayer/NuPlayer.cpp`

Stat:
```
media/libmediaplayerservice/nuplayer/NuPlayer.cpp | 3 ---
 1 file changed, 3 deletions(-)
```

### `84ee41c1db` camera: Don't segfault if we get a NULL parameter

- full: `84ee41c1db5956e49ecd122daedd3ef05bca2818`
- date/author: 2013-05-01 Steve Kondik

Message body:
>  * Values end up NULL on some drivers, don't crash.
> Change-Id: Ic897dbd4629cf3af98c85f93be202c382dde806b

Files:
- `M	camera/CameraParameters.cpp`

Stat:
```
camera/CameraParameters.cpp | 3 +++
 1 file changed, 3 insertions(+)
```

### `be93212752` libstagefright: Support YVU420SemiPlanar camera format

- full: `be932127525327a1d21499c2f2674bbad08c237b`
- date/author: 2016-01-03 Ethan Chen

Message body:
> Change-Id: I631ba6267b3769d9da498329a39ac89c609be6d8

Files:
- `M	media/libstagefright/CameraSource.cpp`

Stat:
```
media/libstagefright/CameraSource.cpp | 4 ++++
 1 file changed, 4 insertions(+)
```

### `71cc369eb2` stagefright: omx: Don't signal dataspace change on legacy QCOM

- full: `71cc369eb238c929d8c6f6d6ac9518f7195545d2`
- date/author: 2016-10-09 Arne Coucheron

Message body:
> This isn't supported in legacy media HAL, and causes things like
> screen recording and wifi display to fail when setting up the encoder.
> This commit squashes:
>   stagefright: omx: Rename legacy defaults to match lineage soong variable
>   Change-Id: I783f75b2a6aea5b4f5619038888db394028e2010
> Change-Id: Icb3f7b7dfefcfd72939037241568f28c01fc11ed

Files:
- `M	media/libstagefright/bqhelper/Android.bp`
- `M	media/libstagefright/bqhelper/GraphicBufferSource.cpp`

Stat:
```
media/libstagefright/bqhelper/Android.bp              | 1 +
 media/libstagefright/bqhelper/GraphicBufferSource.cpp | 2 ++
 2 files changed, 3 insertions(+)
```

### `b96ace1d3d` stagefright: ACodec: Resolve empty vendor parameters usage

- full: `b96ace1d3df35e7c5e1d73dc9362f6c0d890bc10`
- date/author: 2017-12-31 Adrian DC

Message body:
>  * On devices where vendorKeys is empty, the status was left
>     as kExtensionsUnchecked and would block getVendorParameters
>     on a wrong loop of empty vendor keys
>  * Instead, set the status to kExtensionsNone to validate
>     the check and the empty vendor keys, matching the old
>     behaviour without vendor keys in getPortFormat
> Change-Id: Ic3bdc9454c6af8e5d41ab901d4156ccb62281974
> Signed-off-by: Adrian DC <radian.dc@gmail.com>

Files:
- `M	media/libstagefright/ACodec.cpp`

Stat:
```
media/libstagefright/ACodec.cpp | 1 +
 1 file changed, 1 insertion(+)
```

### `6f71d0bb73` libstagefright: Free buffers on observer died

- full: `6f71d0bb73ec3e88a53116c851777a85c4b14563`
- date/author: 2017-08-30 Manikanta Kanamarlapudi

Message body:
> If observer died while allocating buffers, component remains
> in loaded state. In cleanup, it checks for idle state to
> free the allocated buffers which leads to memory leak.
> Hence explicitly calling free buffers to avoid memory leak.
> Change-Id: Ia8bd21f161473a18be30ec0fd7ad84b9e8fd83ee

Files:
- `M	media/libstagefright/omx/OMXNodeInstance.cpp`

Stat:
```
media/libstagefright/omx/OMXNodeInstance.cpp | 3 +++
 1 file changed, 3 insertions(+)
```

### `f1be8939ae` libstagefright: use 64-bit usage for native_window_set_usage

- full: `f1be8939ae3864b7abf3c65c82e979f2f39be34c`
- date/author: 2018-01-08 Milos Ratkovic

Message body:
> Since Android 8.1 native_window_set_usage has changed to use 64-bit int
> for the usage parameter. Use of 32-bit signed integer as parameter does
> implicit conversion which may cause unexpected behaviour.
> This change fixes errors like:
> GrallocMapperPassthrough: buffer descriptor with invalid usage bits 0xffffffff00002000
> GraphicBufferAllocator: Failed to allocate (1920 x 1080) layerCount 1 format 2141391875 usage ffffffff80402900: 3
> Original 64-bit usage commit:
> https://android.googlesource.com/platform/frameworks/native/+/cb496acbe593326e8d5d563847067d02b2df40ec
> Change-Id: Ic38cbb41997df9f5a77b276ba77e90a59cb5ae8d

Files:
- `M	media/libstagefright/SurfaceUtils.cpp`

Stat:
```
media/libstagefright/SurfaceUtils.cpp | 7 ++++---
 1 file changed, 4 insertions(+), 3 deletions(-)
```

### `d19c10ed99` camera: include: Don't override possible overlayed header

- full: `d19c10ed995c827627be53efb59da9406ebd03dc`
- date/author: 2017-09-23 Bruno Martins

Message body:
>  * If targets define a specific header path, then let it be the case
>    and don't override it to avoid mismatched headers in the modules.
>  * This only became an issue since O due to moved camera headers (commit e2b43843fd12783188edd2c54188ea8d26864788).
> Change-Id: I6bf7d1da7448d71f7821d40501db971f837781db

Files:
- `M	camera/include/camera/CameraParameters2.h`

Stat:
```
camera/include/camera/CameraParameters2.h | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `e9ee8f742d` camera/media: Support legacy HALv1 camera in mediaserver

- full: `e9ee8f742d1bf047aaf8272974994fd33857d33a`
- date/author: 2016-10-06 Simon Shields

Message body:
> Pre 7.0 camera HALv1 can not share its video buffers
> across different processes, which requires us to
> disable this security feature.
> This change allows devices to re-integrate cameraserver
> and mediaserver which is the first step to support older
> prebuilt camera HALs. A follow-up change will add back
> support for legacy buffer handling.
> To enable:
> TARGET_HAS_LEGACY_CAMERA_HAL1 := true
> media.stagefright.legacyencoder=true
> media.stagefright.less-secure=true
> Change-Id: I4fcc8907ea235b7e83af26122b4da97ca5117816
> mediaserver: Update HALv1 dependencies for 8.1.0
>  * Add libcameraservice shared library dependency
>  * Add new libgui, android.hardware.camera.common@1.0
>     and android.hardware.camera.provider@2.4 shared
>     libraries and exported headers HAL dependencies
>  * Match cameraserver HIDL additions and dependencies
>  * When TARGET_HAS_LEGACY_CAMERA_HAL1 is set, the mediaserver
>     includes CameraService.h but exported headers are missing

Files:
- `M	media/mediaserver/Android.bp`
- `M	media/mediaserver/main_mediaserver.cpp`
- `M	services/camera/libcameraservice/Android.bp`
- `M	services/camera/libcameraservice/CameraService.cpp`

Stat:
```
media/mediaserver/Android.bp                       |  3 +++
 media/mediaserver/main_mediaserver.cpp             | 12 ++++++++++++
 services/camera/libcameraservice/Android.bp        |  3 ++-
 services/camera/libcameraservice/CameraService.cpp |  8 ++++++++
 4 files changed, 25 insertions(+), 1 deletion(-)
```

### `5ce23e6232` Camera: check metadata type before releasing frame

- full: `5ce23e6232b898d60bc9b3bdbad37911652a9f85`
- date/author: 2018-04-17 Milos Ratkovic

Message body:
> Hidl method releaseRecordingFrameHandle fails for metadata
> type other than kMetadataBufferTypeNativeHandleSource which
> prevents older devices to record video.
> Change-Id: I0e84883bdb636e965526ca1282216baef43e87e8

Files:
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.cpp`

Stat:
```
.../libcameraservice/device1/CameraHardwareInterface.cpp | 16 ++++++++++------
 1 file changed, 10 insertions(+), 6 deletions(-)
```

### `e9a946e82f` libstagefright: Fix memory leak due to lock timeout

- full: `e9a946e82f8d329bc1c49ef9e2664a6e9a5ab395`
- date/author: 2019-03-25 Priyanka Gujjula

Message body:
> Memory leak has occurred when freeBuffer tries to
> acquire the lock which is acquired by freeNode and
> not released. Due to lock timeout in freeBuffer,
> buffers are never released.
> CRs-Fixed: 2423296
> Change-Id: I468a562a2d1c76ffc0e666c120a5bbbedece48d7

Files:
- `M	media/libstagefright/omx/OMXNodeInstance.cpp`

Stat:
```
media/libstagefright/omx/OMXNodeInstance.cpp | 5 +++--
 1 file changed, 3 insertions(+), 2 deletions(-)
```

### `1e082c2671` camera: Allow devices to load custom CameraParameter code

- full: `1e082c2671968a637e00bc99aa783e386ba4d648`
- date/author: 2020-10-15 Pig

Message body:
> * Some devices need additional code to load their cameras. Add a hook
>   for extra classes and symbols to be included.
> Originally implemented in Android.mk at 38b27bf2e5079441358288402b38865ba7c1d9d6
> Credit to Ethan Chen for original Android.mk implementation
> Originally implemented via lineage product variable at 7398f91e051086bdd210a8bae0533f15fac1a37f
> Credit to Rashed Abdel-Tawab for original product variable implementation
> Change-Id: Iec667af2f0bfdb41f14df342cb128908244d7af0

Files:
- `M	camera/Android.bp`

Stat:
```
camera/Android.bp | 12 +++++++++++-
 1 file changed, 11 insertions(+), 1 deletion(-)
```

### `8df4172632` Camera: Add support for preview frame fd

- full: `8df4172632a87aa51a964e8df56d1ced3849cddf`
- date/author: 2014-04-29 Susmitha Gummalla

Message body:
> -Add support for receiving dataCallback with fd/buffer as frame buffer
> CRs-fixed: 654901
> Change-Id: I5c16e560f1e209a6ab4afa4f3437602b02992b9b

Files:
- `M	camera/ICameraClient.cpp`

Stat:
```
camera/ICameraClient.cpp | 15 ++++++++++++---
 1 file changed, 12 insertions(+), 3 deletions(-)
```

### `aaf62f6692` stagefright: add changes related to high-framerates in CameraSource

- full: `aaf62f6692c7c69feed1fd3b5b772e3ac07a5d81`
- date/author: 2018-05-04 Paras Nagda

Message body:
> Below changes are squashed with this change.
> Stagefright: Allow setting high-framerates in CameraSource
> ChangeId: If66211dd81b2a08d4df4c6f23e87304e9e7013f4
> Stagefright: Allow setting of high-framerates in CameraSource for HSR
> ChangeId: I30cb3b656570de1b615d55c20c0b4f98ae6e0c12
> Stagefright: Create CameraSource for HSR
> ChangeId: I7f420f5b15fb3c05bb7f918430ca9b7a630ed18e
> Stagefright: Do not skip frames in time-lapse-source for high-speed
> ChangeId: I8420e44ab96484f0d6301c366a24eefc8efeaf0f
> media : Changing time stamp manipulation in HFR recording.
> ChangeId: I98cdb14bb2b9c86013df9b2c8f2e558f184b633e
> media: Modify timestamps for HFR use case
> ChangeId: I3faf7294f743b1031ccc6624c3348f7e12b339b8
> CRs-Fixed: 2226740
> Conflicts:
> 	media/libmediaplayerservice/StagefrightRecorder.cpp
> Change-Id: I079d880252992b94bd78ac43aed732f5000175d3
> Signed-off-by: Volodymyr Zhdanov <wight554@gmail.com>

Files:
- `M	media/libmediaplayerservice/StagefrightRecorder.cpp`
- `M	media/libstagefright/CameraSource.cpp`
- `M	media/libstagefright/CameraSourceTimeLapse.cpp`

Stat:
```
media/libmediaplayerservice/StagefrightRecorder.cpp |  3 ++-
 media/libstagefright/CameraSource.cpp               | 14 +++++++++++++-
 media/libstagefright/CameraSourceTimeLapse.cpp      |  9 ++++++++-
 3 files changed, 23 insertions(+), 3 deletions(-)
```

### `669e5afcfe` libcameraservice: Don't pass NULL args on setCallbacks call

- full: `669e5afcfe0aa03d7e8694b6ed7827b22593a033`
- date/author: 2017-09-17 Shilin Victor

Message body:
> *This fixes the torch light for cameras with hal 1
> *This fix works on the htc m7ul
> *Fixed line length
> *Fixed unused parameter names
> Change-Id: Ie22aa45fcc7419b175bc20d621eb9a0cdcbcb71c

Files:
- `M	services/camera/libcameraservice/CameraFlashlight.cpp`

Stat:
```
.../camera/libcameraservice/CameraFlashlight.cpp     | 20 +++++++++++++++++++-
 1 file changed, 19 insertions(+), 1 deletion(-)
```

### `9aac364865` Revert "Remove support for audio HAL V2 from the framework"

- full: `9aac364865ccd00e2877c754ec24b81653111545`
- date/author: 2022-02-12 TARKZiM

Message body:
> This reverts commit cbf517f837f7bf8a59f3ff8aa1e0e3e19612e251.
> Change-Id: I1800712582df740db9f60d29e22cda18c4895a96

Files:
- `M	media/libaudiohal/Android.bp`
- `M	media/libaudiohal/FactoryHalHidl.cpp`
- `M	media/libaudiohal/impl/Android.bp`

Stat:
```
media/libaudiohal/Android.bp         |  1 +
 media/libaudiohal/FactoryHalHidl.cpp |  1 +
 media/libaudiohal/impl/Android.bp    | 18 ++++++++++++++++++
 3 files changed, 20 insertions(+)
```

### `baeb6a7c70` Camera: Add extensions to CameraClient

- full: `baeb6a7c70170471636d7350d70aa73671fde1cb`
- date/author: 2015-07-08 Shuzhen Wang

Message body:
> This change includes the following gerrits:
>   # This is a combination of 4 commits.
>   # The first commit's message is:
>   Camera: Enable Histogram feature.
>   Link the histogram enable/disable commands from
>   application to the HAL layer.
>   Change-Id: I510c4e1798285ed1315bfb0d234fa76090659ba2
>   # This is the 2nd commit message:
>   Camera: Add support for ZSL burst mode.
>   Added ability to set number of snapshots in burst mode.
>   Change-Id: Ie0e7c8c0117b7adc985cfc92df79747ee6a5ea51
>   # This is the 3rd commit message:
>   CameraService: Adds support for longshot mode
>   - This change introduces additional functionality inside
>     CameraClient for supporting continuous compressed data
>     callbacks. This is needed for 'Burst/Long shot' mode
>     where we could have indefinite number of callbacks after
>     capture is triggered.
>   (cherrypicked from commit e4f502aa7cbe8875e8a1589024cdcf227c228a2b)
>   Change-Id: Ia18ca9bdda7736c679db557e510870115089537a

Files:
- `M	services/camera/libcameraservice/api1/CameraClient.cpp`
- `M	services/camera/libcameraservice/api1/CameraClient.h`

Stat:
```
.../camera/libcameraservice/api1/CameraClient.cpp  | 33 ++++++++++++++++++++--
 .../camera/libcameraservice/api1/CameraClient.h    |  3 ++
 2 files changed, 34 insertions(+), 2 deletions(-)
```

### `1220f837bc` libstagefright: Free buffers on observer died

- full: `1220f837bce2c3e6e277967519ded8329edc6423`
- date/author: 2017-08-30 Manikanta Kanamarlapudi

Message body:
> If observer died while allocating buffers, component remains
> in loaded state. In cleanup, it checks for idle state to
> free the allocated buffers which leads to memory leak.
> Hence explicitly calling free buffers to avoid memory leak.
> Change-Id: Ia8bd21f161473a18be30ec0fd7ad84b9e8fd83ee

Files:
- `M	media/libstagefright/omx/OMXNodeInstance.cpp`

Stat:
```
media/libstagefright/omx/OMXNodeInstance.cpp | 3 +++
 1 file changed, 3 insertions(+)
```

### `72b1a73cf8` Avoid read out of bounds

- full: `72b1a73cf8c5ac258920c050686d8660ff4ec3d7`
- date/author: 2022-05-19 Santiago Seifert

Message body:
> Bug: 230493653
> Change-Id: Ieca5a5390d3cf73fff6aa552d065363d84e1ccc2
> Merged-In: Ieca5a5390d3cf73fff6aa552d065363d84e1ccc2
> Test: See bug for PoC.
> (cherry picked from commit 306aad773337f228bffcf5bf07a3e6663226f42c)
> (cherry picked from commit 9d33304ec75b366ed9750e7bde6f96f8c704e1c8)
> Merged-In: Ieca5a5390d3cf73fff6aa552d065363d84e1ccc2

Files:
- `M	media/extractors/mp4/MPEG4Extractor.cpp`

Stat:
```
media/extractors/mp4/MPEG4Extractor.cpp | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `9fa0c89b2e` Revert "camera: Only link and use vendor.qti.hardware.camera.device if specified"

- full: `9fa0c89b2e9b5f296e230e759027929ef538f2e3`
- date/author: 2022-09-06 Khalvat-M

Message body:
> This reverts commit 8732693b8bb0d60833bca7e0692d6ae159bee9e1.

Files:
- `M	services/camera/libcameraservice/Android.bp`
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.cpp`
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.h`

Stat:
```
services/camera/libcameraservice/Android.bp                       | 2 +-
 .../camera/libcameraservice/device1/CameraHardwareInterface.cpp   | 2 --
 .../camera/libcameraservice/device1/CameraHardwareInterface.h     | 8 --------
 3 files changed, 1 insertion(+), 11 deletions(-)
```

### `dbf850bb98` Revert "Camera: Miscellaneous fixes in QDataCallback and binder death scenarios."

- full: `dbf850bb980f759f4ae36a02512cd998b5f4ff5f`
- date/author: 2022-09-06 Khalvat-M

Message body:
> This reverts commit 36ca5f0e12d2a7773db328e598f4f7e050ca2f4d.

Files:
- `M	services/camera/libcameraservice/CameraService.cpp`
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.cpp`

Stat:
```
services/camera/libcameraservice/CameraService.cpp          |  3 +--
 .../libcameraservice/device1/CameraHardwareInterface.cpp    | 13 ++++---------
 2 files changed, 5 insertions(+), 11 deletions(-)
```

### `a92cd22cea` Revert "Camera: CameraHardwareInterface changes to support Extended FD"

- full: `a92cd22ceac3d9422217ae76eccb0f8d6c12cc9d`
- date/author: 2022-09-06 Khalvat-M

Message body:
> This reverts commit 44ea840bbe86e53fea14219ee5603cea2fdc1cc1.

Files:
- `M	services/camera/libcameraservice/Android.bp`
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.cpp`
- `M	services/camera/libcameraservice/device1/CameraHardwareInterface.h`

Stat:
```
services/camera/libcameraservice/Android.bp                |  1 -
 .../libcameraservice/device1/CameraHardwareInterface.cpp   | 14 --------------
 .../libcameraservice/device1/CameraHardwareInterface.h     |  7 +------
 3 files changed, 1 insertion(+), 21 deletions(-)
```

### `0bba0e3288` Fix Out of Bounds read in TextDescriptions.cpp

- full: `0bba0e3288b676f36e438f750e4b56c1b1391f1a`
- date/author: 2022-06-20 Iván Budnik

Message body:
> Fixing vulnerability in extract3GGPGlobalDescriptions() in
> TextDescriptions.cpp
> Bug: 233735886
> Test: Run related PoC. See bug.
> Change-Id: I87955b911d0a40390755321d332a11ecc9b20354
> (cherry picked from commit b63d4e785ba4d896bbbd50d4f09bda13294926af)
> Merged-In: I87955b911d0a40390755321d332a11ecc9b20354

Files:
- `M	media/libstagefright/timedtext/TextDescriptions.cpp`

Stat:
```
media/libstagefright/timedtext/TextDescriptions.cpp | 4 ++++
 1 file changed, 4 insertions(+)
```

### `6c0869071d` Enable legacy adaptive playback for QCOM_BSP_LEGACY

- full: `6c0869071db4a89787ff497e838bcc9415fd0904`
- date/author: 2020-01-04 Arne Coucheron

Message body:
> Adaptive playback got broken in Q, and this is needed
> to fix issues with video playback in apps like YouTube etc.
> Change-Id: Ieb440b93222e67043eb5ceda50c0b5eea3198695

Files:
- `M	media/libstagefright/omx/Android.bp`
- `M	media/libstagefright/omx/OMXNodeInstance.cpp`

Stat:
```
media/libstagefright/omx/Android.bp          | 1 +
 media/libstagefright/omx/OMXNodeInstance.cpp | 4 ++++
 2 files changed, 5 insertions(+)
```

## frameworks/base

### `543a7ee8c187` Camera: Restore camera HALv1 support [2/2]

- full: `543a7ee8c1879cdbdf768616c8c7a111e4e80dcb`
- date/author: 2021-10-28 Kyle Harrison

Message body:
> Revert "Camera: Remove all camera HALv1 code"
> This reverts commit 7208d0af87dda3b6484e7a549d51751ae57d9a30.
> Adapt to changes in camera2 api since the removal of HALv1 support.
> Change-Id: I765d2912f024f58ba369b72453817ddf8ebe2b2a

Files:
- `M	config/boot-image-profile.txt`
- `M	config/preloaded-classes`
- `M	core/java/android/hardware/Camera.java`
- `M	core/java/android/hardware/camera2/CameraManager.java`
- `A	core/java/android/hardware/camera2/legacy/BurstHolder.java`
- `A	core/java/android/hardware/camera2/legacy/CameraDeviceState.java`
- `A	core/java/android/hardware/camera2/legacy/CameraDeviceUserShim.java`
- `A	core/java/android/hardware/camera2/legacy/CaptureCollector.java`
- `A	core/java/android/hardware/camera2/legacy/GLThreadManager.java`
- `A	core/java/android/hardware/camera2/legacy/LegacyCameraDevice.java`
- `A	core/java/android/hardware/camera2/legacy/LegacyExceptionUtils.java`
- `A	core/java/android/hardware/camera2/legacy/LegacyFaceDetectMapper.java`
- `A	core/java/android/hardware/camera2/legacy/LegacyFocusStateMapper.java`
- `A	core/java/android/hardware/camera2/legacy/LegacyMetadataMapper.java`
- `A	core/java/android/hardware/camera2/legacy/LegacyRequest.java`
- `A	core/java/android/hardware/camera2/legacy/LegacyRequestMapper.java`
- `A	core/java/android/hardware/camera2/legacy/LegacyResultMapper.java`
- `A	core/java/android/hardware/camera2/legacy/ParameterUtils.java`
- `A	core/java/android/hardware/camera2/legacy/PerfMeasurement.java`
- `A	core/java/android/hardware/camera2/legacy/RequestHandlerThread.java`
- `A	core/java/android/hardware/camera2/legacy/RequestHolder.java`
- `A	core/java/android/hardware/camera2/legacy/RequestQueue.java`
- `A	core/java/android/hardware/camera2/legacy/RequestThreadManager.java`
- `A	core/java/android/hardware/camera2/legacy/SizeAreaComparator.java`
- `A	core/java/android/hardware/camera2/legacy/SurfaceTextureRenderer.java`
- `A	core/java/android/hardware/camera2/legacy/package.html`
- `M	core/java/android/hardware/camera2/params/StreamConfigurationMap.java`
- `M	core/java/android/hardware/camera2/utils/SurfaceUtils.java`
- `M	core/jni/Android.bp`
- `M	core/jni/AndroidRuntime.cpp`
- `M	core/jni/android_hardware_Camera.cpp`
- `A	core/jni/android_hardware_camera2_legacy_LegacyCameraDevice.cpp`
- `A	core/jni/android_hardware_camera2_legacy_PerfMeasurement.cpp`
- `D	core/jni/android_hardware_camera2_utils_SurfaceUtils.cpp`
- `M	media/tests/MediaFrameworkTest/src/com/android/mediaframeworktest/integration/CameraBinderTest.java`
- `A	media/tests/MediaFrameworkTest/src/com/android/mediaframeworktest/unit/CameraOpenTest.java`

Stat:
```
 .../camera2/legacy/LegacyFocusStateMapper.java     |  321 ++++
 .../camera2/legacy/LegacyMetadataMapper.java       | 1532 ++++++++++++++++++++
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
 .../hardware/camera2/utils/SurfaceUtils.java       |  123 +-
 core/jni/Android.bp                                |    3 +-
 core/jni/AndroidRuntime.cpp                        |    6 +-
 core/jni/android_hardware_Camera.cpp               |   17 +-
 ..._hardware_camera2_legacy_LegacyCameraDevice.cpp |  841 +++++++++++
 ...oid_hardware_camera2_legacy_PerfMeasurement.cpp |  335 +++++
 ...android_hardware_camera2_utils_SurfaceUtils.cpp |  229 ---
 .../integration/CameraBinderTest.java              |   28 +
 .../mediaframeworktest/unit/CameraOpenTest.java    |   53 +
 36 files changed, 12169 insertions(+), 370 deletions(-)
```

### `fb2891b561fe` Camera: Add feature extensions

- full: `fb2891b561fe4c9601ef06a392f386b96a33ffbe`
- date/author: 2015-07-09 Sauhard Pande

Message body:
> This change includes below gerrits:
>   # This is a combination of 7 commits.
>   # The first commit's message is:
>   Camera: Add support for QC camera features.
>   Added APIs and keys for all QC features. This
>   will enable application to get/set paramters.
>   (cherrypicked from commit d0c5a0ee7e9af41320fed00ff324c6d0f22eb697)
>   Change-Id: I68c23aaf7267645efeb4d4743b390a048292b7fd
>   # This is the 2nd commit message:
>   Camera: Adds support for meta data callbacks
>   - This change adds a new type of callback
>     that will be called when there are pending
>     meta data notifications.
>   Change-Id: I84f5cbafe4f023c7b0efa9ec8620756b0eaa428d
>   # This is the 3rd commit message:
>   Camera: Adds support for longshot configuration
>   - The Camera API is extended with one additional
>     call for longshot mode configuration.
>   (cherrypicked from commit 867c4865b2a61a8e844e2784c41b7aafc392aec0 )
>   Change-Id: Idb91a21dc0d9fa9d22b4a6bbcc0b2eebfc2cb6db

Files:
- `M	core/java/android/hardware/Camera.java`
- `M	core/jni/android_hardware_Camera.cpp`

Stat:
```
core/java/android/hardware/Camera.java | 1480 ++++++++++++++++++++++++++++++++
 core/jni/android_hardware_Camera.cpp   |   82 +-
 2 files changed, 1561 insertions(+), 1 deletion(-)
```

### `31b4f34647f2` Add support for app signature spoofing

- full: `31b4f34647f222235b99b6cfb74781c67484a736`
- date/author: 2021-10-16 Danny Lin

Message body:
> This is needed by microG GmsCore to pretend to be the official Google
> Play Services package, because client apps check the package signature
> to make sure it matches Google's official certificate.
> This was forward-ported from the Android 10 patch by gudenau.
> Changes made for Android 11:
>   - Updated PackageInfo calls
>   - Added new permission to public API surface, needed for
>     PermissionController which is now an updatable APEX on 11
>   - Added a dummy permission group to allow users to manage the
>     permission through the PermissionController UI
>     (by Vachounet <vachounet@live.fr>)
>   - Updated location provider comment for conciseness
> Changes made for Android 12:
>   - Moved mayFakeSignature into lock-free Computer subclass
>   - Always get permissions for packages that request signature spoofing
>     (otherwise permissions are usually ommitted and thus the permission
>     check doesn't work properly)
>   - Optimize mayFakeSignature check order to improve performance
> [ TALU - renamed the added FAKE_PACKAGE permission group to
>   FAKE_PACKAGE_SIGNATURE, and fixed a few small grammatical errors ]

Files:
- `M	core/api/current.txt`
- `M	core/res/AndroidManifest.xml`
- `M	core/res/res/values/strings.xml`
- `M	services/core/java/com/android/server/pm/PackageManagerService.java`

Stat:
```
core/api/current.txt                               |  2 ++
 core/res/AndroidManifest.xml                       | 15 +++++++++++
 core/res/res/values/strings.xml                    | 12 +++++++++
 .../android/server/pm/PackageManagerService.java   | 31 +++++++++++++++++++---
 4 files changed, 57 insertions(+), 3 deletions(-)
```

### `7d4e226fe682` Hack: Ignore SensorPrivacyService Security Exception

- full: `7d4e226fe682f7dd97102a6bdb4214ec05fd899e`
- date/author: 2021-12-14 Dominggoes Isakh

Message body:
> Temporary ignore this. Don't what causes this exception.

Files:
- `M	services/core/java/com/android/server/SensorPrivacyService.java`

Stat:
```
services/core/java/com/android/server/SensorPrivacyService.java | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `6c68edbb746b` CameraServiceProxy: Loosen UID check conditionally

- full: `6c68edbb746be7893732bfe601d4cc15230cc441`
- date/author: 2018-08-31 Danny Baumann

Message body:
> Also allow media UID for camera-in-mediaserver devices.
> Change-Id: I34e9ddb49adc78ba0589e3d64918eca7d675ec98

Files:
- `A	core/res/res/values/lineage_config.xml`
- `A	core/res/res/values/lineage_symbols.xml`
- `M	services/core/java/com/android/server/camera/CameraServiceProxy.java`

Stat:
```
core/res/res/values/lineage_config.xml               | 20 ++++++++++++++++++++
 core/res/res/values/lineage_symbols.xml              | 20 ++++++++++++++++++++
 .../android/server/camera/CameraServiceProxy.java    |  9 +++++++--
 3 files changed, 47 insertions(+), 2 deletions(-)
```

### `66f6ec99790e` BiometricScheduler: Cancel operation if not idle

- full: `66f6ec99790e720d962d0c23abb43d7494e4e746`
- date/author: 2021-12-29 SagarMakhar

Message body:
> - some hals fail to report success/failure (for ex. realme fp hals)
> [DarkJoker360 - Switch to overlays]
> [TARKZiM - Adapt to LineageOS]
> Change-Id: I442ce063280af36a04c25fcbc3dd45a90f196988
> Signed-off-by: SagarMakhar <sagarmakhar@gmail.com>
> Signed-off-by: DarkJoker360 <simoespo159@gmail.com>
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `M	core/res/res/values/lineage_config.xml`
- `M	core/res/res/values/lineage_symbols.xml`
- `M	services/core/java/com/android/server/biometrics/sensors/BiometricScheduler.java`
- `M	services/core/java/com/android/server/biometrics/sensors/BiometricSchedulerOperation.java`
- `M	services/core/java/com/android/server/biometrics/sensors/face/hidl/Face10.java`
- `M	services/core/java/com/android/server/biometrics/sensors/fingerprint/hidl/Fingerprint21.java`
- `M	services/core/java/com/android/server/biometrics/sensors/fingerprint/hidl/Fingerprint21UdfpsMock.java`

Stat:
```
core/res/res/values/lineage_config.xml             |  3 +
 core/res/res/values/lineage_symbols.xml            |  3 +
 .../biometrics/sensors/BiometricScheduler.java     | 72 +++++++++++++++++++++-
 .../sensors/BiometricSchedulerOperation.java       |  4 +-
 .../biometrics/sensors/face/hidl/Face10.java       |  2 +-
 .../sensors/fingerprint/hidl/Fingerprint21.java    |  2 +-
 .../fingerprint/hidl/Fingerprint21UdfpsMock.java   |  6 +-
 7 files changed, 82 insertions(+), 10 deletions(-)
```

### `4707ea6c7f29` DO NOT MERGE Suppress notifications when device enter lockdown

- full: `4707ea6c7f294c5f40e3aa9755feaa11edde9e16`
- date/author: 2022-02-02 Wenhao Wang

Message body:
> This CL makes the following modifcations:
> 1. Add LockPatternUtils.StrongAuthTracker to monitor
> the lockdown mode status of the phone.
> 2. Call mListeners.notifyRemovedLocked with all the
> notifications in the mNotificationList when entering
> the lockdown mode.
> 3. Call mListeners.notifyPostedLocked with all the
> notifications in the mNotificationList when exiting
> the lockdown mode.
> 4. Dismiss the function calls of notifyPostedLocked,
> notifyRemovedLocked, and notifyRankingUpdateLocked
> during the lockdown mode.
> The CL also adds corresponding tests.
> Bug: 173721373
> Test: atest NotificationManagerServiceTest
> Test: atest NotificationListenersTest
> Test: manually verify the paired device cannot receive
> notifications when the host phone is in lockdown mode.
> Ignore-AOSP-First: pending fix for a security issue.
> Change-Id: I7e83544863eeadf8272b6ff8a9bb8136d6466203

Files:
- `M	services/core/java/com/android/server/notification/NotificationManagerService.java`
- `M	services/tests/uiservicestests/AndroidManifest.xml`
- `M	services/tests/uiservicestests/src/com/android/server/notification/NotificationListenersTest.java`
- `M	services/tests/uiservicestests/src/com/android/server/notification/NotificationManagerServiceTest.java`

Stat:
```
.../notification/NotificationManagerService.java   | 99 +++++++++++++++++++++-
 services/tests/uiservicestests/AndroidManifest.xml |  1 +
 .../notification/NotificationListenersTest.java    | 72 +++++++++++++++-
 .../NotificationManagerServiceTest.java            | 65 +++++++++++++-
 4 files changed, 232 insertions(+), 5 deletions(-)
```

### `ef092eacf7e2` Make sure callingPackage belongs to callingUid when checking BG-FGS restrictions.

- full: `ef092eacf7e29a9639badf490f9bfe354748db0f`
- date/author: 2022-05-07 Hui Yu

Message body:
> This is to stop spoofed packageName to pretend to be allowListed
> packageName so it can bypass the BG-FGS restriction. This applies to
> both BG-FGS while-in-use restriction and BG-FGS-start restriction
> since these two restrictions are related.
> Bug: 216695100
> Bug: 215003903
> Test: atest cts/tests/app/src/android/app/cts/ActivityManagerFgsBgStartTest.java#testSpoofPackageName
> Change-Id: Ic14fc331a9b5fbdbcfe6e54a31c8b765513bfd89
> Merged-In: Ic14fc331a9b5fbdbcfe6e54a31c8b765513bfd89
> (cherry picked from commit eef20391ce4d15d4508dc295cb338954a7c69de7)
> Merged-In: Ic14fc331a9b5fbdbcfe6e54a31c8b765513bfd89

Files:
- `M	services/core/java/com/android/server/am/ActiveServices.java`

Stat:
```
.../java/com/android/server/am/ActiveServices.java | 31 +++++++++++++++++++---
 1 file changed, 27 insertions(+), 4 deletions(-)
```

### `e93ccdc5fd26` Clear mInterface before calling resetIkeState()

- full: `e93ccdc5fd26d2067adfdc0b642f8a9b76558fce`
- date/author: 2022-03-30 lucaslin

Message body:
> Clear mInterface before calling resetIkeState() in
> onDefaultNetworkChanged().
> resetIkeState() will trigger interfaceRemoved() to be called.
> If mInterface is set, interfaceRemoved() will clear
> Ikev2VpnRunner which makes VPN disconnect.
> This issue can be reproduced when device establishes VPN
> connection with mobile data first then connects to wifi.
> In this case, onLost() for mobile data will not be called
> because there is a new network(wifi) can satisfy the request,
> so only onAvailable() for wifi will be called.
> Which means onSessionLost() will not be called and only
> onDefaultNetworkChanged() will be called, which makes that
> mInterface is not cleared before interfaceRemoved() is called.
> Bug: 219546241
> Test: Check if VPN is still there when establishing VPN with
>       mobile data first, then connect to wifi and disconnect
>       wifi.
> Change-Id: I7f9a1d9afd2a40762e9fac68edf1fb8ae75df8bc
> (cherry picked from commit 520cc2fde363dd038911b98b8b46259faf58a659)
> Merged-In: I7f9a1d9afd2a40762e9fac68edf1fb8ae75df8bc

Files:
- `M	services/core/java/com/android/server/connectivity/Vpn.java`

Stat:
```
services/core/java/com/android/server/connectivity/Vpn.java | 3 +++
 1 file changed, 3 insertions(+)
```

### `a017078aeda1` DO NOT MERGE. Add a permissions check to LocationManagerService.

- full: `a017078aeda18bf9fdeaa6f8bf1704473ee75800`
- date/author: 2022-04-22 Brian Julian

Message body:
> Prevents apps from reading location requests of other users without INTERACT_ACROSS_USERS permission.
> Bug: 222473855
> Test: Build
> Change-Id: Id591cd39ed7813c649b44d4a3210f0b1fb79b40d
> (cherry picked from commit 16560c093091b7ab390c16137618da6fd916d44e)
> (cherry picked from commit 5b376bc9fd51e1a39fd5e1bd6a698c7cb2b9b3d4)
> Merged-In: Id591cd39ed7813c649b44d4a3210f0b1fb79b40d

Files:
- `M	services/core/java/com/android/server/location/LocationManagerService.java`

Stat:
```
.../java/com/android/server/location/LocationManagerService.java  | 8 ++++++--
 1 file changed, 6 insertions(+), 2 deletions(-)
```

### `c7ef0039a29b` Disallow privileged apps to bypass location restriction

- full: `c7ef0039a29bebe623d22082f832b52860c2cdb7`
- date/author: 2022-04-29 Evan Severson

Message body:
> This bypass was originally allowed to let restricted users who can't use
> location to pair bluetooth devices. This isn't needed anymore with the
> bluetooth permissions.
> Test: Set up restricted profile and pair bluetooth
>       Verify com.android.phone gets rejected
> Bug: 230861324
> Bug: 231496105
> Merged-In: Ib34c0b56ef52f5ee2deceb84b02cd0ff73d8181d
> Change-Id: Ib34c0b56ef52f5ee2deceb84b02cd0ff73d8181d
> (cherry picked from commit 807f4cfc80728313d04f95343e5aea14691aceb0)
> Merged-In: Ib34c0b56ef52f5ee2deceb84b02cd0ff73d8181d

Files:
- `M	core/java/android/app/AppOpsManager.java`

Stat:
```
core/java/android/app/AppOpsManager.java | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```

### `1c64b3d92233` Allow system server uid to bypass location restriction

- full: `1c64b3d922330d2db75fc2a1ee03057e34fb2138`
- date/author: 2022-05-05 Evan Severson

Message body:
> Blocking system server from giving itself location restriction doesn't
> make much sense.
> Test: Disable, reboot, observe bootloop, apply patch, build, flash,
>           observe successful boot
> Bug: 230861324
> Bug: 231496105
> Merged-In: Ic869da4847e4f39896861f3bf6e83f6f6c76ea62
> Change-Id: Ic869da4847e4f39896861f3bf6e83f6f6c76ea62
> (cherry picked from commit 1dddfe1f703cab6e159fafad45f51e8bad207dba)
> Merged-In: Ic869da4847e4f39896861f3bf6e83f6f6c76ea62

Files:
- `M	core/java/android/app/AppOpsManager.java`
- `M	services/core/java/com/android/server/appop/AppOpsService.java`

Stat:
```
core/java/android/app/AppOpsManager.java           | 23 +++++++++++++---------
 .../com/android/server/appop/AppOpsService.java    |  8 ++++++--
 2 files changed, 20 insertions(+), 11 deletions(-)
```

### `f747a1c9ea40` Make CheckOp return allowed if any attr tag for a package is excluded

- full: `f747a1c9ea40be7ea1cb2d7259bf7f2a8bed7944`
- date/author: 2022-05-13 Evan Severson

Message body:
> checkOp doesn't support checking against an attribution tag, this causes
> some checkOps to fail when a noteOp is successful meaning that a
> preflight routine might fail before delivering data and doing the more
> precise check. This only affects when a user restriction is applied and
> there are excepted package+tag.
> Test: Checkop with test app
> Bug: 232502990
> Bug: 231496105
> Merged-In: Idcf5ac9a5401ad8089f5873da1f978fdf9258b5a
> Change-Id: Idcf5ac9a5401ad8089f5873da1f978fdf9258b5a
> (cherry picked from commit 61c2d0291bd5b9b39a1d7db7454b3d7c630e7de9)
> (cherry picked from commit 25f1b6a1ac5c71ebafe4b9235829aa3a79d1dd21)
> Merged-In: Idcf5ac9a5401ad8089f5873da1f978fdf9258b5a

Files:
- `M	services/core/java/com/android/server/appop/AppOpsService.java`

Stat:
```
.../java/com/android/server/appop/AppOpsService.java | 20 +++++++++++++-------
 1 file changed, 13 insertions(+), 7 deletions(-)
```

### `87d8188e6f0f` Remove package title from notification access confirmation intent

- full: `87d8188e6f0ff660196184faf50b3b672f853b83`
- date/author: 2022-04-22 Raphael Kim

Message body:
> Bug: 228178437
> Test: Manually confirmed on an application
> Change-Id: Idad6dc0c71d7b39de0bd9e4ad922b5e6020a6184
> Merged-In: Idad6dc0c71d7b39de0bd9e4ad922b5e6020a6184
> (cherry picked from commit e86cdf4ba16c68d3fe361eec24c99059aeef8536)
> Merged-In: Idad6dc0c71d7b39de0bd9e4ad922b5e6020a6184

Files:
- `M	core/java/com/android/internal/notification/NotificationAccessConfirmationActivityContract.java`
- `M	services/companion/java/com/android/server/companion/CompanionDeviceManagerService.java`

Stat:
```
.../NotificationAccessConfirmationActivityContract.java       |  7 ++-----
 .../server/companion/CompanionDeviceManagerService.java       | 11 +----------
 2 files changed, 3 insertions(+), 15 deletions(-)
```

### `c9909d756011` Stop using invalid URL to prevent unexpected crash

- full: `c9909d75601175bc0f4fe4e472db178b658b4754`
- date/author: 2022-03-08 Chiachang Wang

Message body:
> Verify the input PAC Uri before performing follow-up actions.
> Check if the URL is a valid URL to filter some invalid URLs since
> these invalid URLs could not fall into any subclass of existing
> URLConnections. When the PAC Uri is other invalid URL scheme, it
> will cause an UnsupportedOperationException if there is no proper
> subclass that implements the openConnection() method.
> A malformed URL may crash the system.
> Even it's a valid URL, some subclasses(e.g. JarURLConnection)
> may not have openConnection() implemented. It will also hit the
> problem, so convert the possbile exception from openConnection()
> to re-throw it to IOException which is handled in the existing
> code.
> Bug: 219498290
> Test: atest FrameworksNetTests CtsNetTestCases
> Test: Test with malformed URL
> Change-Id: I22903414380b62051f514e43b93af992f45740b4
> (cherry picked from commit 6390b37a3b32fc7583154d53fda3af8fbd95f59f)
> Merged-In: I22903414380b62051f514e43b93af992f45740b4
> (cherry picked from commit fe57c5bf892c54c495cacd23492532bfa9a63dd7)
> Merged-In: I22903414380b62051f514e43b93af992f45740b4

Files:
- `M	services/core/java/com/android/server/connectivity/PacProxyService.java`

Stat:
```
.../android/server/connectivity/PacProxyService.java  | 19 +++++++++++++++++--
 1 file changed, 17 insertions(+), 2 deletions(-)
```

### `6831f652a7f9` Only allow the system server to connect to sync adapters

- full: `6831f652a7f97a8014a078f50d5d5c554c15065f`
- date/author: 2022-04-19 Makoto Onuki

Message body:
> Bug: 203229608
> Test: Manual test with changing the check logic + debug log
> Change-Id: If18009f61360564d02dcda9b1e5fa15685e3250f
> (cherry picked from commit 58270527d11ac7e5f07d337a402d8edf046a63ee)
> (cherry picked from commit 7d1397a54475ed7fee632339ef7c60b432f0fbff)
> Merged-In: If18009f61360564d02dcda9b1e5fa15685e3250f

Files:
- `M	core/java/android/content/AbstractThreadedSyncAdapter.java`

Stat:
```
.../android/content/AbstractThreadedSyncAdapter.java | 20 ++++++++++++++++++++
 1 file changed, 20 insertions(+)
```

### `a46f446db8c9` Fix brightness slider curve for some devices

- full: `a46f446db8c92945484d188431179413c9c58f1b`
- date/author: 2022-01-16 SagarMakhar

Message body:
> - these devices report max brightness as 2047 or 4095
> Change-Id: I83b38a1334b8df156e4e53b06243c48d565be5d5
> Signed-off-by: SagarMakhar <sagarmakhar@gmail.com>
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `M	packages/SettingsLib/src/com/android/settingslib/display/BrightnessUtils.java`

Stat:
```
.../settingslib/display/BrightnessUtils.java       | 33 +++++-----------------
 1 file changed, 7 insertions(+), 26 deletions(-)
```

### `8c35f4014068` Fix duplicate permission privilege escalation

- full: `8c35f40140682b721362c99a9ce81159089f3962`
- date/author: 2022-04-27 Manjeet Rulhania

Message body:
> Duplicate permissions definition with different group allows
> privilege permission escalation to a different permission group.
> Android studio and gradle plugin does not allow duplicate permissions
> with different attributes, these tools only allow if duplicate
> permissions are exact copies.
> Also platform stores permissions in map at multiple places with permission
> name as key. This suggests that we can disallow duplicate permissions
> during package install/update
> Bug: 213323615
> Test: AppSecurityTests
> Change-Id: I34120fff2ec2a158dfa55779d2afd4bbd49487ff
> Merged-In: I9bc839836786a0876e67fd73c05f8944bb532249
> (cherry picked from commit 548edbb850227e076735615f83f8e23352b0b82d)
> Merged-In: I34120fff2ec2a158dfa55779d2afd4bbd49487ff

Files:
- `M	core/java/android/content/pm/parsing/ParsingPackageUtils.java`
- `M	core/java/android/content/pm/parsing/component/ParsedPermissionUtils.java`

Stat:
```
.../content/pm/parsing/ParsingPackageUtils.java    |  8 ++++
 .../parsing/component/ParsedPermissionUtils.java   | 50 ++++++++++++++++++++++
 2 files changed, 58 insertions(+)
```

### `cd71ed08a233` Remove package name from SafetyNet logs

- full: `cd71ed08a233e522af65de628fa86c9072d2874d`
- date/author: 2022-06-30 Manjeet Rulhania

Message body:
> Bug: 213323615
> Test: AppSecurityTests
> Change-Id: I8f823487ca16861a35135cfc3383fa2ce8258017
> Merged-In: I4b61d13256ce0bfb8fc9d21db52ee78ce2097f14
> (cherry picked from commit dfeea39dbc61ea9884e7e017335cbdf4942fa181)
> Merged-In: I8f823487ca16861a35135cfc3383fa2ce8258017

Files:
- `M	core/java/android/content/pm/parsing/component/ParsedPermissionUtils.java`

Stat:
```
.../android/content/pm/parsing/component/ParsedPermissionUtils.java    | 3 +--
 1 file changed, 1 insertion(+), 2 deletions(-)
```

## frameworks/native

### `83ce920d7e` SurfaceFlinger: Don't cleanup resources from previous frame

- full: `83ce920d7edac575d60bd7e4d7a8b8be7dbe9b55`
- date/author: 2020-11-06 Arne Coucheron

Message body:
> Causes bad lag on some legacy devices.
> Change-Id: I89913d214c7377c73bd307696dbf9aac2f9a5c0a

Files:
- `M	services/surfaceflinger/Android.bp`
- `M	services/surfaceflinger/SurfaceFlinger.cpp`

Stat:
```
services/surfaceflinger/Android.bp         | 1 +
 services/surfaceflinger/SurfaceFlinger.cpp | 2 ++
 2 files changed, 3 insertions(+)
```

### `841295fce3` SurfaceFlinger: Don't cleanup resources from previous frame on virtual display

- full: `841295fce3c302fb63168dafdfd049ac0d89943e`
- date/author: 2022-08-29 nyyu

Message body:
> Causes bad lag on some legacy devices while WFD

Files:
- `M	services/surfaceflinger/SurfaceFlinger.cpp`

Stat:
```
services/surfaceflinger/SurfaceFlinger.cpp | 2 ++
 1 file changed, 2 insertions(+)
```

### `21406131a7` sf: avoiding unnecessary frame skip to reduce janks.

- full: `21406131a75ab5906bf3e61e27166708d85879f0`
- date/author: 2021-09-17 binzhang

Message body:
> The candidate of presnet fence is switched dynamically between front/back buffer, based on current design, it will introudce in big side effect especially for app launching, app resume cases, sometimes the timestamp of the candidate fence is not signaled, but the other candidate has fence signaled already. Then previous logic is not well handled to pick up theright presnet fence candidate. Then frame is skiped.
> This change is to use the legacy logic to pick up fence candidate. It can avoid such abnormal frame skip behavior.
> Change-Id: I055942d9ae9ac6c96eba403aa4bc1979cf128ce8
> CRs-Fixed: 3035044
> Signed-off-by: DarkJoker360 <simoespo159@gmail.com>

Files:
- `M	services/surfaceflinger/SurfaceFlinger.cpp`

Stat:
```
services/surfaceflinger/SurfaceFlinger.cpp | 7 ++-----
 1 file changed, 2 insertions(+), 5 deletions(-)
```

### `4104e5b0fd` Mark accelerometer input as sensor exclusively if there are ABS axis

- full: `4104e5b0fdd823c8b0b2dc0ba888ca1efb69ff42`
- date/author: 2021-12-12 Pierre-Hugues Husson

Message body:
> The reason this is needed is that on -fucked up- Xiami Mi A2 Lite and
> Galaxy J8, the input device reporting power button/vol- reports ACCELEROMETER
> input prop.
> This leads to wrong timestamping ioctl, leading to crashes and broken UI
> Change-Id: I491ab89724c908ef09a23a6427d24a8889bf806a

Files:
- `M	services/inputflinger/reader/EventHub.cpp`

Stat:
```
services/inputflinger/reader/EventHub.cpp | 8 +++++++-
 1 file changed, 7 insertions(+), 1 deletion(-)
```

### `f207b85cc3` SF: Bring back support for disabling backpressure propagation

- full: `f207b85cc367794f30246dfe60c570b1d1a6aeed`
- date/author: 2022-10-09 Adithya R

Message body:
> Taken from CLO (QSSI 13). Some Qualcomm devices can still
> benefit from disabling backpressure propagation by setting:
> debug.sf.disable_backpressure=1
> Change-Id: I2346a1b314666706e1299b295f13b2cef6e00b4d
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `M	services/surfaceflinger/SurfaceFlinger.cpp`
- `M	services/surfaceflinger/SurfaceFlinger.h`

Stat:
```
services/surfaceflinger/SurfaceFlinger.cpp | 8 ++++++--
 services/surfaceflinger/SurfaceFlinger.h   | 1 +
 2 files changed, 7 insertions(+), 2 deletions(-)
```

## frameworks/opt/telephony

### `e848271759` Avoid SubscriptionManager#getUriForSubscriptionId calls with invalid subIds

- full: `e8482717593d7290efe883f00f2d5b02f221d2f8`
- date/author: 2020-06-11 Bruno Martins

Message body:
> It seems like the SIM card can take longer to load on certain legacy CDMA devices,
> thus causing the subscription ID not to be valid during early telephony init.
> Just skip calling SubscriptionController#setMccMnc or setCountryIso at that point,
> so to avoid any subsequent calls to SubscriptionManager#getUriForSubscriptionId with
> an invalid subId, which then makes the phone process crash. Once the SIM is loaded,
> SubscriptionInfoUpdater will take care of updating the DB with the proper URI.
> Change-Id: I8bd71127aecff9577bb0d3b9d7cab7a01a076e87

Files:
- `M	src/java/com/android/internal/telephony/GsmCdmaPhone.java`

Stat:
```
src/java/com/android/internal/telephony/GsmCdmaPhone.java | 11 ++++++++---
 1 file changed, 8 insertions(+), 3 deletions(-)
```

### `2b6d45d435` 2G wants proper signal strength too

- full: `2b6d45d435c6ebc98cafb9820a44fb50e2c4dd16`
- date/author: 2019-10-29 Arne Coucheron

Message body:
> Change-Id: Ibe3acd8e214075199127b4c114a222b26aaf8498

Files:
- `M	src/java/com/android/internal/telephony/RIL.java`

Stat:
```
src/java/com/android/internal/telephony/RIL.java | 3 +++
 1 file changed, 3 insertions(+)
```

### `45ba039613` telephony: Squashed support for simactivation feature

- full: `45ba03961385e76220d9e6ee952d9478dbb4d36b`
- date/author: 2017-09-06 Bruno Martins

Message body:
>  * This is a squash of the "OldRilFeatures" implementation plus
>    the following changes, forward-ported to R.
>    Author: Danny Baumann <dannybaumann@web.de>
>    Date:   Mon Dec 7 16:37:45 2015 +0100
>        Also activate default UICC apps once after SIM presence.
>        Some devices apparently need this, and it shouldn't hurt on other
>        devices either.
>        Change-Id: I7feb27cceeffc30081e682a6f6b0e2bdb6ad5087
>    Author: Danny Baumann <dannybaumann@web.de>
>    Date:   Thu Nov 5 11:06:09 2015 +0100
>        Activate default UICC application if not done automatically.
>        Provides compatibility to the pre-M behaviour.
>        Change-Id: Ie87e40cf1da3b19fd37e2c07ff50845f0842216a
> Change-Id: I785a91dadd79713f57641a3c20a94a0220a723e9

Files:
- `M	src/java/com/android/internal/telephony/BaseCommands.java`
- `M	src/java/com/android/internal/telephony/CommandsInterface.java`
- `M	src/java/com/android/internal/telephony/RIL.java`
- `M	src/java/com/android/internal/telephony/uicc/UiccProfile.java`
- `M	tests/telephonytests/src/com/android/internal/telephony/SimulatedCommandsVerifier.java`

Stat:
```
.../android/internal/telephony/BaseCommands.java   |  3 +-
 .../internal/telephony/CommandsInterface.java      | 11 ++---
 src/java/com/android/internal/telephony/RIL.java   | 20 ++++++---
 .../internal/telephony/uicc/UiccProfile.java       | 51 ++++++++++++++++++++++
 .../telephony/SimulatedCommandsVerifier.java       |  3 +-
 5 files changed, 69 insertions(+), 19 deletions(-)
```

### `215541e05b` Telephony: Add option for using regular poll state for airplane mode

- full: `215541e05b1a094aacb10b9f051fdb960e943368`
- date/author: 2016-09-19 Arne Coucheron

Message body:
> The modemTriggeredPollState breaks airplane mode on some devices.
> Although the UI shows that airplane mode is activated, the fact is that
> the radio remains active and in service. By using regular pollState()
> here, service state in sim status shows correctly radio off.
> Enable with setting prop:
> ro.telephony.ril.config=legacypollstate
> Test: Insert SIM card. Put device into airplane mode. Go into
> SIM Status and verify that it says "Radio off".
> Change-Id: If2ab5b088a13b1a159e01f82fbea1f58a77b64cd

Files:
- `M	src/java/com/android/internal/telephony/ServiceStateTracker.java`

Stat:
```
.../android/internal/telephony/ServiceStateTracker.java | 17 +++++++++++++++--
 1 file changed, 15 insertions(+), 2 deletions(-)
```

## hardware/lineage/interfaces

### `2023118` wifi: 1.0-legacy: Add provision to create/remove dynamic interface(s).

- full: `202311857d6908d5e78da46a4d01fe295444b57e`
- date/author: 2018-06-07 Purushottam Kushwaha

Message body:
> This commit does following:
>  - Add/Remove softap interface at runtime, if needed.
>  - Use wlan.concurrent.interface as default softap interface.
>  - Add build time support to enable SAP+SAP feature using
>    QC_WIFI_HIDL_FEATURE_DUAL_AP flag. if enabled use wlan.interface
>    as second SAP interface.
> Change-Id: Icde3d54eda0f142e20f33cdb7ed95152eeee0bec
> CRs-Fixed: 2257197
> wifi: Add logic to create secondary interface for STA mode too.
> Previously we introduced dynamic interface create/remove logic for
> SAP interface where wlan.concurrent.interface was given first
> preference for SAP interface.
> Remove this preference and fallback to use the default order of
> choosing interface names. Also add create/remove logic for secondary
> interface in STA mode too.
> Change-Id: Iec5c4492096327a18e67f5129736a9bd3c8533f0
> CRs-Fixed: 2268421
> wifi: Remove dynamic interfaces as part of wifi chip stop/cleanup.
> During interface initialization for additional SAP/STA request, new
> interface is created dynamically. This interface is removed during

Files:
- `M	wifi/1.0-legacy/wifi_chip.cpp`
- `M	wifi/1.0-legacy/wifi_chip.h`

Stat:
```
wifi/1.0-legacy/wifi_chip.cpp | 101 +++++++++++++++++++++++++++++++-----------
 wifi/1.0-legacy/wifi_chip.h   |   4 ++
 2 files changed, 79 insertions(+), 26 deletions(-)
```

## hardware/ril

### `c434fb5` Initial commit

- full: `c434fb5b576d480a5ddafa89c6e8812178266952`
- date/author: 2022-04-22 Khalvat-M

Files:
- `A	README.md`

Stat:
```
README.md | 1 +
 1 file changed, 1 insertion(+)
```

### `38f6b26` import sources

- full: `38f6b262b6107cfb7d072e11d748f21442987c72`
- date/author: 2022-04-22 Khalvat-M

Files:
- `A	Android.bp`
- `A	CleanSpec.mk`
- `A	METADATA`
- `A	OWNERS`
- `A	include/libril/ril_ex.h`
- `A	include/telephony/librilutils.h`
- `A	include/telephony/record_stream.h`
- `A	include/telephony/ril.h`
- `A	include/telephony/ril_cdma_sms.h`
- `A	include/telephony/ril_mcc.h`
- `A	include/telephony/ril_mnc.h`
- `A	include/telephony/ril_msim.h`
- `A	include/telephony/ril_nv_items.h`
- `A	libril/Android.mk`
- `A	libril/MODULE_LICENSE_APACHE2`
- `A	libril/NOTICE`
- `A	libril/RilSapSocket.cpp`
- `A	libril/RilSapSocket.h`
- `A	libril/RilSocket.h`
- `A	libril/ril.cpp`
- `A	libril/rilSocketQueue.h`
- `A	libril/ril_commands.h`
- `A	libril/ril_event.cpp`
- `A	libril/ril_event.h`
- `A	libril/ril_internal.h`
- `A	libril/ril_service.cpp`
- `A	libril/ril_service.h`
- `A	libril/ril_unsol_commands.h`
- `A	libril/sap_service.cpp`
- `A	libril/sap_service.h`
- `A	librilutils/Android.bp`
- `A	librilutils/librilutils.c`
- `A	librilutils/proto/sap-api.options`
- `A	librilutils/proto/sap-api.proto`
- `A	librilutils/record_stream.c`
- `A	reference-ril/Android.mk`
- `A	reference-ril/MODULE_LICENSE_APACHE2`
- `A	reference-ril/NOTICE`
- `A	reference-ril/OWNERS`
- `A	reference-ril/at_tok.c`
- `A	reference-ril/at_tok.h`
- `A	reference-ril/atchannel.c`
- `A	reference-ril/atchannel.h`
- `A	reference-ril/misc.c`
- `A	reference-ril/misc.h`
- `A	reference-ril/reference-ril.c`
- `A	reference-ril/ril.h`
- `A	rild/Android.mk`
- `A	rild/MODULE_LICENSE_APACHE2`
- `A	rild/NOTICE`
- `A	rild/rild.c`
- `A	rild/rild.legacy.rc`
- `A	rild/rild.rc`

Stat:
```
 libril/sap_service.h                 |   33 +
 librilutils/Android.bp               |   46 +
 librilutils/librilutils.c            |   24 +
 librilutils/proto/sap-api.options    |   23 +
 librilutils/proto/sap-api.proto      |  306 ++
 librilutils/record_stream.c          |  186 +
 reference-ril/Android.mk             |   58 +
 reference-ril/MODULE_LICENSE_APACHE2 |    0
 reference-ril/NOTICE                 |  190 +
 reference-ril/OWNERS                 |    9 +
 reference-ril/at_tok.c               |  190 +
 reference-ril/at_tok.h               |   30 +
 reference-ril/atchannel.c            |  959 ++++
 reference-ril/atchannel.h            |  124 +
 reference-ril/misc.c                 |   30 +
 reference-ril/misc.h                 |   20 +
 reference-ril/reference-ril.c        | 3816 +++++++++++++++
 reference-ril/ril.h                  |    1 +
 rild/Android.mk                      |   44 +
 rild/MODULE_LICENSE_APACHE2          |    0
 rild/NOTICE                          |  190 +
 rild/rild.c                          |  234 +
 rild/rild.legacy.rc                  |    5 +
 rild/rild.rc                         |    5 +
 53 files changed, 28444 insertions(+)
```

### `f2d2bab` libril: Bounds check s_commands

- full: `f2d2baba33fe33b8b065df1986f999921eaf2c0f`
- date/author: 2018-06-26 Paul Keith

Message body:
> * We shouldn't be assuming this is always going to be valid
> Change-Id: Ibd43133340d86f7c60ead5f7de63c73b05d00f2e

Files:
- `M	libril/ril.cpp`

Stat:
```
libril/ril.cpp | 5 +++++
 1 file changed, 5 insertions(+)
```

### `24c0cb7` libril: Fix manual network selection with old modem

- full: `24c0cb70531d9293ec07a3739dfa7a09ebe68f21`
- date/author: 2018-09-19 faust93

Message body:
>  * Old modem sends and applies mccmnc+network type, but new aosp
>    telephony uses only digits.
>  * Manually cut or append the "+" and strings after that to work around.
> Change-Id: I1015e6c0d6afdc0c03d70e9491d49331703eddcc

Files:
- `M	libril/Android.mk`
- `M	libril/ril_service.cpp`

Stat:
```
libril/Android.mk      |  4 ++++
 libril/ril_service.cpp | 12 ++++++++++++
 2 files changed, 16 insertions(+)
```

### `4c02101` libril: Restore support for RIL v6, v8 and v9 stacks

- full: `4c02101d0516c07dd080fd51e5c8e5e4bd46cee3`
- date/author: 2017-04-23 Adrian DC

Message body:
>  * Allow RIL_SignalStrength_v8 structures to pass checks
>  * Fill v10 SCDMA field rscp with invalid value INT_MAX
> Change-Id: I8c2a5eeadc7b441ab80e3dcd8c8e9e75bd6b0b79
> Signed-off-by: Adrian DC <radian.dc@gmail.com>

Files:
- `M	libril/ril_service.cpp`

Stat:
```
libril/ril_service.cpp | 142 ++++++++++++++++++++++++++++++++++++++++++++-----
 1 file changed, 130 insertions(+), 12 deletions(-)
```

### `4979b04` FR51015: Tuning of Binder buffer for rild.

- full: `4979b0484a7f36694d99729daeabb86be95602af`
- date/author: 2018-07-19 Ruthwar Ambeer

Message body:
> Tuned the Binder buffer to 500KB as it is not
> going to use the default allocated 1MB which
> saves RAM for 32 bit processors.
> Change-Id: Ifea2720f8e853643a37912c3459e923168677b1e
> CRs-Fixed: 2283052

Files:
- `M	libril/ril.cpp`
- `M	rild/rild.c`

Stat:
```
libril/ril.cpp | 13 +++++++++++++
 rild/rild.c    |  2 ++
 2 files changed, 15 insertions(+)
```

### `f455917` Make RIL command headers overlayable by devices.

- full: `f455917c22a10dfc4c79b1881bfc5b96560e5204`
- date/author: 2018-06-22 Danny Baumann

Message body:
> Change-Id: I73e11e10dd18d0ed73fa063091bc2bde35014b5f

Files:
- `M	libril/ril.cpp`

Stat:
```
libril/ril.cpp | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```

## hardware/qcom/audio

### `606c447035` audio: Make CVD version retrieval nonfatal with ACDB v1

- full: `606c44703557eeb30d3bc9a8b000b099cfa4e74a`
- date/author: 2018-01-16 D. Andrei Măceș

Message body:
> This information is only needed at the initialization of ACDB v[23].
> Change-Id: I5bbd99d661c55ca623cbe8fb56b54f29888de47c
> Signed-off-by: D. Andrei Măceș <andrei@unlegacy-android.org>

Files:
- `M	hal/acdb.c`

Stat:
```
hal/acdb.c | 9 ++++++++-
 1 file changed, 8 insertions(+), 1 deletion(-)
```

### `fb16934aeb` Revert "msm8x74: remove from top level makefile"

- full: `fb16934aebdd03e03e61184ea3b4ce6d6dc3b285`
- date/author: 2016-08-24 Chirayu Desai

Message body:
> This reverts commit 1c9849ca9873ec815caf52935aa772b22658219e.
> Change-Id: I5ba7e814ead8467f0b7e5928e22ed73fc7848b8b

Files:
- `M	Android.mk`

Stat:
```
Android.mk | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

## hardware/qcom/display

### `c4d6b604d` Snap for 6646601 from 16b6e209088b9c4fa86711a28a8ed84988f4fcc5 to rvc-qpr1-release

- full: `c4d6b604d9430419c78c2213c875fa4473fb0870`
- date/author: 2020-07-01 android-build-team Robot

Message body:
> Change-Id: Ieea08610b85da0db9c3087e6306b19be9d2c55b8

Stat:
```
msm8998/sdm/libs/hwc2/hwc_callbacks.cpp | 18 ++++++++++++------
 msm8998/sdm/libs/hwc2/hwc_callbacks.h   |  6 ++++++
 msm8998/sdm/libs/hwc2/hwc_session.cpp   |  2 +-
 3 files changed, 19 insertions(+), 7 deletions(-)
```

### `dc23dbfff` Snap for 6649874 from 83d01ad781fdd9237f80ab96e3a25ba21221f75f to rvc-qpr1-release

- full: `dc23dbfff7c6ec06bd5788a7c15b6a1687492b9a`
- date/author: 2020-07-02 android-build-team Robot

Message body:
> Change-Id: I3d878a70b5205ecaca9233fff5607b5af16f7844

### `2fd429cb5` msm8996: gralloc1: Allow sign conversion errors for kernel headers

- full: `2fd429cb5f12e823c3bd6f970748df7fbf3270d9`
- date/author: 2018-09-30 Ethan Chen

Message body:
> * The msm_media_info.h header contains many instances of signed/unsigned
>   mismatches, so allow sign conversion errors when compiling against the
>   actual kernel headers.
> Change-Id: I9dcba81b5ec8a793c7eb8e6c446038ef60f8790e

Files:
- `M	msm8996/libgralloc1/Android.mk`

Stat:
```
msm8996/libgralloc1/Android.mk | 3 +++
 1 file changed, 3 insertions(+)
```

### `8ae7c297f` hwc: msm8084: Set ioprio for vsync thread

- full: `8ae7c297f306a715a7539631b897b8e4eb542138`
- date/author: 2017-11-30 Steve Kondik

Message body:
>  * We're not doing this automatically anymore.
> Change-Id: I6273ee8db9312948334165445cbb6092e215f293

Files:
- `M	msm8084/libhwcomposer/Android.mk`
- `M	msm8084/libhwcomposer/hwc_vsync.cpp`

Stat:
```
msm8084/libhwcomposer/Android.mk    | 3 ++-
 msm8084/libhwcomposer/hwc_vsync.cpp | 2 ++
 2 files changed, 4 insertions(+), 1 deletion(-)
```

### `83acd6245` msm8084: Include what we use.

- full: `83acd6245558be28506e071a69f6b94da4655af4`
- date/author: 2017-12-12 Dan Albert

Message body:
> Test: mma
> Bug: None
> Change-Id: I0611088b5fe0d7b3c3a7468575abb2756d590091
> Exempt-From-Owner-Approval: trivial cleanup

Files:
- `M	msm8084/libcopybit/software_converter.cpp`
- `M	msm8084/libgralloc/ionalloc.cpp`
- `M	msm8084/libqdutils/comptype.h`

Stat:
```
msm8084/libcopybit/software_converter.cpp | 2 ++
 msm8084/libgralloc/ionalloc.cpp           | 2 ++
 msm8084/libqdutils/comptype.h             | 1 +
 3 files changed, 5 insertions(+)
```

### `2e4e04ab7` msm8084: Use libhwui.so instead of libskia.so

- full: `2e4e04ab7cf47c62ebab3d2373b01c8562a95008`
- date/author: 2018-02-27 Alexey Polyudov

Message body:
> Change-Id: Ie60ee11910f7e0b2da20e8634c38265e86b5742c
> Signed-off-by: Alexey Polyudov <apolyudov@google.com>

Files:
- `M	msm8084/libhwcomposer/Android.mk`

Stat:
```
msm8084/libhwcomposer/Android.mk | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `af9376942` msm8084: Add additional build flags to avoid errors

- full: `af9376942ef16f075e504d69cdfda9c96fb18463`
- date/author: 2018-11-04 gabrielgagz

Message body:
> Change-Id: I392addb8a56a469dd55624daddbcd08359adbe2a

Files:
- `M	msm8084/common.mk`

Stat:
```
msm8084/common.mk | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `bd65fa21e` msm8084: display: Don't use gnu-oldstyle field designators

- full: `bd65fa21e67cd991afcddbe730ca232b4e2d93a2`
- date/author: 2016-09-25 Elektroschmock

Message body:
> Improves code portability
> Change-Id: If02067767812c43bc819e5918da0019bee271c5a

Files:
- `M	msm8084/libcopybit/copybit.cpp`
- `M	msm8084/libcopybit/copybit_c2d.cpp`
- `M	msm8084/libgralloc/gralloc.cpp`
- `M	msm8084/libhwcomposer/hwc.cpp`
- `M	msm8084/libmemtrack/memtrack_msm.c`

Stat:
```
msm8084/libcopybit/copybit.cpp     | 20 +++++++-------
 msm8084/libcopybit/copybit_c2d.cpp | 20 +++++++-------
 msm8084/libgralloc/gralloc.cpp     | 54 +++++++++++++++++++-------------------
 msm8084/libhwcomposer/hwc.cpp      | 24 ++++++++---------
 msm8084/libmemtrack/memtrack_msm.c | 20 +++++++-------
 5 files changed, 69 insertions(+), 69 deletions(-)
```

### `bbbf159db` msm8084: Use generated kernel headers

- full: `bbbf159db72141b078b8e5c56361fa892e968f0a`
- date/author: 2016-09-11 Arne Coucheron

Message body:
> Change-Id: I161486572b58c47641499842640c69ed666e5289

Files:
- `M	msm8084/common.mk`
- `M	msm8084/libcopybit/Android.mk`
- `M	msm8084/libexternal/Android.mk`
- `M	msm8084/libgralloc/Android.mk`
- `M	msm8084/libhwcomposer/Android.mk`
- `M	msm8084/liboverlay/Android.mk`
- `M	msm8084/libqdutils/Android.mk`
- `M	msm8084/libqservice/Android.mk`
- `M	msm8084/libvirtual/Android.mk`

Stat:
```
msm8084/common.mk                | 3 ---
 msm8084/libcopybit/Android.mk    | 4 ++--
 msm8084/libexternal/Android.mk   | 4 ++--
 msm8084/libgralloc/Android.mk    | 8 ++++----
 msm8084/libhwcomposer/Android.mk | 4 ++--
 msm8084/liboverlay/Android.mk    | 4 ++--
 msm8084/libqdutils/Android.mk    | 6 +++---
 msm8084/libqservice/Android.mk   | 4 ++--
 msm8084/libvirtual/Android.mk    | 4 ++--
 9 files changed, 19 insertions(+), 22 deletions(-)
```

### `c7ca36054` hwcomposer: Work around overzealous fortify checks

- full: `c7ca360547de32fbdff1bea72ae53e907a889903`
- date/author: 2019-09-07 Tim Kryger

Message body:
> Storage for six pollfd structs is allocated on the stack in a 2d array.
> Subsequently, the address of the first element is passed to poll along
> with the same total number of fds.  At this point, the fortify dynamic
> checker, considering only one of the dimensions of the array, throws an
> error and warns that array is too small.  Since the array is actually
> sized appropriately, use a reinterpret_cast to subvert the checker.
> Bug: 77323983
> Change-Id: Ib88c5a00bc84b3d05be95baf57df5f522a769da4

Files:
- `M	msm8084/libhwcomposer/hwc_vsync.cpp`
- `M	msm8994/libhwcomposer/hwc_vsync.cpp`

Stat:
```
msm8084/libhwcomposer/hwc_vsync.cpp | 3 ++-
 msm8994/libhwcomposer/hwc_vsync.cpp | 3 ++-
 2 files changed, 4 insertions(+), 2 deletions(-)
```

### `3b61fab67` libmemtrack: Add open method for msm8084.memtrack

- full: `3b61fab67d13d672e2818076a6ed5fa8acada4d0`
- date/author: 2016-11-04 Ruchi Kandoi

Message body:
> Open method is used to dl-open the HAL for hidl.
> Test: HIDL successfully loads the HAL
> Bug: 31180823
> Change-Id: I1b5f24328488e3194fd6b42a92da33e6e9fca8bb
> Signed-off-by: Ruchi Kandoi <kandoiruchi@google.com>

Files:
- `M	msm8084/libmemtrack/memtrack_msm.c`

Stat:
```
msm8084/libmemtrack/memtrack_msm.c | 34 +++++++++++++++++++++++++++++++++-
 1 file changed, 33 insertions(+), 1 deletion(-)
```

### `ebbe161e1` Add missing includes.

- full: `ebbe161e1ca9c265b95738a3f4c28603186ea2dc`
- date/author: 2017-10-16 Dan Albert

Message body:
> Test: mma
> Bug: None
> Change-Id: I945e22b606e0ed3b944ac2bc352b13ed9a73ed7d
> (cherry picked from commit 6a8d7abeb4d70962eab7b91802c1e739024d3edc)

Files:
- `M	msm8084/libmemtrack/memtrack_msm.c`

Stat:
```
msm8084/libmemtrack/memtrack_msm.c | 1 +
 1 file changed, 1 insertion(+)
```

### `52897eb0e` Make memtrack build with the VNDK.

- full: `52897eb0ecbf6fc8db4f4e3b47e3faa174ac6aab`
- date/author: 2018-01-25 Steven Moreland

Message body:
> When the vndk is enabled (BOARD_VNDK_VERSION=current),
> vendor libraries must only link against vendor variants
> in the build system. This also means that they receive
> restricted sets of headers and that automatic global
> headers are restricted.
> Test: build memtrack with BOARD_VNDK_VERSION=current
> Bug: 69526027
> Change-Id: Ie3cb9ffb72931fbb0cc816f5158a649e09f7bb43

Files:
- `M	msm8084/libmemtrack/memtrack_msm.c`

Stat:
```
msm8084/libmemtrack/memtrack_msm.c | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `f9be55ce3` Revert "msm8974: deprecate msm8974"

- full: `f9be55ce36a7a6f7c0c7bc8b22e3e0afa1513a9c`
- date/author: 2020-01-13 Chirayu Desai

Message body:
> This reverts commit a8a53d301806a2134e72b55797378e6f7cf63e14.
> Change-Id: I0f9c0ab0918d112c2a0ad4796e6e73a07b98fd1a

Files:
- `A	msm8974/Android.mk`
- `A	msm8974/common.mk`
- `A	msm8974/libcopybit/Android.mk`
- `A	msm8974/libcopybit/MODULE_LICENSE_APACHE2`
- `A	msm8974/libcopybit/NOTICE`
- `A	msm8974/libcopybit/c2d2.h`
- `A	msm8974/libcopybit/copybit.cpp`
- `A	msm8974/libcopybit/copybit.h`
- `A	msm8974/libcopybit/copybit_c2d.cpp`
- `A	msm8974/libcopybit/copybit_priv.h`
- `A	msm8974/libcopybit/software_converter.cpp`
- `A	msm8974/libcopybit/software_converter.h`
- `A	msm8974/libexternal/Android.mk`
- `A	msm8974/libexternal/external.cpp`
- `A	msm8974/libexternal/external.h`
- `A	msm8974/libgralloc/Android.mk`
- `A	msm8974/libgralloc/MODULE_LICENSE_APACHE2`
- `A	msm8974/libgralloc/NOTICE`
- `A	msm8974/libgralloc/alloc_controller.cpp`
- `A	msm8974/libgralloc/alloc_controller.h`
- `A	msm8974/libgralloc/fb_priv.h`
- `A	msm8974/libgralloc/framebuffer.cpp`
- `A	msm8974/libgralloc/gpu.cpp`
- `A	msm8974/libgralloc/gpu.h`
- `A	msm8974/libgralloc/gr.h`
- `A	msm8974/libgralloc/gralloc.cpp`
- `A	msm8974/libgralloc/gralloc_priv.h`
- `A	msm8974/libgralloc/ionalloc.cpp`
- `A	msm8974/libgralloc/ionalloc.h`
- `A	msm8974/libgralloc/mapper.cpp`
- `A	msm8974/libgralloc/memalloc.h`
- `A	msm8974/libhwcomposer/Android.mk`
- `A	msm8974/libhwcomposer/hwc.cpp`
- `A	msm8974/libhwcomposer/hwc_ad.cpp`
- `A	msm8974/libhwcomposer/hwc_ad.h`
- `A	msm8974/libhwcomposer/hwc_copybit.cpp`
- `A	msm8974/libhwcomposer/hwc_copybit.h`
- `A	msm8974/libhwcomposer/hwc_fbupdate.cpp`
- `A	msm8974/libhwcomposer/hwc_fbupdate.h`
- `A	msm8974/libhwcomposer/hwc_mdpcomp.cpp`
- `A	msm8974/libhwcomposer/hwc_mdpcomp.h`
- `A	msm8974/libhwcomposer/hwc_qclient.cpp`
- `A	msm8974/libhwcomposer/hwc_qclient.h`
- `A	msm8974/libhwcomposer/hwc_uevents.cpp`
- `A	msm8974/libhwcomposer/hwc_utils.cpp`
- `A	msm8974/libhwcomposer/hwc_utils.h`
- `A	msm8974/libhwcomposer/hwc_vsync.cpp`
- `A	msm8974/liblight/Android.mk`
- `A	msm8974/liblight/NOTICE`
- `A	msm8974/liblight/lights.c`
- `A	msm8974/libmemtrack/Android.mk`
- `A	msm8974/libmemtrack/kgsl.c`
- `A	msm8974/libmemtrack/memtrack_msm.c`
- `A	msm8974/libmemtrack/memtrack_msm.h`
- `A	msm8974/liboverlay/Android.mk`
- `A	msm8974/liboverlay/mdpWrapper.h`
- `A	msm8974/liboverlay/overlay.cpp`
- `A	msm8974/liboverlay/overlay.h`
- `A	msm8974/liboverlay/overlayCtrl.cpp`
- `A	msm8974/liboverlay/overlayCtrlData.h`
- `A	msm8974/liboverlay/overlayMdp.cpp`
- `A	msm8974/liboverlay/overlayMdp.h`
- `A	msm8974/liboverlay/overlayMdpRot.cpp`
- `A	msm8974/liboverlay/overlayMdssRot.cpp`
- `A	msm8974/liboverlay/overlayMem.h`
- `A	msm8974/liboverlay/overlayRotator.cpp`
- `A	msm8974/liboverlay/overlayRotator.h`
- `A	msm8974/liboverlay/overlayUtils.cpp`
- `A	msm8974/liboverlay/overlayUtils.h`
- `A	msm8974/liboverlay/overlayWriteback.cpp`
- `A	msm8974/liboverlay/overlayWriteback.h`
- `A	msm8974/liboverlay/pipes/overlay3DPipe.h`
- `A	msm8974/liboverlay/pipes/overlayGenPipe.cpp`
- `A	msm8974/liboverlay/pipes/overlayGenPipe.h`
- `A	msm8974/libqdutils/Android.mk`
- `A	msm8974/libqdutils/comptype.cpp`
- `A	msm8974/libqdutils/comptype.h`
- `A	msm8974/libqdutils/idle_invalidator.cpp`
- `A	msm8974/libqdutils/idle_invalidator.h`
- `A	msm8974/libqdutils/mdp_version.cpp`
- ... 12 more

Stat:
```
 msm8974/liboverlay/overlayUtils.h           |  834 +++++++++++++
 msm8974/liboverlay/overlayWriteback.cpp     |  255 ++++
 msm8974/liboverlay/overlayWriteback.h       |  118 ++
 msm8974/liboverlay/pipes/overlay3DPipe.h    |  465 +++++++
 msm8974/liboverlay/pipes/overlayGenPipe.cpp |  179 +++
 msm8974/liboverlay/pipes/overlayGenPipe.h   |  101 ++
 msm8974/libqdutils/Android.mk               |   30 +
 msm8974/libqdutils/comptype.cpp             |   33 +
 msm8974/libqdutils/comptype.h               |   81 ++
 msm8974/libqdutils/idle_invalidator.cpp     |   92 ++
 msm8974/libqdutils/idle_invalidator.h       |   60 +
 msm8974/libqdutils/mdp_version.cpp          |  170 +++
 msm8974/libqdutils/mdp_version.h            |  120 ++
 msm8974/libqdutils/profiler.cpp             |  190 +++
 msm8974/libqdutils/profiler.h               |  108 ++
 msm8974/libqdutils/qdMetaData.cpp           |   95 ++
 msm8974/libqdutils/qdMetaData.h             |   94 ++
 msm8974/libqservice/Android.mk              |   20 +
 msm8974/libqservice/IQClient.cpp            |   75 ++
 msm8974/libqservice/IQClient.h              |   53 +
 msm8974/libqservice/IQService.cpp           |  163 +++
 msm8974/libqservice/IQService.h             |   69 ++
 msm8974/libqservice/QService.cpp            |   87 ++
 msm8974/libqservice/QService.h              |   59 +
 92 files changed, 22126 insertions(+)
```

### `f8f6aaa52` display: add TARGET_PROVIDES_LIBLIGHT

- full: `f8f6aaa52642ba7d51c0dd8315ea3dcb9c6eb09c`
- date/author: 2014-01-21 Giulio Cervera

Message body:
> Change-Id: I9388f3582d74b4b569e2807e4ec6177dc50f38d0

Files:
- `M	msm8084/Android.mk`
- `M	msm8226/Android.mk`
- `M	msm8909/Android.mk`
- `M	msm8960/Android.mk`
- `M	msm8974/Android.mk`
- `M	msm8994/Android.mk`
- `M	msm8996/Android.mk`
- `M	msm8998/Android.mk`

Stat:
```
msm8084/Android.mk | 6 +++++-
 msm8226/Android.mk | 6 +++++-
 msm8909/Android.mk | 6 +++++-
 msm8960/Android.mk | 6 +++++-
 msm8974/Android.mk | 6 +++++-
 msm8994/Android.mk | 5 ++++-
 msm8996/Android.mk | 5 ++++-
 msm8998/Android.mk | 5 ++++-
 8 files changed, 37 insertions(+), 8 deletions(-)
```

### `07a23c484` msm8960: copybit: Fix type conversion error for GCC 4.7

- full: `07a23c48412abe80cf4d5bc4047dd9c7d1e5fd42`
- date/author: 2016-09-24 Naseer Ahmen

Message body:
> GCC 4.7 has stricter type conversion rules
> Change-Id: I699cfe1ceafb5728fb8e6f34f7b1996d3c812e7e

Files:
- `M	msm8960/libcopybit/copybit_c2d.cpp`

Stat:
```
msm8960/libcopybit/copybit_c2d.cpp | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```

### `7eb178a03` msm8974: Move QCOM HALs to vendor partition

- full: `7eb178a033eb9d26b48804e4f9579126c7f2ca35`
- date/author: 2017-02-24 Jiyong Park

Message body:
> In order to build generic system image that is agnostic to SoC or
> device, such HALs should be moved from system partition to vendor
> partition.
> HALs moved: copybit, gralloc, hwcomposer, light, memtrack, hdmi_cec
> Bug: 34826389
> Bug: 35232083
> Test: build & run and check whether the HAL is loaded from
> /vendor/lib[64]/hw.
> $ su; lsof | grep hwcomposer
> Change-Id: I2bb617ac71ab040a5b1ba306c194e8672ac84561
> Keep msm8974 in sync with the rest, post removal
> Signed-off-by: D. Andrei Măceș <Andrei.Maces@alumni.nd.edu>

Files:
- `M	msm8974/libcopybit/Android.mk`
- `M	msm8974/libgralloc/Android.mk`
- `M	msm8974/libhwcomposer/Android.mk`
- `M	msm8974/liblight/Android.mk`
- `M	msm8974/libmemtrack/Android.mk`

Stat:
```
msm8974/libcopybit/Android.mk    | 3 ++-
 msm8974/libgralloc/Android.mk    | 3 ++-
 msm8974/libhwcomposer/Android.mk | 3 ++-
 msm8974/liblight/Android.mk      | 3 ++-
 msm8974/libmemtrack/Android.mk   | 3 ++-
 5 files changed, 10 insertions(+), 5 deletions(-)
```

### `fecf7c227` msm8974: hwcomposer: Fix regression in hwc_sync

- full: `fecf7c227bd4383a461a3935bd0181f53ec64728`
- date/author: 2016-12-23 Alex Naidis

Message body:
> Hwc_sync is in the hotpath of display
> rendering and gets called every ~17ms
> during active rerendering.
> Reading the property "debug.egl.swapinterval"
> on every execution of hwc_sync causes a major
> regression where the execution of hwc_sync
> is much slower than it can be.
> Doing I/O in hotpaths is inacceptable
> and can cause an unnecessary constant
> I/O load, additionally to the slowdown
> in display rendering which was caused
> in this case.
> As solution, we condition this debugging
> feature with "DISPLAY_DEBUG_SWAPINTERVAL",
> so it can be enabled when explicitly needed.
> Gralloc is not directly affected by the regression,
> it was adjusted to match the conditioning
> of the swapinterval debugging feature.
> The HALs of msm8084,msm8226,msm8909,msm8960 and
> msm8994 are affected by the regression and

Files:
- `M	msm8974/common.mk`
- `M	msm8974/libgralloc/framebuffer.cpp`
- `M	msm8974/libhwcomposer/hwc_utils.cpp`

Stat:
```
msm8974/common.mk                   | 4 ++++
 msm8974/libgralloc/framebuffer.cpp  | 2 ++
 msm8974/libhwcomposer/hwc_utils.cpp | 2 ++
 3 files changed, 8 insertions(+)
```

### `9ce4672e3` msm8974: libgralloc: Fix adding offset to the mapped base address

- full: `9ce4672e39a22c4b64fc828910ae09224f213f8f`
- date/author: 2017-10-09 Steve Pfetsch

Message body:
> Bug: 63662821
> Change-Id: I722ed2560efd66e2e61a3054d7db7f6241e8e911
> Keep msm8974 in sync with msm8994, post removal
> Signed-off-by: D. Andrei Măceș <Andrei.Maces@alumni.nd.edu>

Files:
- `M	msm8974/libgralloc/mapper.cpp`

Stat:
```
msm8974/libgralloc/mapper.cpp | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```

### `866a0f553` msm8974: libexternal should depend on libmedia

- full: `866a0f5539288e3a96482a9c23644e87bd771fc4`
- date/author: 2016-04-19 Christopher Wiley

Message body:
> This library's source code includes libmedia headers.
> Bug: 27804373
> Change-Id: I6650333a0f68d3a3667f473a6df7a48fa1b1ffa1
> Test: Compiles.
> Signed-off-by: D. Andrei Măceș <andrei@unlegacy-android.org>

Files:
- `M	msm8974/libexternal/Android.mk`

Stat:
```
msm8974/libexternal/Android.mk | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `58a3553ce` display: msm8974: Use generated kernel headers

- full: `58a3553cec89973954b3324698dae3533d98fc7a`
- date/author: 2018-10-21 Arne Coucheron

Message body:
> Change-Id: Ia1e22dc714f055c966c9ca297523ed33a8c92c8e

Files:
- `M	msm8974/common.mk`
- `M	msm8974/libcopybit/Android.mk`
- `M	msm8974/libexternal/Android.mk`
- `M	msm8974/libgralloc/Android.mk`
- `M	msm8974/libhwcomposer/Android.mk`
- `M	msm8974/liboverlay/Android.mk`
- `M	msm8974/libqdutils/Android.mk`
- `M	msm8974/libqservice/Android.mk`

Stat:
```
msm8974/common.mk                | 12 ------------
 msm8974/libcopybit/Android.mk    |  4 ++--
 msm8974/libexternal/Android.mk   |  4 ++--
 msm8974/libgralloc/Android.mk    |  8 ++++----
 msm8974/libhwcomposer/Android.mk |  4 ++--
 msm8974/liboverlay/Android.mk    |  4 ++--
 msm8974/libqdutils/Android.mk    |  6 +++---
 msm8974/libqservice/Android.mk   |  4 ++--
 8 files changed, 17 insertions(+), 29 deletions(-)
```

### `83ed3dc70` display: msm8974: Add -Wno-error to compile with global -Werror.

- full: `83ed3dc702b86e98dede1d7b59e44454d16049ff`
- date/author: 2018-01-02 Chih-Hung Hsieh

Message body:
> Bug: 66996870
> Test: normal builds.
> Change-Id: Iee4ac5f95a2013c5eeac1c061889a593caf0ec36

Files:
- `M	msm8974/liblight/Android.mk`
- `M	msm8974/libmemtrack/Android.mk`
- `M	msm8974/libqservice/Android.mk`

Stat:
```
msm8974/liblight/Android.mk    | 1 +
 msm8974/libmemtrack/Android.mk | 1 +
 msm8974/libqservice/Android.mk | 1 +
 3 files changed, 3 insertions(+)
```

### `076462ab7` display: inform compilers of deliberate switch fallthrough

- full: `076462ab7b75b95dd85e04b7188450954d3164c5`
- date/author: 2019-09-08 Alessandro Astone

Message body:
> Change-Id: Ibecb6c5d61e09e3d1c999e611eb7d07c5c785ab3

Files:
- `M	msm8084/libhwcomposer/hwc.cpp`
- `M	msm8226/libhwcomposer/hwc.cpp`
- `M	msm8960/libhwcomposer/hwc_mdpcomp.cpp`
- `M	msm8974/libhwcomposer/hwc_mdpcomp.cpp`
- `M	msm8994/libhwcomposer/hwc.cpp`

Stat:
```
msm8084/libhwcomposer/hwc.cpp         | 1 +
 msm8226/libhwcomposer/hwc.cpp         | 1 +
 msm8960/libhwcomposer/hwc_mdpcomp.cpp | 2 ++
 msm8974/libhwcomposer/hwc_mdpcomp.cpp | 2 ++
 msm8994/libhwcomposer/hwc.cpp         | 1 +
 5 files changed, 7 insertions(+)
```

### `9c033ffa6` msm8974: Modify gralloc0 implementation

- full: `9c033ffa65776555e27143f22b7dcd0c0e6acfe8`
- date/author: 2019-05-01 Valerie Hau

Message body:
> Add validateBufferSize and getTransportSize
> Bug: 131089111
> Test: build, boot
> Change-Id: Ib518d095a3421e1b2c1ebbc7c64c641652102f78

Files:
- `M	msm8974/libgralloc/gralloc.cpp`

Stat:
```
msm8974/libgralloc/gralloc.cpp | 2 ++
 1 file changed, 2 insertions(+)
```

### `bdbd7f258` msm8960/8974: hwc: Refactor of allowing virtual displays to HWC

- full: `bdbd7f258e63291dd2170494c266d79ffd2a1d14`
- date/author: 2013-07-01 Amara Venkata Mastan Manoj Kumar

Message body:
>   1. Since SF doesnt invoke blank for virtual display,
>      handle pipe clean up as part of Primary display
>      blank.
>   2. Support virtual display to query display attributes.
> This refactor is done to address Framework reboot issue.
> Change-Id: I266a87228193fd85252a22242b66dd4af5f3033f

Files:
- `M	msm8960/libhwcomposer/hwc.cpp`
- `M	msm8960/libhwcomposer/hwc_utils.cpp`
- `M	msm8960/libhwcomposer/hwc_utils.h`
- `M	msm8974/libhwcomposer/hwc.cpp`
- `M	msm8974/libhwcomposer/hwc_utils.cpp`
- `M	msm8974/libhwcomposer/hwc_utils.h`

Stat:
```
msm8960/libhwcomposer/hwc.cpp       | 11 ++++++-----
 msm8960/libhwcomposer/hwc_utils.cpp |  6 +++---
 msm8960/libhwcomposer/hwc_utils.h   | 17 ++++++++---------
 msm8974/libhwcomposer/hwc.cpp       | 11 ++++++-----
 msm8974/libhwcomposer/hwc_utils.cpp |  6 +++---
 msm8974/libhwcomposer/hwc_utils.h   | 17 +++++++----------
 6 files changed, 33 insertions(+), 35 deletions(-)
```

### `5a34d51fd` msm8960/8974: hwc: Iterate through numDisplays in reset function

- full: `5a34d51fdb7dbc9311e813ef21875bbdba1bef7e`
- date/author: 2020-01-10 Arne Coucheron

Message body:
> A recent CAF addition to hwcomposer_defs.h added new
> display types, and this exposed a bug in our hwcomposer
> which causes a crash in surfaceflinger. Fix this by
> iterating through numDisplays instead of HWC_NUM_DISPLAY_TYPES.
> This aligns with newer CAF platforms.
> Change-Id: Iafb506e6b7b3551c4504386c3ced75fa550a65cb

Files:
- `M	msm8960/libhwcomposer/hwc.cpp`
- `M	msm8974/libhwcomposer/hwc.cpp`

Stat:
```
msm8960/libhwcomposer/hwc.cpp | 2 +-
 msm8974/libhwcomposer/hwc.cpp | 2 +-
 2 files changed, 2 insertions(+), 2 deletions(-)
```

### `841667cbd` msm8960/8974/8084: Include string.h where it is necessary

- full: `841667cbd745e5eb87452b8f4485d72edd9d8e53`
- date/author: 2018-08-19 Artem Borisov

Message body:
> Change-Id: If14f25659b3f898b19fde6c9d920998e80d19660

Files:
- `M	msm8084/libqdutils/mdp_version.cpp`
- `M	msm8960/libcopybit/software_converter.cpp`
- `M	msm8960/libgralloc/ionalloc.cpp`
- `M	msm8960/libqdutils/comptype.h`
- `M	msm8960/libqdutils/mdp_version.cpp`
- `M	msm8974/libcopybit/software_converter.cpp`
- `M	msm8974/libgralloc/ionalloc.cpp`
- `M	msm8974/libqdutils/comptype.h`
- `M	msm8974/libqdutils/mdp_version.cpp`

Stat:
```
msm8084/libqdutils/mdp_version.cpp        | 1 +
 msm8960/libcopybit/software_converter.cpp | 1 +
 msm8960/libgralloc/ionalloc.cpp           | 1 +
 msm8960/libqdutils/comptype.h             | 1 +
 msm8960/libqdutils/mdp_version.cpp        | 1 +
 msm8974/libcopybit/software_converter.cpp | 1 +
 msm8974/libgralloc/ionalloc.cpp           | 1 +
 msm8974/libqdutils/comptype.h             | 1 +
 msm8974/libqdutils/mdp_version.cpp        | 1 +
 9 files changed, 9 insertions(+)
```

### `65a13b512` msm8084: Deprecate usage of cutils/log.h

- full: `65a13b512a0ccd2b1f9cbef0a99cf94761b1becb`
- date/author: 2020-04-30 Elektroschmock

Message body:
> Replace cutils/log.h with log/log.h
> Change-Id: I89d7e65bc8d8dec511e3766a8bb832f90ec9c104

Files:
- `M	msm8084/libcopybit/copybit.cpp`
- `M	msm8084/libcopybit/copybit_c2d.cpp`
- `M	msm8084/libcopybit/software_converter.cpp`
- `M	msm8084/libgralloc/alloc_controller.cpp`
- `M	msm8084/libgralloc/framebuffer.cpp`
- `M	msm8084/libgralloc/gpu.h`
- `M	msm8084/libgralloc/gralloc_priv.h`
- `M	msm8084/libgralloc/ionalloc.cpp`
- `M	msm8084/libgralloc/mapper.cpp`
- `M	msm8084/libhwcomposer/hwc.cpp`
- `M	msm8084/libhwcomposer/hwc_dump_layers.cpp`
- `M	msm8084/libhwcomposer/hwc_qclient.h`
- `M	msm8084/libhwcomposer/hwc_virtual.cpp`
- `M	msm8084/liblight/lights.c`
- `M	msm8084/liboverlay/overlayUtils.h`
- `M	msm8084/libqdutils/cb_swap_rect.h`
- `M	msm8084/libqdutils/idle_invalidator.h`
- `M	msm8084/libqdutils/mdp_version.cpp`
- `M	msm8084/libqdutils/profiler.h`
- `M	msm8084/libqdutils/qdMetaData.cpp`
- `M	msm8084/libqservice/QService.h`

Stat:
```
msm8084/libcopybit/copybit.cpp            | 2 +-
 msm8084/libcopybit/copybit_c2d.cpp        | 2 +-
 msm8084/libcopybit/software_converter.cpp | 2 +-
 msm8084/libgralloc/alloc_controller.cpp   | 2 +-
 msm8084/libgralloc/framebuffer.cpp        | 2 +-
 msm8084/libgralloc/gpu.h                  | 2 +-
 msm8084/libgralloc/gralloc_priv.h         | 2 +-
 msm8084/libgralloc/ionalloc.cpp           | 2 +-
 msm8084/libgralloc/mapper.cpp             | 2 +-
 msm8084/libhwcomposer/hwc.cpp             | 2 +-
 msm8084/libhwcomposer/hwc_dump_layers.cpp | 2 +-
 msm8084/libhwcomposer/hwc_qclient.h       | 2 +-
 msm8084/libhwcomposer/hwc_virtual.cpp     | 2 +-
 msm8084/liblight/lights.c                 | 2 +-
 msm8084/liboverlay/overlayUtils.h         | 2 +-
 msm8084/libqdutils/cb_swap_rect.h         | 2 +-
 msm8084/libqdutils/idle_invalidator.h     | 2 +-
 msm8084/libqdutils/mdp_version.cpp        | 2 +-
 msm8084/libqdutils/profiler.h             | 2 +-
 msm8084/libqdutils/qdMetaData.cpp         | 2 +-
 msm8084/libqservice/QService.h            | 2 +-
 21 files changed, 21 insertions(+), 21 deletions(-)
```

### `7c8b13971` Make hwc_vsync thread realtime

- full: `7c8b13971176bd39766867f44ca1d832b1a39604`
- date/author: 2018-03-28 Erik Wolsheimer

Message body:
> Bug: 68395248
> Change-Id: I4ac93464aa2ccf416577b4067ed658b525089983

Files:
- `M	msm8084/libhwcomposer/hwc_vsync.cpp`

Stat:
```
msm8084/libhwcomposer/hwc_vsync.cpp | 7 +++++--
 1 file changed, 5 insertions(+), 2 deletions(-)
```

### `b7b9f3e90` msm8084: Add display headers lib

- full: `b7b9f3e90089039aee03f7d026f4d30ee57b3486`
- date/author: 2020-11-15 Arne Coucheron

Message body:
> LOCAL_COPY_HEADERS is deprecated. Replace with
> headers lib to avoid build warnings.
> Change-Id: I5512cec25ad8f93cbdf97ab817e608e8628d45ff

Files:
- `M	msm8084/Android.mk`
- `M	msm8084/common.mk`
- `M	msm8084/libcopybit/Android.mk`
- `M	msm8084/libexternal/Android.mk`
- `M	msm8084/libgralloc/Android.mk`
- `M	msm8084/libhwcomposer/Android.mk`
- `M	msm8084/liboverlay/Android.mk`
- `M	msm8084/libqdutils/Android.mk`
- `M	msm8084/libqservice/Android.mk`
- `M	msm8084/libvirtual/Android.mk`

Stat:
```
msm8084/Android.mk               | 13 +++++++++++++
 msm8084/common.mk                | 13 +------------
 msm8084/libcopybit/Android.mk    |  8 +-------
 msm8084/libexternal/Android.mk   |  3 +--
 msm8084/libgralloc/Android.mk    |  9 ++-------
 msm8084/libhwcomposer/Android.mk |  5 +----
 msm8084/liboverlay/Android.mk    |  2 +-
 msm8084/libqdutils/Android.mk    | 10 ++--------
 msm8084/libqservice/Android.mk   |  6 +-----
 msm8084/libvirtual/Android.mk    |  3 +--
 10 files changed, 24 insertions(+), 48 deletions(-)
```

### `818ef1566` msm8084: hwcomposer: fix some build  warnings

- full: `818ef15669802f4e2ccbbd5a8d806f6ef7a12a5e`
- date/author: 2020-04-30 Elektroschmock

Message body:
> warning: sizeof on array function parameter will return
> size of 'char *' instead of 'char []' [-Wsizeof-array-argument]
> Change-Id: I942b71499a47cde7cf8105a07c3e9cb45fe4e76a

Files:
- `M	msm8084/libhwcomposer/hwc_dump_layers.cpp`
- `M	msm8084/libhwcomposer/hwc_dump_layers.h`
- `M	msm8084/libhwcomposer/hwc_mdpcomp.cpp`

Stat:
```
msm8084/libhwcomposer/hwc_dump_layers.cpp | 47 +++++++++++++++----------------
 msm8084/libhwcomposer/hwc_dump_layers.h   |  2 +-
 msm8084/libhwcomposer/hwc_mdpcomp.cpp     |  2 +-
 3 files changed, 25 insertions(+), 26 deletions(-)
```

### `29fb1e50d` msm8974: IQService: Allow more processes to access IPC

- full: `29fb1e50d1f2b7cf2386ab168fcffd23450a4ba8`
- date/author: 2016-09-01 zaclimon

Message body:
> As Android 7.0 has separated mediaserver into different processes,
> one of them, mediacodec, cannot access to the IPC anymore.
> Fix this by allowing more processes to be able to access it.
> Based on msm8994:
> https://android.googlesource.com/platform/hardware/qcom/display/+/android-7.0.0_r1/msm8994/libqservice/IQService.cpp#88
> Change-Id: I23a7b13b810de4654d942ab2dcdcffcbd1faeeeb
> Signed-off-by: D. Andrei Măceș <dmaces@nd.edu>

Files:
- `M	msm8974/libqservice/IQService.cpp`

Stat:
```
msm8974/libqservice/IQService.cpp | 7 +++++--
 1 file changed, 5 insertions(+), 2 deletions(-)
```

### `d05a5b7ae` msm8974: hwc: Set ioprio for vsync thread

- full: `d05a5b7aee0058647ee1103edacc505d1ca4a9ef`
- date/author: 2017-11-30 Steve Kondik

Message body:
>  * We're not doing this automatically anymore.
> Change-Id: I6273ee8db9312948334165445cbb6092e215f293

Files:
- `M	msm8974/libhwcomposer/Android.mk`
- `M	msm8974/libhwcomposer/hwc_vsync.cpp`

Stat:
```
msm8974/libhwcomposer/Android.mk    | 4 +++-
 msm8974/libhwcomposer/hwc_vsync.cpp | 2 ++
 2 files changed, 5 insertions(+), 1 deletion(-)
```

### `34e3c9906` msm8974: libmemtrack: Add open method for msm8974.memtrack

- full: `34e3c99065d4b87ec6c04854598a24014b418a30`
- date/author: 2016-11-04 Ruchi Kandoi

Message body:
> Open method is used to dl-open the HAL for hidl.
> Test: HIDL successfully loads the HAL
> Bug: 31180823
> Change-Id: I1b5f24328488e3194fd6b42a92da33e6e9fca8bb
> Signed-off-by: Ruchi Kandoi <kandoiruchi@google.com>

Files:
- `M	msm8974/libmemtrack/memtrack_msm.c`

Stat:
```
msm8974/libmemtrack/memtrack_msm.c | 35 ++++++++++++++++++++++++++++++++++-
 1 file changed, 34 insertions(+), 1 deletion(-)
```

### `d20166125` hwc: Validate display ID in hwc interfaces

- full: `d20166125e911ab1b23e4695fd4237821a14546e`
- date/author: 2015-10-22 Tom Marshall

Message body:
> Validate the display ID before processing any calls from the
> client.  This is needed to handle only the displays which are
> supported by HWC
> Adapted from commit of the same title in CAF msm8974 tree.
> Original author: Arun Kumar K.R <akumarkr@codeaurora.org>
> Change-Id: Iebeeabf791b5c53e811e1f4bb3d777ab0e4d0f47

Files:
- `M	msm8084/libhwcomposer/hwc.cpp`
- `M	msm8226/libhwcomposer/hwc.cpp`
- `M	msm8960/libhwcomposer/hwc.cpp`
- `M	msm8974/libhwcomposer/hwc.cpp`
- `M	msm8994/libhwcomposer/hwc.cpp`

Stat:
```
msm8084/libhwcomposer/hwc.cpp | 28 ++++++++++++++++++++++++++++
 msm8226/libhwcomposer/hwc.cpp | 28 ++++++++++++++++++++++++++++
 msm8960/libhwcomposer/hwc.cpp | 30 ++++++++++++++++++++++++++++++
 msm8974/libhwcomposer/hwc.cpp | 30 ++++++++++++++++++++++++++++++
 msm8994/libhwcomposer/hwc.cpp | 32 ++++++++++++++++++++++++++++++++
 5 files changed, 148 insertions(+)
```

### `4ec59d971` msm8974: Don't use gnu-oldstyle field designators

- full: `4ec59d971a8847432fb0265fbbec5ba160b9ce53`
- date/author: 2016-09-25 Elektroschmock

Message body:
> Improves code portability
> Change-Id: If02067767812c43bc819e5918da0019bee271c5a

Files:
- `M	msm8974/libcopybit/copybit.cpp`
- `M	msm8974/libcopybit/copybit_c2d.cpp`
- `M	msm8974/libgralloc/gralloc.cpp`
- `M	msm8974/libhwcomposer/hwc.cpp`
- `M	msm8974/libmemtrack/memtrack_msm.c`

Stat:
```
msm8974/libcopybit/copybit.cpp     | 20 +++++++--------
 msm8974/libcopybit/copybit_c2d.cpp | 20 +++++++--------
 msm8974/libgralloc/gralloc.cpp     | 52 +++++++++++++++++++-------------------
 msm8974/libhwcomposer/hwc.cpp      | 22 ++++++++--------
 msm8974/libmemtrack/memtrack_msm.c | 20 +++++++--------
 5 files changed, 67 insertions(+), 67 deletions(-)
```

### `2591a3e3c` msm8974: Deprecate usage of cutils/log.h

- full: `2591a3e3cd77fcdec50fc897410a8df2df81b8f1`
- date/author: 2020-04-30 Elektroschmock

Message body:
> Replace cutils/log.h with log/log.h
> Change-Id: I89d7e65bc8d8dec511e3766a8bb832f90ec9c104

Files:
- `M	msm8974/libcopybit/copybit.cpp`
- `M	msm8974/libcopybit/copybit_c2d.cpp`
- `M	msm8974/libcopybit/software_converter.cpp`
- `M	msm8974/libgralloc/alloc_controller.cpp`
- `M	msm8974/libgralloc/framebuffer.cpp`
- `M	msm8974/libgralloc/gpu.h`
- `M	msm8974/libgralloc/gralloc_priv.h`
- `M	msm8974/libgralloc/ionalloc.cpp`
- `M	msm8974/libgralloc/mapper.cpp`
- `M	msm8974/libhwcomposer/hwc.cpp`
- `M	msm8974/libhwcomposer/hwc_qclient.h`
- `M	msm8974/liblight/lights.c`
- `M	msm8974/liboverlay/overlayUtils.h`
- `M	msm8974/libqdutils/idle_invalidator.h`
- `M	msm8974/libqdutils/mdp_version.cpp`
- `M	msm8974/libqdutils/profiler.h`
- `M	msm8974/libqdutils/qdMetaData.cpp`
- `M	msm8974/libqservice/QService.h`

Stat:
```
msm8974/libcopybit/copybit.cpp            | 2 +-
 msm8974/libcopybit/copybit_c2d.cpp        | 2 +-
 msm8974/libcopybit/software_converter.cpp | 2 +-
 msm8974/libgralloc/alloc_controller.cpp   | 2 +-
 msm8974/libgralloc/framebuffer.cpp        | 2 +-
 msm8974/libgralloc/gpu.h                  | 2 +-
 msm8974/libgralloc/gralloc_priv.h         | 2 +-
 msm8974/libgralloc/ionalloc.cpp           | 2 +-
 msm8974/libgralloc/mapper.cpp             | 2 +-
 msm8974/libhwcomposer/hwc.cpp             | 2 +-
 msm8974/libhwcomposer/hwc_qclient.h       | 2 +-
 msm8974/liblight/lights.c                 | 2 +-
 msm8974/liboverlay/overlayUtils.h         | 2 +-
 msm8974/libqdutils/idle_invalidator.h     | 2 +-
 msm8974/libqdutils/mdp_version.cpp        | 2 +-
 msm8974/libqdutils/profiler.h             | 2 +-
 msm8974/libqdutils/qdMetaData.cpp         | 2 +-
 msm8974/libqservice/QService.h            | 2 +-
 18 files changed, 18 insertions(+), 18 deletions(-)
```

### `55cdc8e73` msm8974: libmemtrack: Fix compilation warnings

- full: `55cdc8e73e7938579bbb7f7ed03d1a50ae2adb4a`
- date/author: 2022-02-27 z3DD3r

Files:
- `M	msm8974/libmemtrack/memtrack_msm.c`

Stat:
```
msm8974/libmemtrack/memtrack_msm.c | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```

### `06e4589b5` msm8974: Add display headers lib

- full: `06e4589b5f7bbd8304784c7e1b2419319f74178e`
- date/author: 2020-11-15 Arne Coucheron

Message body:
> LOCAL_COPY_HEADERS is deprecated. Replace with
> headers lib to avoid build warnings.
> Change-Id: I764fd3f37f9a43a921a76c3775664de39594f721

Files:
- `M	msm8974/Android.mk`
- `M	msm8974/common.mk`
- `M	msm8974/libcopybit/Android.mk`
- `M	msm8974/libexternal/Android.mk`
- `M	msm8974/libgralloc/Android.mk`
- `M	msm8974/libhwcomposer/Android.mk`
- `M	msm8974/liboverlay/Android.mk`
- `M	msm8974/libqdutils/Android.mk`
- `M	msm8974/libqservice/Android.mk`

Stat:
```
msm8974/Android.mk               | 14 ++++++++++++++
 msm8974/common.mk                | 11 +----------
 msm8974/libcopybit/Android.mk    |  8 +-------
 msm8974/libexternal/Android.mk   |  3 +--
 msm8974/libgralloc/Android.mk    |  8 ++------
 msm8974/libhwcomposer/Android.mk |  3 +--
 msm8974/liboverlay/Android.mk    |  3 +--
 msm8974/libqdutils/Android.mk    |  8 ++------
 msm8974/libqservice/Android.mk   |  6 +-----
 9 files changed, 24 insertions(+), 40 deletions(-)
```

### `a7cf3dab9` msm8974: Move everything to vendor

- full: `a7cf3dab9881e40550617febd03a68ace43cfa5f`
- date/author: 2022-04-11 z3DD3r

Files:
- `M	msm8974/libexternal/Android.mk`
- `M	msm8974/libgralloc/Android.mk`
- `M	msm8974/liboverlay/Android.mk`
- `M	msm8974/libqdutils/Android.mk`
- `M	msm8974/libqservice/Android.mk`

Stat:
```
msm8974/libexternal/Android.mk | 2 +-
 msm8974/libgralloc/Android.mk  | 1 +
 msm8974/liboverlay/Android.mk  | 2 +-
 msm8974/libqdutils/Android.mk  | 3 ++-
 msm8974/libqservice/Android.mk | 2 +-
 5 files changed, 6 insertions(+), 4 deletions(-)
```

### `e1dff6bfb` msm8974: libexternal: Fix compilation error

- full: `e1dff6bfbaec5f9e3359fec09ecf16434d31103f`
- date/author: 2022-11-19 z3DD3r

Message body:
> IAudioPolicyService converted to AIDL. Reference:
> https://github.com/LineageOS/android_frameworks_av/commit/0a4904a12ded2c89e2cae4a7dc46730726cf9abd

Files:
- `M	msm8974/libexternal/external.cpp`

Stat:
```
msm8974/libexternal/external.cpp | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `61afe404b` Revert "msm8974: hwc: Set ioprio for vsync thread"

- full: `61afe404bdccca5e0a8dee2a98953ada85a5c7f6`
- date/author: 2022-11-19 z3DD3r

Message body:
> This reverts commit d05a5b7aee0058647ee1103edacc505d1ca4a9ef.

Files:
- `M	msm8974/libhwcomposer/Android.mk`
- `M	msm8974/libhwcomposer/hwc_vsync.cpp`

Stat:
```
msm8974/libhwcomposer/Android.mk    | 4 +---
 msm8974/libhwcomposer/hwc_vsync.cpp | 2 --
 2 files changed, 1 insertion(+), 5 deletions(-)
```

## hardware/qcom/media

### `99fb95c27` media: Use generated kernel headers

- full: `99fb95c279f470e9eef6394dafe1f3a5a5666514`
- date/author: 2018-10-03 razorloves

Message body:
> Change-Id: I8d7184523c5e24a43f38efb8192c50186462991f

Files:
- `M	msm8974/libc2dcolorconvert/Android.mk`
- `M	msm8974/mm-video-legacy/vidc/vdec.mk`
- `M	msm8974/mm-video-legacy/vidc/venc.mk`
- `M	msm8974/mm-video-v4l2/vidc/vdec.mk`
- `M	msm8974/mm-video-v4l2/vidc/venc.mk`

Stat:
```
msm8974/libc2dcolorconvert/Android.mk | 2 ++
 msm8974/mm-video-legacy/vidc/vdec.mk  | 6 ++++++
 msm8974/mm-video-legacy/vidc/venc.mk  | 6 ++++++
 msm8974/mm-video-v4l2/vidc/vdec.mk    | 8 ++++++++
 msm8974/mm-video-v4l2/vidc/venc.mk    | 2 ++
 5 files changed, 24 insertions(+)
```

### `81fecb903` Revert "msm8974: remove from top level makefile"

- full: `81fecb903db5db17171697919f53a9f2a07aeb47`
- date/author: 2017-08-27 Chirayu Desai

Message body:
> This reverts commit 9e8b76d.
> Change-Id: Ic7416b9c5e93466baeafa02da539b903731e9971

Files:
- `M	Android.mk`

Stat:
```
Android.mk | 6 +++---
 1 file changed, 3 insertions(+), 3 deletions(-)
```

### `b06dbd5ee` mm-video: venc: Correct a typo in variable name

- full: `b06dbd5ee247bf9f605018c489f00a8264b58c97`
- date/author: 2013-10-21 Deepak Verma

Message body:
> A kernel variable was to be defined as unsigned long but
> it is mistakenly defined as unsigned only, the space is
> missing after long. This bug is silent because unsigned
> is also a valid data type by itself.
> Corresponding to kernel fix, similar correction is done
> in userspace code.
> Change-Id: Ie58f275149dc9c85553f75e02594113b1a03ddcf
> CRs-fixed: 556771

Files:
- `M	msm8974/mm-video-legacy/vidc/venc/inc/video_encoder_device_copper.h`
- `M	msm8974/mm-video-legacy/vidc/venc/src/video_encoder_device.cpp`
- `M	msm8974/mm-video-legacy/vidc/venc/src/video_encoder_device_copper.cpp`
- `M	msm8974/mm-video-v4l2/vidc/venc/inc/video_encoder_device_v4l2.h`
- `M	msm8974/mm-video-v4l2/vidc/venc/src/video_encoder_device.cpp`
- `M	msm8974/mm-video-v4l2/vidc/venc/src/video_encoder_device_v4l2.cpp`

Stat:
```
.../vidc/venc/inc/video_encoder_device_copper.h              |  2 +-
 .../mm-video-legacy/vidc/venc/src/video_encoder_device.cpp   |  8 ++++----
 .../vidc/venc/src/video_encoder_device_copper.cpp            | 12 ++++++------
 .../mm-video-v4l2/vidc/venc/inc/video_encoder_device_v4l2.h  |  2 +-
 msm8974/mm-video-v4l2/vidc/venc/src/video_encoder_device.cpp |  8 ++++----
 .../vidc/venc/src/video_encoder_device_v4l2.cpp              |  6 +++---
 6 files changed, 19 insertions(+), 19 deletions(-)
```

### `60488c3d3` media: vdec: Include nativebase headers

- full: `60488c3d36e39b3b2b37ffbb30cc7bcc7aa09663`
- date/author: 2017-11-01 Rashed Abdel-Tawab

Message body:
> Change-Id: I7e6c52617f351b98d9107e54f12d360506c815c6

Files:
- `M	msm8974/mm-video-legacy/vidc/vdec.mk`

Stat:
```
msm8974/mm-video-legacy/vidc/vdec.mk | 2 ++
 1 file changed, 2 insertions(+)
```

### `76b0c8cd2` media: drop byte typedef

- full: `76b0c8cd21c16d203ce1d7a5783ee21baa6d5c30`
- date/author: 2019-09-08 Alessandro Astone

Message body:
>  * C++17 defines std::byte, making references to 'byte' ambiguous
>  * Replace instances of 'byte' by 'uint8'
> Change-Id: I0efc6bfcbe0e6710ae943941f5a3e1b2a8ac48b8

Files:
- `M	msm8974/mm-video-v4l2/vidc/vdec/inc/mp4_utils.h`

Stat:
```
msm8974/mm-video-v4l2/vidc/vdec/inc/mp4_utils.h | 3 +--
 1 file changed, 1 insertion(+), 2 deletions(-)
```

### `35e6621c8` media: inform compilers of deliberate switch fallthrough

- full: `35e6621c860816699a14cdc39211d05575fc7012`
- date/author: 2020-02-06 Elektroschmock

Message body:
> Change-Id: Ia90cde42b056c8af615b03768450912f297600b4

Files:
- `M	msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_msm8974.cpp`

Stat:
```
msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_msm8974.cpp | 1 +
 1 file changed, 1 insertion(+)
```

### `2ff3e348a` media: Fix build warnings

- full: `2ff3e348ae46b5bfea3a7e733ea1820c520dcc57`
- date/author: 2020-09-22 Elektroschmock

Message body:
> Change-Id: Ic0038c4109cd2070bed4c9b8da811707df9073a0

Files:
- `M	msm8974/mm-video-v4l2/vidc/venc/src/video_encoder_device.cpp`
- `M	msm8974/mm-video-v4l2/vidc/venc/src/video_encoder_device_v4l2.cpp`

Stat:
```
msm8974/mm-video-v4l2/vidc/venc/src/video_encoder_device.cpp      | 2 +-
 msm8974/mm-video-v4l2/vidc/venc/src/video_encoder_device_v4l2.cpp | 4 ++--
 2 files changed, 3 insertions(+), 3 deletions(-)
```

### `f1c2ddbf8` Fix build error

- full: `f1c2ddbf8c6f88d591e9f7a96bf70f753bc5e641`
- date/author: 2018-08-09 Lalit Kansara

Message body:
> Use the "base" enum type when comparing against an extended enum value.
> Change-Id: I5e7e17ad5712242a3342038426925902869c7ea9

Files:
- `M	msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_msm8974.cpp`

Stat:
```
msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_msm8974.cpp | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `0e5e45eb3` msm8974: media: Include display headers

- full: `0e5e45eb343cd503f4d72b3b79c17f887d42ddd4`
- date/author: 2020-11-15 Arne Coucheron

Message body:
> Change-Id: Ic32a979a608bad3831bc0a2c64942f80c5028b01

Files:
- `M	msm8974/libc2dcolorconvert/Android.mk`
- `M	msm8974/mm-video-v4l2/vidc/vdec.mk`
- `M	msm8974/mm-video-v4l2/vidc/venc.mk`

Stat:
```
msm8974/libc2dcolorconvert/Android.mk | 5 +----
 msm8974/mm-video-v4l2/vidc/vdec.mk    | 6 +++---
 msm8974/mm-video-v4l2/vidc/venc.mk    | 5 +++--
 3 files changed, 7 insertions(+), 9 deletions(-)
```

### `b37dc126c` msm8974: mm-video-v4l2: vdec: Remove DivxDrm Decrypt support

- full: `b37dc126c3716a36cb87d895137751c44b1533ad`
- date/author: 2015-04-29 Abdulla Anam

Message body:
> Removing the divx drmDecrypt logic as it appears obsolete causing
> playback errors for clear Divx contents too
> Change-Id: I35e7b2b500f876a2379cbb5be10e272fa39954de

Files:
- `M	msm8974/mm-video-v4l2/Android.mk`
- `D	msm8974/mm-video-v4l2/DivxDrmDecrypt/Android.mk`
- `D	msm8974/mm-video-v4l2/DivxDrmDecrypt/inc/DivXDrmDecrypt.h`
- `D	msm8974/mm-video-v4l2/DivxDrmDecrypt/src/DivXDrmDecrypt.cpp`
- `M	msm8974/mm-video-v4l2/vidc/vdec.mk`
- `M	msm8974/mm-video-v4l2/vidc/vdec/inc/omx_vdec.h`
- `M	msm8974/mm-video-v4l2/vidc/vdec/inc/omx_vdec_hevc.h`
- `M	msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_hevc.cpp`
- `M	msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_hevc_swvdec.cpp`
- `M	msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_msm8974.cpp`

Stat:
```
msm8974/mm-video-v4l2/Android.mk                   |   1 -
 msm8974/mm-video-v4l2/DivxDrmDecrypt/Android.mk    |  28 ------
 .../DivxDrmDecrypt/inc/DivXDrmDecrypt.h            |  49 ----------
 .../DivxDrmDecrypt/src/DivXDrmDecrypt.cpp          | 105 ---------------------
 msm8974/mm-video-v4l2/vidc/vdec.mk                 |   4 -
 msm8974/mm-video-v4l2/vidc/vdec/inc/omx_vdec.h     |  10 --
 .../mm-video-v4l2/vidc/vdec/inc/omx_vdec_hevc.h    |  10 --
 .../mm-video-v4l2/vidc/vdec/src/omx_vdec_hevc.cpp  |  54 -----------
 .../vidc/vdec/src/omx_vdec_hevc_swvdec.cpp         |  41 --------
 .../vidc/vdec/src/omx_vdec_msm8974.cpp             |  54 -----------
 10 files changed, 356 deletions(-)
```

### `a34298a69` msm8974: media: Add media headers lib

- full: `a34298a69fba20ee986fff1e41282fe5dbc9dba8`
- date/author: 2020-11-15 Arne Coucheron

Message body:
> LOCAL_COPY_HEADERS is deprecated. Replace with
> headers lib to avoid build warnings.
> Change-Id: I1daccddf36fc900578360372c6937e3e1a40f6ff

Files:
- `M	msm8974/libstagefrighthw/Android.mk`
- `M	msm8974/mm-core/Android.mk`

Stat:
```
msm8974/libstagefrighthw/Android.mk |  6 +-----
 msm8974/mm-core/Android.mk          | 38 +++++--------------------------------
 2 files changed, 6 insertions(+), 38 deletions(-)
```

### `4c1c087bb` msm8974: Fix build warning

- full: `4c1c087bbaa21349d3fc2686dc7849455f9e3b8e`
- date/author: 2020-11-29 Elektroschmock

Message body:
> warning: format specifies type 'int' but the argument has type 'unsigned long' [-Wformat]
> Change-Id: I6b33ffea1135d8a43c5a7c27aa283e4063a2a4b0

Files:
- `M	msm8974/mm-video-v4l2/vidc/venc/src/video_encoder_device_v4l2.cpp`

Stat:
```
msm8974/mm-video-v4l2/vidc/venc/src/video_encoder_device_v4l2.cpp | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `8f2abf187` msm8974: Fix compiler warnings

- full: `8f2abf1879e48068b86d57d8d67d799623a7157a`
- date/author: 2022-02-27 z3DD3r

Message body:
> warning: format specifies type 'int' but the argument has type 'struct ion_handle *' [-Wformat]

Files:
- `M	msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_msm8974.cpp`

Stat:
```
msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_msm8974.cpp | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```

### `a80a1fb19` mm-video-legacy: venc: update allocation-size check for meta-buffer

- full: `a80a1fb19f80c113fdb4d4a2f691c627b7b1fcd0`
- date/author: 2016-09-11 Praveen Chavan

Message body:
> Metadata buffer |MetadataBufferType|buffer_handle_t| size can be
> 8 or 16 bytes on 32-bit or 64-bit respectively. Update the check
> which always assumes 32-bit size.
> bug: 22487196
> Based on:
> https://android.googlesource.com/platform/hardware/qcom/media/+/7d6e61888e010bbe79878827a3a593699e9a2595
> Change-Id: Idaa134fae99e310e389b2dc2c64b7411dcae6253

Files:
- `M	msm8974/mm-video-legacy/vidc/venc/src/omx_video_base.cpp`

Stat:
```
msm8974/mm-video-legacy/vidc/venc/src/omx_video_base.cpp | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `1a810c54d` mm-video: venc: Use correct flag for buffer index selection

- full: `1a810c54db88feda460f76f5dad16d7e01ee0c0e`
- date/author: 2014-09-30 Leena Winterrowd

Message body:
> meta_mode_enable reflects whether the component is using meta
> buffers or the input mem pointer. Use this flag (instead of
> mUseProxyColorFormat) when computing the buffer index to ensure a
> valid buffer index.
> Change-Id: I616a6cb797683c21bbe7a228b410827fbd9ebb76

Files:
- `M	msm8974/mm-video-legacy/vidc/venc/src/omx_video_base.cpp`

Stat:
```
msm8974/mm-video-legacy/vidc/venc/src/omx_video_base.cpp | 6 +++---
 1 file changed, 3 insertions(+), 3 deletions(-)
```

### `56165d284` mm-video: venc: update color format in port-def

- full: `56165d2848a37460b28c741d294e7a304d23371a`
- date/author: 2014-12-16 Praveen Chavan

Message body:
> After the client negotiates color-format via input-port-format,
> update the same color-format in input-port-def for consistency.
> b/ 18740250
> Change-Id: I2f92824571cb40dbc1b0b3c9ab88e29d8cd3b6cb

Files:
- `M	msm8974/mm-video-legacy/vidc/venc/src/omx_video_encoder.cpp`

Stat:
```
msm8974/mm-video-legacy/vidc/venc/src/omx_video_encoder.cpp | 1 +
 1 file changed, 1 insertion(+)
```

### `a7438742c` mm-video: vidc: Remove hardcoding of BufCountActual

- full: `a7438742c2139e6c67ba6171945b1764a67abf76`
- date/author: 2013-07-23 Deva Ramasubramanian

Message body:
> When metabuffer mode is set, we're harcoding the nBufCountActual to 4.
> In most cases we get away with it, except in cases where nBufCountMin
> happens to be higher.  This triggers quite a few sanity-check conditions
> in the component and driver fail.  Hence to avoid this situation, just
> reset nBufCountActual to nBufCountMin.
> Change-Id: I4d296574667640bb678bbc4c5cf8b84922ffb6c0

Files:
- `M	msm8974/mm-video-legacy/vidc/venc/src/omx_video_encoder.cpp`

Stat:
```
msm8974/mm-video-legacy/vidc/venc/src/omx_video_encoder.cpp | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `bb191439f` mm-video-legacy: venc: update metadata-type used for HAL1 based  recording

- full: `bb191439ffa08a659978c999aab1df16a0883923`
- date/author: 2016-04-19 Praveen Chavan

Message body:
>  recording
> Update metadata buffer type from kMetadataBufferTypeCameraSource to
> kMetadataBufferTypeNativeHandleSource as the latter is used by
> camera-HALv1 that resides in a separate process.
> Surface recording uses a different metadata as compared to
> legacy camera metadata (HAL1).Cast the gralloc-meta to
> appropriate struct to extract the handle
> Since buffer-size is not known conclusively at the allocation
> time of meta-handles, allow the least size to be allocated.
> But check the buffer size before accessing in ETB
> Bug: 26268807
> Change-Id: I2cb40889517b4d740763bbde09e2fa4646b919e1

Files:
- `M	msm8974/libstagefrighthw/Android.mk`
- `M	msm8974/libstagefrighthw/QComOMXMetadata.h`
- `M	msm8974/mm-video-legacy/vidc/venc.mk`
- `M	msm8974/mm-video-legacy/vidc/venc/inc/omx_video_base.h`
- `M	msm8974/mm-video-legacy/vidc/venc/src/omx_video_base.cpp`

Stat:
```
msm8974/libstagefrighthw/Android.mk                |  4 ++
 msm8974/libstagefrighthw/QComOMXMetadata.h         | 11 ++++
 msm8974/mm-video-legacy/vidc/venc.mk               |  3 +
 .../mm-video-legacy/vidc/venc/inc/omx_video_base.h | 11 +++-
 .../vidc/venc/src/omx_video_base.cpp               | 66 +++++++++++++++-------
 5 files changed, 73 insertions(+), 22 deletions(-)
```

### `0ba3e0d46` libstagefrighthw: Remove padding in encoder_nativehandle_buffer_type

- full: `0ba3e0d46c4a75c782f9cbacae90242b926e7451`
- date/author: 2016-06-09 Surajit Podder

Message body:
> Padding is no longer needed as native handle is directly passed without
> involving shared memory in framework, and the handle pointer size will
> not cause invalid access while passing handle in a 64 bit process.
> Change-Id: I184542e7deb816ac2cb97e39a16c5e4fe83c1eb6

Files:
- `M	msm8974/libstagefrighthw/QComOMXMetadata.h`

Stat:
```
msm8974/libstagefrighthw/QComOMXMetadata.h | 5 +----
 1 file changed, 1 insertion(+), 4 deletions(-)
```

### `8d090f218` Fix duplicated OMX.qcom.audio.decoder.aac entry

- full: `8d090f21824e33457fc87f88af1f7cd38b7a8567`
- date/author: 2015-12-04 Keith Mok

Message body:
> There are duplcated aac audio decoder entry in the OMX table.
> This fixes:
> E OMXMaster: A component of name 'OMX.qcom.audio.decoder.aac' already exists, ignoring this one.
> Change-Id: I6a6cab63c8bec54528c862c05b22dbb4dace6330

Files:
- `M	msm8974/mm-core/src/8084/qc_registry_table.c`
- `M	msm8974/mm-core/src/8084/qc_registry_table_android.c`
- `M	msm8974/mm-core/src/8226/qc_registry_table.c`
- `M	msm8974/mm-core/src/8226/qc_registry_table_android.c`
- `M	msm8974/mm-core/src/8610/qc_registry_table.c`
- `M	msm8974/mm-core/src/8610/qc_registry_table_android.c`
- `M	msm8974/mm-core/src/8960/qc_registry_table_android.c`
- `M	msm8974/mm-core/src/8974/qc_registry_table.c`
- `M	msm8974/mm-core/src/8974/qc_registry_table_android.c`
- `M	msm8974/mm-core/src/msm8952/registry_table.c`
- `M	msm8974/mm-core/src/msm8952/registry_table_android.c`
- `M	msm8974/mm-core/src/msm8992/registry_table.c`
- `M	msm8974/mm-core/src/msm8992/registry_table_android.c`
- `M	msm8974/mm-core/src/msm8994/registry_table.c`
- `M	msm8974/mm-core/src/msm8994/registry_table_android.c`
- `M	msm8974/mm-core/src/plutonium/registry_table.c`
- `M	msm8974/mm-core/src/plutonium/registry_table_android.c`
- `M	msm8996/mm-core/src/8952/registry_table.c`
- `M	msm8996/mm-core/src/8952/registry_table_android.c`
- `M	msm8996/mm-core/src/titanium/registry_table.c`
- `M	msm8996/mm-core/src/titanium/registry_table_android.c`

Stat:
```
msm8974/mm-core/src/8084/qc_registry_table.c           | 16 ----------------
 msm8974/mm-core/src/8084/qc_registry_table_android.c   | 16 ----------------
 msm8974/mm-core/src/8226/qc_registry_table.c           | 13 -------------
 msm8974/mm-core/src/8226/qc_registry_table_android.c   | 13 -------------
 msm8974/mm-core/src/8610/qc_registry_table.c           | 13 -------------
 msm8974/mm-core/src/8610/qc_registry_table_android.c   | 13 -------------
 msm8974/mm-core/src/8960/qc_registry_table_android.c   | 16 ----------------
 msm8974/mm-core/src/8974/qc_registry_table.c           | 13 -------------
 msm8974/mm-core/src/8974/qc_registry_table_android.c   | 13 -------------
 msm8974/mm-core/src/msm8952/registry_table.c           | 13 -------------
 msm8974/mm-core/src/msm8952/registry_table_android.c   | 13 -------------
 msm8974/mm-core/src/msm8992/registry_table.c           | 16 ----------------
 msm8974/mm-core/src/msm8992/registry_table_android.c   | 16 ----------------
 msm8974/mm-core/src/msm8994/registry_table.c           | 16 ----------------
 msm8974/mm-core/src/msm8994/registry_table_android.c   | 16 ----------------
 msm8974/mm-core/src/plutonium/registry_table.c         | 16 ----------------
 msm8974/mm-core/src/plutonium/registry_table_android.c | 16 ----------------
 msm8996/mm-core/src/8952/registry_table.c              | 13 -------------
 msm8996/mm-core/src/8952/registry_table_android.c      | 13 -------------
 msm8996/mm-core/src/titanium/registry_table.c          | 13 -------------
 msm8996/mm-core/src/titanium/registry_table_android.c  | 13 -------------
 21 files changed, 300 deletions(-)
```

### `bdbf39af9` msm8974: Silence log spam

- full: `bdbf39af9f518bc14137de6990272f09dc40b173`
- date/author: 2022-05-23 z3DD3r

Files:
- `M	msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_hevc.cpp`
- `M	msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_hevc_swvdec.cpp`
- `M	msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_msm8974.cpp`
- `M	msm8974/mm-video-v4l2/vidc/venc/src/omx_video_encoder.cpp`

Stat:
```
msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_hevc.cpp        | 2 +-
 msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_hevc_swvdec.cpp | 2 +-
 msm8974/mm-video-v4l2/vidc/vdec/src/omx_vdec_msm8974.cpp     | 2 +-
 msm8974/mm-video-v4l2/vidc/venc/src/omx_video_encoder.cpp    | 2 +-
 4 files changed, 4 insertions(+), 4 deletions(-)
```

### `075f70c24` msm8974: Move everything to vendor

- full: `075f70c24c10173a861bd84cdd08926783f6680b`
- date/author: 2022-05-23 z3DD3r

Files:
- `M	msm8974/libc2dcolorconvert/Android.mk`
- `M	msm8974/libstagefrighthw/Android.mk`
- `M	msm8974/mm-core/Android.mk`
- `M	msm8974/mm-core/omxcore/Android.mk`
- `M	msm8974/mm-video-legacy/DivxDrmDecrypt/Android.mk`
- `M	msm8974/mm-video-legacy/vidc/vdec.mk`
- `M	msm8974/mm-video-legacy/vidc/venc.mk`
- `M	msm8974/mm-video-v4l2/vidc/vdec.mk`
- `M	msm8974/mm-video-v4l2/vidc/venc.mk`

Stat:
```
msm8974/libc2dcolorconvert/Android.mk             | 2 ++
 msm8974/libstagefrighthw/Android.mk               | 1 +
 msm8974/mm-core/Android.mk                        | 4 ++++
 msm8974/mm-core/omxcore/Android.mk                | 4 ++++
 msm8974/mm-video-legacy/DivxDrmDecrypt/Android.mk | 1 +
 msm8974/mm-video-legacy/vidc/vdec.mk              | 3 +++
 msm8974/mm-video-legacy/vidc/venc.mk              | 3 +++
 msm8974/mm-video-v4l2/vidc/vdec.mk                | 4 ++++
 msm8974/mm-video-v4l2/vidc/venc.mk                | 1 +
 9 files changed, 23 insertions(+)
```

## packages/inputmethods/LatinIME

### `b2b474fe97` LatinIME: Fix to English dictionary can be added after deleting

- full: `b2b474fe9713bbdd08c54a90e8cbe381b34ed1e7`
- date/author: 2015-06-25 wangjing

Message body:
> English dictionary item is deleted from Database when enter AOSP
> settings at the second time.
> Add a judgement to avoid English dictionary item to be deleted.
> Change-Id: I5a69d583db5585ae4dcc9a888bb66c9bf98fe82f
> CRs-Fixed: 857148
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `M	java/src/com/android/inputmethod/dictionarypack/DictionaryProvider.java`

Stat:
```
.../src/com/android/inputmethod/dictionarypack/DictionaryProvider.java | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
```

### `08c35abb29` Latin IME bug with deleted text will reappear after screen orientation changes

- full: `08c35abb292e370a5228478be29432959e33ff16`
- date/author: 2018-03-06 suyan yang

Message body:
> The deleted text should not appear after screen orientation changes.
> When change screen orientation, if the text in editText doesn't contain typedWord, reset mWordCompser.
> The cases are as follows:
> 1. Enter a word that is not in the dictionary to a editText, and enter space
> 2. Select this word and delete it through the pop-up window
> 3. Change the screen orientation
> Bug: 74163611
> Change-Id: I25b2937921851c7dffbcc66216fea52e8c404824
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `M	java/src/com/android/inputmethod/latin/inputlogic/InputLogic.java`

Stat:
```
.../com/android/inputmethod/latin/inputlogic/InputLogic.java | 12 ++++++++++++
 1 file changed, 12 insertions(+)
```

### `639222efe3` Fix NPE in KeyboardTheme

- full: `639222efe3631713832c65e864eb1a6a5fe171a6`
- date/author: 2020-06-09 Pranav Vashi

Message body:
> Log:
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): Can't create keyboard: [alphabet en_GB:qwerty 480x301 text actionUnspecified]
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): java.lang.NullPointerException: Attempt to read from field 'java.lang.String com.android.inputmethod.keyboard.KeyboardTheme.mThemeName' on a null object reference
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.KeyboardTheme.getKeyboardThemeName(KeyboardTheme.java:123)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseCaseCondition(KeyboardBuilder.java:653)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseCase(KeyboardBuilder.java:626)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseSwitchInternal(KeyboardBuilder.java:607)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseSwitchKeyboardContent(KeyboardBuilder.java:590)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseKeyboardContent(KeyboardBuilder.java:317)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseMerge(KeyboardBuilder.java:576)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseIncludeInternal(KeyboardBuilder.java:557)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseIncludeKeyboardContent(KeyboardBuilder.java:513)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseKeyboardContent(KeyboardBuilder.java:315)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseMerge(KeyboardBuilder.java:576)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseIncludeInternal(KeyboardBuilder.java:557)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseIncludeKeyboardContent(KeyboardBuilder.java:513)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseKeyboardContent(KeyboardBuilder.java:315)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.parseKeyboard(KeyboardBuilder.java:229)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.internal.KeyboardBuilder.load(KeyboardBuilder.java:172)
> 06-08 17:33:02.758 E/KeyboardLayoutSet(5936): 	at com.android.inputmethod.keyboard.KeyboardLayoutSet.getKeyboard(KeyboardLayoutSet.java:227)

Files:
- `M	java/src/com/android/inputmethod/keyboard/KeyboardTheme.java`

Stat:
```
java/src/com/android/inputmethod/keyboard/KeyboardTheme.java | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `0cb55d9090` LatinIME: Add libjni_latinimegoogle for swype

- full: `0cb55d9090af569783b37dcb0c272ac7dd35ef59`
- date/author: 2021-07-20 Pranav Vashi

Message body:
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `M	java/Android.bp`
- `A	java/assets/lib/libjni_latinimegoogle.so`
- `A	java/assets/lib64/libjni_latinimegoogle.so`

Stat:
```
java/Android.bp                            |  23 +++++++++++++++++++++++
 java/assets/lib/libjni_latinimegoogle.so   | Bin 0 -> 943652 bytes
 java/assets/lib64/libjni_latinimegoogle.so | Bin 0 -> 1112352 bytes
 3 files changed, 23 insertions(+)
```

### `b9c591b4aa` Add 5th number row to keyboard.

- full: `b9c591b4aaeaa352c91ba7b445f0727a85b78f63`
- date/author: 2015-06-17 Shaun Eaton

Message body:
> Credit: Shaftamle on XDA
> http://forum.xda-developers.com/showthread.php?t=2387785
> Please get permission from Shaftamle if you would like to CP this and add to
> you rom, that's all he asks.
> Change-Id: I41becaabe9e465cdf32cc6ac377298c281cbf39e
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `A	java/res/xml-sw600dp/rowkeys_qwerty0.xml`
- `A	java/res/xml-sw600dp/rowkeys_qwerty0_left5.xml`
- `A	java/res/xml-sw600dp/rowkeys_qwerty0_right5.xml`
- `M	java/res/xml-sw600dp/rows_qwerty.xml`
- `M	java/res/xml-sw600dp/rows_symbols.xml`
- `M	java/res/xml-sw600dp/rows_symbols_shift.xml`
- `A	java/res/xml/rowkeys_qwerty0.xml`
- `A	java/res/xml/rowkeys_qwerty0_left5.xml`
- `A	java/res/xml/rowkeys_qwerty0_right5.xml`
- `M	java/res/xml/rowkeys_qwerty1.xml`
- `A	java/res/xml/rowkeys_symbols0.xml`
- `M	java/res/xml/rowkeys_symbols1.xml`
- `M	java/res/xml/rows_qwerty.xml`
- `M	java/res/xml/rows_symbols.xml`
- `M	java/res/xml/rows_symbols_shift.xml`

Stat:
```
java/res/xml-sw600dp/rowkeys_qwerty0.xml        |   6 +
 java/res/xml-sw600dp/rowkeys_qwerty0_left5.xml  |   9 ++
 java/res/xml-sw600dp/rowkeys_qwerty0_right5.xml |   9 ++
 java/res/xml-sw600dp/rows_qwerty.xml            | 144 +++++++-----------------
 java/res/xml-sw600dp/rows_symbols.xml           |  93 ++++-----------
 java/res/xml-sw600dp/rows_symbols_shift.xml     |  95 ++++------------
 java/res/xml/rowkeys_qwerty0.xml                |   6 +
 java/res/xml/rowkeys_qwerty0_left5.xml          |   9 ++
 java/res/xml/rowkeys_qwerty0_right5.xml         |   9 ++
 java/res/xml/rowkeys_qwerty1.xml                |  55 ++++++++-
 java/res/xml/rowkeys_symbols0.xml               |  14 +++
 java/res/xml/rowkeys_symbols1.xml               |  73 ++----------
 java/res/xml/rows_qwerty.xml                    |   6 +
 java/res/xml/rows_symbols.xml                   |  81 ++++---------
 java/res/xml/rows_symbols_shift.xml             |  81 ++++---------
 15 files changed, 253 insertions(+), 437 deletions(-)
```

### `3fdab90f9d` Fixing layouts and adding 5th row to QWERTZ.

- full: `3fdab90f9d558cddc8a9256f72c1ca7b3bcb75d6`
- date/author: 2015-06-22 Shaun Eaton

Message body:
> - Also edit all languages for use qwerty row 0
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `A	java/res/xml-sw600dp/rowkeys_qwertz0.xml`
- `A	java/res/xml-sw600dp/rowkeys_qwertz0_left5.xml`
- `A	java/res/xml-sw600dp/rowkeys_qwertz0_right5.xml`
- `M	java/res/xml-sw600dp/rows_arabic.xml`
- `M	java/res/xml-sw600dp/rows_armenian_phonetic.xml`
- `M	java/res/xml-sw600dp/rows_azerty.xml`
- `M	java/res/xml-sw600dp/rows_bengali.xml`
- `M	java/res/xml-sw600dp/rows_bulgarian.xml`
- `M	java/res/xml-sw600dp/rows_bulgarian_bds.xml`
- `M	java/res/xml-sw600dp/rows_colemak.xml`
- `M	java/res/xml-sw600dp/rows_dvorak.xml`
- `M	java/res/xml-sw600dp/rows_east_slavic.xml`
- `M	java/res/xml-sw600dp/rows_farsi.xml`
- `M	java/res/xml-sw600dp/rows_georgian.xml`
- `M	java/res/xml-sw600dp/rows_greek.xml`
- `M	java/res/xml-sw600dp/rows_hebrew.xml`
- `M	java/res/xml-sw600dp/rows_hindi.xml`
- `M	java/res/xml-sw600dp/rows_hindi_compact.xml`
- `M	java/res/xml-sw600dp/rows_kannada.xml`
- `M	java/res/xml-sw600dp/rows_khmer.xml`
- `M	java/res/xml-sw600dp/rows_lao.xml`
- `M	java/res/xml-sw600dp/rows_malayalam.xml`
- `M	java/res/xml-sw600dp/rows_marathi.xml`
- `M	java/res/xml-sw600dp/rows_mongolian.xml`
- `M	java/res/xml-sw600dp/rows_nepali_romanized.xml`
- `M	java/res/xml-sw600dp/rows_nepali_traditional.xml`
- `M	java/res/xml-sw600dp/rows_nordic.xml`
- `M	java/res/xml-sw600dp/rows_qwertz.xml`
- `M	java/res/xml-sw600dp/rows_sinhala.xml`
- `M	java/res/xml-sw600dp/rows_south_slavic.xml`
- `M	java/res/xml-sw600dp/rows_spanish.xml`
- `M	java/res/xml-sw600dp/rows_swiss.xml`
- `M	java/res/xml-sw600dp/rows_symbols.xml`
- `M	java/res/xml-sw600dp/rows_symbols_shift.xml`
- `M	java/res/xml-sw600dp/rows_tamil.xml`
- `M	java/res/xml-sw600dp/rows_telugu.xml`
- `M	java/res/xml-sw600dp/rows_thai.xml`
- `M	java/res/xml/rowkeys_armenian_phonetic1.xml`
- `M	java/res/xml/rowkeys_azerty1.xml`
- `M	java/res/xml/rowkeys_bulgarian1.xml`
- `M	java/res/xml/rowkeys_bulgarian_bds1.xml`
- `M	java/res/xml/rowkeys_colemak1.xml`
- `M	java/res/xml/rowkeys_dvorak1.xml`
- `M	java/res/xml/rowkeys_east_slavic1.xml`
- `M	java/res/xml/rowkeys_georgian1.xml`
- `M	java/res/xml/rowkeys_greek1.xml`
- `M	java/res/xml/rowkeys_hebrew1.xml`
- `M	java/res/xml/rowkeys_hindi1.xml`
- `M	java/res/xml/rowkeys_hindi_compact1.xml`
- `M	java/res/xml/rowkeys_kannada1.xml`
- `M	java/res/xml/rowkeys_khmer1.xml`
- `M	java/res/xml/rowkeys_lao1.xml`
- `M	java/res/xml/rowkeys_malayalam1.xml`
- `M	java/res/xml/rowkeys_marathi1.xml`
- `M	java/res/xml/rowkeys_mongolian1.xml`
- `M	java/res/xml/rowkeys_nepali_romanized1.xml`
- `M	java/res/xml/rowkeys_nepali_traditional1.xml`
- `A	java/res/xml/rowkeys_qwertz0.xml`
- `A	java/res/xml/rowkeys_qwertz0_left5.xml`
- `A	java/res/xml/rowkeys_qwertz0_right5.xml`
- `M	java/res/xml/rowkeys_qwertz1.xml`
- `M	java/res/xml/rowkeys_sinhala1.xml`
- `M	java/res/xml/rowkeys_south_slavic1.xml`
- `M	java/res/xml/rowkeys_symbols1.xml`
- `M	java/res/xml/rowkeys_tamil1.xml`
- `M	java/res/xml/rowkeys_telugu1.xml`
- `M	java/res/xml/rowkeys_thai1.xml`
- `M	java/res/xml/rows_arabic.xml`
- `M	java/res/xml/rows_armenian_phonetic.xml`
- `M	java/res/xml/rows_azerty.xml`
- `M	java/res/xml/rows_bengali.xml`
- `M	java/res/xml/rows_bulgarian.xml`
- `M	java/res/xml/rows_bulgarian_bds.xml`
- `M	java/res/xml/rows_colemak.xml`
- `M	java/res/xml/rows_dvorak.xml`
- `M	java/res/xml/rows_east_slavic.xml`
- `M	java/res/xml/rows_farsi.xml`
- `M	java/res/xml/rows_georgian.xml`
- `M	java/res/xml/rows_greek.xml`
- `M	java/res/xml/rows_hebrew.xml`
- ... 21 more

Stat:
```
 java/res/xml/rows_georgian.xml                   |   6 ++
 java/res/xml/rows_greek.xml                      |   6 ++
 java/res/xml/rows_hebrew.xml                     |   6 ++
 java/res/xml/rows_hindi.xml                      |   6 ++
 java/res/xml/rows_hindi_compact.xml              |   6 ++
 java/res/xml/rows_kannada.xml                    |   6 ++
 java/res/xml/rows_khmer.xml                      |   6 ++
 java/res/xml/rows_lao.xml                        |   6 ++
 java/res/xml/rows_malayalam.xml                  |   6 ++
 java/res/xml/rows_marathi.xml                    |   6 ++
 java/res/xml/rows_mongolian.xml                  |   6 ++
 java/res/xml/rows_nepali_romanized.xml           |   6 ++
 java/res/xml/rows_nepali_traditional.xml         |   6 ++
 java/res/xml/rows_nordic.xml                     |   6 ++
 java/res/xml/rows_qwertz.xml                     |   6 ++
 java/res/xml/rows_sinhala.xml                    |   6 ++
 java/res/xml/rows_south_slavic.xml               |   6 ++
 java/res/xml/rows_spanish.xml                    |   6 ++
 java/res/xml/rows_swiss.xml                      |   6 ++
 java/res/xml/rows_symbols.xml                    |  83 +++++++++++++++----
 java/res/xml/rows_symbols_shift.xml              |  83 +++++++++++++++----
 java/res/xml/rows_tamil.xml                      |   6 ++
 java/res/xml/rows_telugu.xml                     |   6 ++
 java/res/xml/rows_thai.xml                       |   6 ++
 101 files changed, 1358 insertions(+), 622 deletions(-)
```

### `7140d454b4` Update rows_east_slavic.xml

- full: `7140d454b433f3988473eb715d92adf00c6f5dab`
- date/author: 2019-04-04 azg

Message body:
> Fix number row keys width for east slavic layout
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `M	java/res/xml/rows_east_slavic.xml`

Stat:
```
java/res/xml/rows_east_slavic.xml | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `2ce296a897` LatinIME: Default to Material You theme

- full: `2ce296a897b5134e67d0b23d74bf3321a4316d7d`
- date/author: 2022-06-12 Pranav Vashi

Message body:
> Signed-off-by: Pranav Vashi <neobuddy89@gmail.com>

Files:
- `M	java/src/com/android/inputmethod/keyboard/KeyboardTheme.java`

Stat:
```
java/src/com/android/inputmethod/keyboard/KeyboardTheme.java | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

## packages/modules/adb

### `c00ecb55` Initial commit

- full: `c00ecb55c1b9370cf458065e91e34d94c92b5195`
- date/author: 2022-04-22 Khalvat-M

Files:
- `A	README.md`

Stat:
```
README.md | 1 +
 1 file changed, 1 insertion(+)
```

### `62547ea7` import sources

- full: `62547ea7872737965a993319b2acf5c9ff2bd783`
- date/author: 2022-04-22 Khalvat-M

Files:
- `A	.clang-format`
- `A	Android.bp`
- `A	MODULE_LICENSE_APACHE2`
- `A	NOTICE`
- `A	OVERVIEW.TXT`
- `A	OWNERS`
- `A	PREUPLOAD.cfg`
- `M	README.md`
- `A	SERVICES.TXT`
- `A	SOCKET-ACTIVATION.txt`
- `A	SYNC.TXT`
- `A	TEST_MAPPING`
- `A	adb.bash`
- `A	adb.cpp`
- `A	adb.h`
- `A	adb_auth.h`
- `A	adb_integration_test_adb.xml`
- `A	adb_integration_test_device.xml`
- `A	adb_io.cpp`
- `A	adb_io.h`
- `A	adb_io_test.cpp`
- `A	adb_listeners.cpp`
- `A	adb_listeners.h`
- `A	adb_listeners_test.cpp`
- `A	adb_mdns.cpp`
- `A	adb_mdns.h`
- `A	adb_test.xml`
- `A	adb_trace.cpp`
- `A	adb_trace.h`
- `A	adb_unique_fd.cpp`
- `A	adb_unique_fd.h`
- `A	adb_utils.cpp`
- `A	adb_utils.h`
- `A	adb_utils_test.cpp`
- `A	adb_wifi.h`
- `A	aidl/android/adbroot/IADBRootService.aidl`
- `A	apex/Android.bp`
- `A	apex/adbd.rc`
- `A	apex/apex_manifest.json`
- `A	apex/com.android.adbd.avbpubkey`
- `A	apex/com.android.adbd.pem`
- `A	apex/com.android.adbd.pk8`
- `A	apex/com.android.adbd.x509.pem`
- `A	apex/test_apex_manifest.json`
- `A	benchmark_device.py`
- `A	bugreport_test.cpp`
- `A	client/adb_client.cpp`
- `A	client/adb_client.h`
- `A	client/adb_install.cpp`
- `A	client/adb_install.h`
- `A	client/adb_wifi.cpp`
- `A	client/auth.cpp`
- `A	client/bugreport.cpp`
- `A	client/bugreport.h`
- `A	client/commandline.cpp`
- `A	client/commandline.h`
- `A	client/console.cpp`
- `A	client/fastdeploy.cpp`
- `A	client/fastdeploy.h`
- `A	client/fastdeploycallbacks.cpp`
- `A	client/fastdeploycallbacks.h`
- `A	client/file_sync_client.cpp`
- `A	client/file_sync_client.h`
- `A	client/incremental.cpp`
- `A	client/incremental.h`
- `A	client/incremental_server.cpp`
- `A	client/incremental_server.h`
- `A	client/incremental_utils.cpp`
- `A	client/incremental_utils.h`
- `A	client/line_printer.cpp`
- `A	client/line_printer.h`
- `A	client/main.cpp`
- `A	client/mdns_utils.cpp`
- `A	client/mdns_utils.h`
- `A	client/mdns_utils_test.cpp`
- `A	client/mdnsresponder_client.cpp`
- `A	client/openscreen/mdns_service_info.cpp`
- `A	client/openscreen/mdns_service_info.h`
- `A	client/openscreen/mdns_service_watcher.cpp`
- `A	client/openscreen/mdns_service_watcher.h`
- ... 200 more

Stat:
```
 sysdeps_win32_test.cpp                             |  170 ++
 test_adb.py                                        |  812 +++++
 test_device.py                                     | 1786 +++++++++++
 tls/Android.bp                                     |   81 +
 tls/adb_ca_list.cpp                                |  136 +
 tls/include/adb/tls/adb_ca_list.h                  |   47 +
 tls/include/adb/tls/tls_connection.h               |  126 +
 tls/tests/Android.bp                               |   51 +
 tls/tests/adb_ca_list_test.cpp                     |  163 +
 tls/tests/tls_connection_test.cpp                  |  608 ++++
 tls/tls_connection.cpp                             |  394 +++
 tools/Android.bp                                   |   68 +
 tools/adb_usbreset.cpp                             |  188 ++
 tools/check_ms_os_desc.cpp                         |  264 ++
 trace.sh                                           |   17 +
 transfer_id.h                                      |   73 +
 transport.cpp                                      | 1567 ++++++++++
 transport.h                                        |  497 ++++
 transport_benchmark.cpp                            |  194 ++
 transport_fd.cpp                                   |  241 ++
 transport_test.cpp                                 |  187 ++
 types.cpp                                          |  204 ++
 types.h                                            |  358 +++
 types_test.cpp                                     |  136 +
 280 files changed, 56945 insertions(+), 1 deletion(-)
```

### `614f92cf` adb: Bring back support for legacy FunctionFS

- full: `614f92cfc4355173ddc9d401a3d7722bc405a113`
- date/author: 2021-10-07 Arne Coucheron

Message body:
> Signed-off-by: Kyle Harrison <khwebmail@gmail.com>
> Change-Id: Ibaaf031c167d66e1f08957763b5353d71134b4e0

Files:
- `M	Android.bp`
- `M	daemon/usb.cpp`
- `A	daemon/usb_dummy.cpp`
- `A	daemon/usb_legacy.cpp`
- `A	daemon/usb_legacy.h`
- `M	transport.cpp`
- `M	transport.h`
- `A	transport_legacy.cpp`

Stat:
```
Android.bp            |   9 +-
 daemon/usb.cpp        |  26 +++-
 daemon/usb_dummy.cpp  |  42 +++++++
 daemon/usb_legacy.cpp | 327 ++++++++++++++++++++++++++++++++++++++++++++++++++
 daemon/usb_legacy.h   |  68 +++++++++++
 transport.cpp         |   2 +
 transport.h           |   8 +-
 transport_legacy.cpp  | 212 ++++++++++++++++++++++++++++++++
 8 files changed, 688 insertions(+), 6 deletions(-)
```

## packages/apps/Nfc

### `faec2076` NFC: Restore legacy NXP stack

- full: `faec20769052b5d142fbc64a9b01739fc20b392d`
- date/author: 2017-04-10 Adrian DC

Message body:
> Author: Adrian DC <radian.dc@gmail.com>
> Date:   Mon Apr 10 01:24:43 2017 +0200
>     Revert "Merge "NFC: Remove obsolete nxp code.""
>     This reverts commit 4a1fae62e709d64612884fcda8e001fefb2d4e26, reversing
>     changes made to aa96d0701b980dbc795cdde6a7e8232eb2f3d0d4.
>     Change-Id: I167c606b1b8654f556e6891917da5bc67e30c6db
> Author: Bruno Martins <bgcngm@gmail.com>
> Date:   Thu Oct 15 18:03:45 2015 +0100
>     Revert "Stop building NXP stack."
>     This reverts commit 988c3fff5470a1de3a880bd07fa438cc47e283c8.
>     Change-Id: I787ea2b8a2c6977cefb1ad72952b8a1ed7a52660
> Author: Adrian DC <radian.dc@gmail.com>
> Date:   Mon Apr 10 01:24:43 2017 +0200
>     Nfc: NXP: Forward port for AOSP P
>     "packages/apps/Nfc: Set LOCAL_SDK_VERSION where possible."
>     Change-Id: I8a7bd3f592340d553ac94a9d3285fe2952485a24
> Change-Id: I240fc333cbcd9c727e0dcfec28523b7124eaf85f

Files:
- `M	Android.bp`
- `A	nxp/Android.mk`
- `A	nxp/jni/Android.mk`
- `A	nxp/jni/com_android_nfc.cpp`
- `A	nxp/jni/com_android_nfc.h`
- `A	nxp/jni/com_android_nfc_NativeLlcpConnectionlessSocket.cpp`
- `A	nxp/jni/com_android_nfc_NativeLlcpServiceSocket.cpp`
- `A	nxp/jni/com_android_nfc_NativeLlcpSocket.cpp`
- `A	nxp/jni/com_android_nfc_NativeNfcManager.cpp`
- `A	nxp/jni/com_android_nfc_NativeNfcTag.cpp`
- `A	nxp/jni/com_android_nfc_NativeP2pDevice.cpp`
- `A	nxp/jni/com_android_nfc_list.cpp`
- `A	nxp/jni/com_android_nfc_list.h`
- `A	nxp/src/com/android/nfc/dhimpl/NativeLlcpConnectionlessSocket.java`
- `A	nxp/src/com/android/nfc/dhimpl/NativeLlcpServiceSocket.java`
- `A	nxp/src/com/android/nfc/dhimpl/NativeLlcpSocket.java`
- `A	nxp/src/com/android/nfc/dhimpl/NativeNfcManager.java`
- `A	nxp/src/com/android/nfc/dhimpl/NativeNfcTag.java`
- `A	nxp/src/com/android/nfc/dhimpl/NativeP2pDevice.java`

Stat:
```
Android.bp                                         |   16 +
 nxp/Android.mk                                     |    3 +
 nxp/jni/Android.mk                                 |   35 +
 nxp/jni/com_android_nfc.cpp                        |  515 +++++
 nxp/jni/com_android_nfc.h                          |  274 +++
 ..._android_nfc_NativeLlcpConnectionlessSocket.cpp |  254 ++
 .../com_android_nfc_NativeLlcpServiceSocket.cpp    |  231 ++
 nxp/jni/com_android_nfc_NativeLlcpSocket.cpp       |  468 ++++
 nxp/jni/com_android_nfc_NativeNfcManager.cpp       | 2446 ++++++++++++++++++++
 nxp/jni/com_android_nfc_NativeNfcTag.cpp           | 1243 ++++++++++
 nxp/jni/com_android_nfc_NativeP2pDevice.cpp        |  492 ++++
 nxp/jni/com_android_nfc_list.cpp                   |  213 ++
 nxp/jni/com_android_nfc_list.h                     |   49 +
 .../nfc/dhimpl/NativeLlcpConnectionlessSocket.java |   78 +
 .../nfc/dhimpl/NativeLlcpServiceSocket.java        |   53 +
 .../com/android/nfc/dhimpl/NativeLlcpSocket.java   |   99 +
 .../com/android/nfc/dhimpl/NativeNfcManager.java   |  413 ++++
 nxp/src/com/android/nfc/dhimpl/NativeNfcTag.java   |  821 +++++++
 .../com/android/nfc/dhimpl/NativeP2pDevice.java    |   83 +
 19 files changed, 7786 insertions(+)
```

### `89d55857` nxp: jni: Forward-port the stack sources

- full: `89d55857d15a551cf9bc35aca4051e2c096028f7`
- date/author: 2017-04-05 Adrian DC

Message body:
> Author: Adrian DC <radian.dc@gmail.com>
> Date:   Wed Apr 5 18:10:54 2017 +0200
>     Nfc: Include android-support-v4 for the NXP stack
>      * Introduced for the regular package compilation in
>         "Use FileProvider rather than sharing raw file URI"
>         I28befb70743ae84825b4459d1433e8982b0a74ac
>     Change-Id: Ibbfe6e5b6c9657ab7c04bd02982528fb2f941192
>     [yodevil] move to androidx
> Author: Hiroki Yamamoto <hiroki.a.yamamoto@sony.com>
> Date:   Wed Apr 12 17:53:28 2017 +0900
>     nxp: liblog: replace android/log.h to log/log.h
>     To access main logging macros
>     Test: compile
>     Change-Id: I349928d348c87409ddcd90c8073e2517119553f2
>     Signed-off-by: Adrian DC <radian.dc@gmail.com>
> Change-Id: Id13ad5203bdc5c4f186d9e3ca4c45aacb4c78b5e

Files:
- `M	Android.bp`
- `M	nxp/jni/com_android_nfc.h`
- `M	nxp/jni/com_android_nfc_list.cpp`

Stat:
```
Android.bp                       | 1 +
 nxp/jni/com_android_nfc.h        | 2 +-
 nxp/jni/com_android_nfc_list.cpp | 2 +-
 3 files changed, 3 insertions(+), 2 deletions(-)
```

### `0827e98a` nxp: NativeNfcManager: Implement missing inherited abstract methods

- full: `0827e98a905fff8d17679813286511dd832dec0e`
- date/author: 2017-11-02 Bruno Martins

Message body:
>  * Report doGetNciVersion as default NCI_VERSION_1_0
>  * Implement inactive doEnableDtaMode, doDisableDtaMode,
>     and doSetScreenState native functions
> Change-Id: Idf3892205ebe2bdefc01f781bbbc3e666f3febc3

Files:
- `M	nxp/jni/com_android_nfc_NativeNfcManager.cpp`
- `M	nxp/src/com/android/nfc/dhimpl/NativeNfcManager.java`

Stat:
```
nxp/jni/com_android_nfc_NativeNfcManager.cpp       | 35 ++++++++++++++++++----
 .../com/android/nfc/dhimpl/NativeNfcManager.java   | 30 ++++++++++++++++---
 2 files changed, 56 insertions(+), 9 deletions(-)
```

### `37cc663f` nxp: jni: use proper nativehelper headers

- full: `37cc663f6aa4e5c57f1e31d38c3abba0f6665900`
- date/author: 2017-07-18 Steven Moreland

Message body:
> libnativehelper exports headers under nativehelper. These were
> available before incorrectly as global headers in order to give
> access to jni.h.
> Test: modules using packages/apps/Nfc find headers
> Bug: 63762847
> Change-Id: I1561141005347905c3015b9c74b322a9ceea11c1
> From-Change-Id: I494e04ba7112d41f18a4b9dba9495e5f9810be22

Files:
- `M	nxp/jni/com_android_nfc.cpp`
- `M	nxp/jni/com_android_nfc.h`
- `M	nxp/jni/com_android_nfc_NativeLlcpServiceSocket.cpp`
- `M	nxp/jni/com_android_nfc_NativeNfcManager.cpp`
- `M	nxp/jni/com_android_nfc_NativeNfcTag.cpp`
- `M	nxp/jni/com_android_nfc_NativeP2pDevice.cpp`

Stat:
```
nxp/jni/com_android_nfc.cpp                         | 2 +-
 nxp/jni/com_android_nfc.h                           | 4 ++--
 nxp/jni/com_android_nfc_NativeLlcpServiceSocket.cpp | 2 +-
 nxp/jni/com_android_nfc_NativeNfcManager.cpp        | 2 +-
 nxp/jni/com_android_nfc_NativeNfcTag.cpp            | 4 ++--
 nxp/jni/com_android_nfc_NativeP2pDevice.cpp         | 2 +-
 6 files changed, 8 insertions(+), 8 deletions(-)
```

### `5be443f4` nxp: jni: Remove unused variables and functions

- full: `5be443f4677cc86e77e1c14eeb8984febc98bee2`
- date/author: 2018-03-10 Adrian DC

Message body:
>  * nxp/jni/com_android_nfc_NativeLlcpSocket.cpp:
>     28:13: error: unused function 'nfc_jni_disconnect_callback'
>  * nxp/jni/com_android_nfc_NativeLlcpConnectionlessSocket.cpp:
>     61:20: error: unused variable 'ts'
>     123:20: error: unused variable 'ts'
>  * nxp/jni/com_android_nfc_NativeLlcpServiceSocket.cpp:
>     74:20: error: unused variable 'ts'
>  * nxp/jni/com_android_nfc_NativeLlcpSocket.cpp:
>     115:20: error: unused variable 'ts'
>     169:20: error: unused variable 'ts'
>     251:20: error: unused variable 'ts'
>     312:20: error: unused variable 'ts'
>  * nxp/jni/com_android_nfc_NativeNfcManager.cpp:
>     135:13: error: unused variable 'InputBuffer'
>     134:13: error: unused variable 'OutputBuffer'
>     237:10: error: unused variable 'value'
>     298:20: error: unused variable 'ts'
>     303:64: error: unused variable 'SmartMX_detected'
>     306:12: error: unused variable 'firmware_status'
>     303:45: error: unused variable 'SmartMX_index'

Files:
- `M	nxp/jni/com_android_nfc_NativeLlcpConnectionlessSocket.cpp`
- `M	nxp/jni/com_android_nfc_NativeLlcpServiceSocket.cpp`
- `M	nxp/jni/com_android_nfc_NativeLlcpSocket.cpp`
- `M	nxp/jni/com_android_nfc_NativeNfcManager.cpp`
- `M	nxp/jni/com_android_nfc_NativeNfcTag.cpp`
- `M	nxp/jni/com_android_nfc_NativeP2pDevice.cpp`

Stat:
```
..._android_nfc_NativeLlcpConnectionlessSocket.cpp |  2 -
 .../com_android_nfc_NativeLlcpServiceSocket.cpp    |  1 -
 nxp/jni/com_android_nfc_NativeLlcpSocket.cpp       | 20 ----------
 nxp/jni/com_android_nfc_NativeNfcManager.cpp       | 44 +++-------------------
 nxp/jni/com_android_nfc_NativeNfcTag.cpp           | 18 +--------
 nxp/jni/com_android_nfc_NativeP2pDevice.cpp        | 17 ---------
 6 files changed, 7 insertions(+), 95 deletions(-)
```

### `0f041c13` nxp: jni: Implement AOSP P abstract methods

- full: `0f041c13215968c26394ad2551d7b29837452649`
- date/author: 2018-08-11 Adrian DC

Message body:
>  * Implement inative doFactoryReset and doShutdown
>  * Update NativeNfcTag.end(boolean)
>  * Add NativeNfcTag.stopPresenceChecking
> Change-Id: I545a7d8446e6c8c10254abd8fa22111f7ea7ac2f

Files:
- `M	nxp/jni/com_android_nfc_NativeNfcManager.cpp`
- `M	nxp/src/com/android/nfc/dhimpl/NativeNfcManager.java`
- `M	nxp/src/com/android/nfc/dhimpl/NativeNfcTag.java`

Stat:
```
nxp/jni/com_android_nfc_NativeNfcManager.cpp         | 14 +++++++++++++-
 nxp/src/com/android/nfc/dhimpl/NativeNfcManager.java | 14 ++++++++++++++
 nxp/src/com/android/nfc/dhimpl/NativeNfcTag.java     | 17 ++++++++++++++---
 3 files changed, 41 insertions(+), 4 deletions(-)
```

### `f7803674` nxp: Q api updates

- full: `f7803674eaced2be189e78c0d7803656a933b269`
- date/author: 2019-09-15 Alessandro Astone

Message body:
>  * [AdrianDC] Add @Override flag to getAidTableSize
> Change-Id: I663316a3a6239e3a06a985c645c97cbf8374a943

Files:
- `M	nxp/src/com/android/nfc/dhimpl/NativeNfcManager.java`

Stat:
```
nxp/src/com/android/nfc/dhimpl/NativeNfcManager.java | 20 ++++++++++++++++----
 1 file changed, 16 insertions(+), 4 deletions(-)
```

### `0f93232f` nxp: Add support for Android 11 API changes

- full: `0f93232f46c4a7eaddb3f0b59d2910f66a994460`
- date/author: 2020-12-29 Adrian DC

Message body:
>  * Match the new NfcNci sources list
>  * Create 'getNfaStorageDir()' to match the old behaviour
> Change-Id: Ia145af729bbcde2021c3d71f8d8032fec7dcc20f
> Signed-off-by: Adrian DC <radian.dc@gmail.com>

Files:
- `M	Android.bp`
- `M	nxp/src/com/android/nfc/dhimpl/NativeNfcManager.java`

Stat:
```
Android.bp                                           | 1 +
 nxp/src/com/android/nfc/dhimpl/NativeNfcManager.java | 5 +++++
 2 files changed, 6 insertions(+)
```

### `4579929a` nxp: Add support for Android 12 API changes

- full: `4579929a42b70e270cd10bc6d94a68fedb250a27`
- date/author: 2021-10-17 TARKZiM

Message body:
> * Also implement JNI methods.
> * Removed incompatible log printing.
> Change-Id: I4733da3c2da823e6cddf083737bdadcea4b911a2

Files:
- `M	nxp/jni/com_android_nfc_NativeNfcManager.cpp`
- `M	nxp/jni/com_android_nfc_NativeNfcTag.cpp`
- `M	nxp/src/com/android/nfc/dhimpl/NativeNfcManager.java`

Stat:
```
nxp/jni/com_android_nfc_NativeNfcManager.cpp         | 14 +++++++++++++-
 nxp/jni/com_android_nfc_NativeNfcTag.cpp             |  1 -
 nxp/src/com/android/nfc/dhimpl/NativeNfcManager.java | 14 +++++++++++++-
 3 files changed, 26 insertions(+), 3 deletions(-)
```

## system/bpf

### `c65ad51` Initial commit

- full: `c65ad517a5323962a1a9b1c00951dd88ca6e3704`
- date/author: 2022-04-19 Khalvat-M

Files:
- `A	README.md`

Stat:
```
README.md | 1 +
 1 file changed, 1 insertion(+)
```

### `1168cde` mimimal initial android-12.1.0_r4

- full: `1168cdeec572e60f51d69bd75763d0ec8073b646`
- date/author: 2022-04-19 Khalvat-M

Files:
- `A	.clang-format`
- `A	Android.bp`
- `A	NOTICE`
- `A	OWNERS`
- `A	PREUPLOAD.cfg`
- `A	bpfloader/Android.bp`
- `A	bpfloader/BpfLoader.cpp`
- `A	bpfloader/bpfloader.rc`
- `A	libbpf_android/Android.bp`
- `A	libbpf_android/BpfLoadTest.cpp`
- `A	libbpf_android/BpfMapTest.cpp`
- `A	libbpf_android/BpfUtils.cpp`
- `A	libbpf_android/Loader.cpp`
- `A	libbpf_android/TEST_MAPPING`
- `A	libbpf_android/include/bpf/BpfMap.h`
- `A	libbpf_android/include/bpf/BpfUtils.h`
- `A	libbpf_android/include/libbpf_android.h`
- `A	progs/Android.bp`
- `A	progs/include/bpf_helpers.h`
- `A	progs/include/bpf_map_def.h`
- `A	progs/include/bpf_timeinstate.h`

Stat:
```
.clang-format                           |   1 +
 Android.bp                              |  37 ++
 NOTICE                                  | 202 ++++++++
 OWNERS                                  |   5 +
 PREUPLOAD.cfg                           |   5 +
 bpfloader/Android.bp                    |  60 +++
 bpfloader/BpfLoader.cpp                 | 135 +++++
 bpfloader/bpfloader.rc                  |  59 +++
 libbpf_android/Android.bp               | 126 +++++
 libbpf_android/BpfLoadTest.cpp          |  91 ++++
 libbpf_android/BpfMapTest.cpp           | 244 +++++++++
 libbpf_android/BpfUtils.cpp             | 114 +++++
 libbpf_android/Loader.cpp               | 854 ++++++++++++++++++++++++++++++++
 libbpf_android/TEST_MAPPING             |   7 +
 libbpf_android/include/bpf/BpfMap.h     | 260 ++++++++++
 libbpf_android/include/bpf/BpfUtils.h   |  83 ++++
 libbpf_android/include/libbpf_android.h |  47 ++
 progs/Android.bp                        |  28 ++
 progs/include/bpf_helpers.h             | 201 ++++++++
 progs/include/bpf_map_def.h             | 177 +++++++
 progs/include/bpf_timeinstate.h         |  74 +++
 21 files changed, 2810 insertions(+)
```

### `8a936bb` Ignore bpf errors for < 4.9 kernels

- full: `8a936bb877b9b2295ca71164db40fe493251197f`
- date/author: 2021-07-10 SagarMakhar

Message body:
> Change-Id: I037e4745d5bde12e6edd35203d3d3604ef1ec4c2
> Signed-off-by: SagarMakhar <sagarmakhar@gmail.com>
> Signed-off-by: rajkale99 <kaleraj.rk@gmail.com>

Files:
- `M	bpfloader/BpfLoader.cpp`

Stat:
```
bpfloader/BpfLoader.cpp | 27 ++++++++++++++++-----------
 1 file changed, 16 insertions(+), 11 deletions(-)
```

## system/core

### `b2e4ef672a` Camera: Add feature extensions

- full: `b2e4ef672a6fb0a7db72ec1a4ae072c30f439515`
- date/author: 2015-06-24 Sauhard Pande

Message body:
> This change includes below commits:
>     Camera bringup changes system-core
>     Change-Id: I1cf98641eca9096bd27645e07ea802646ea1fb96
>     system/core: Fix for HAL compilation issues while integrating HAL 1.0
>     Change-Id: Iead9c1ade279b64c5cbdf4d2de1a8b695939c52a
>     Camera: Add enum to specify the frame type
>     Added enum to specify the frame type of either fd/data buffer
>     CRs-fixed: 654901
>     Change-Id: I1c0b1a2c6a1425cdb6650cdfc20ca65835a1b81f
> Change-Id: I654a40661e6e101da2a06986abeceb20639cccd9

Files:
- `M	libsystem/include/system/camera.h`

Stat:
```
libsystem/include/system/camera.h | 53 ++++++++++++++++++++++++++++++++++++++-
 1 file changed, 52 insertions(+), 1 deletion(-)
```

## system/netd

### `e3c9266d` Ignore netd errors for < 4.9 kernels

- full: `e3c9266d2c149f02704268c3a5a0fe1f78b5ae3b`
- date/author: 2021-10-05 SagarMakhar

Message body:
> Change-Id: I5f1296bf6e677dda05eceb6a480d7d669ef556b6
> Signed-off-by: SagarMakhar <sagarmakhar@gmail.com>

Files:
- `M	server/Controllers.cpp`

Stat:
```
server/Controllers.cpp | 5 ++++-
 1 file changed, 4 insertions(+), 1 deletion(-)
```

### `ae1f1bfc` netd: Allow devices to force-add directly-connected routes

- full: `ae1f1bfcfa0091e8783fb0457164be5bd76668de`
- date/author: 2018-09-01 Lukas0610

Message body:
> Most sane devices have directly-connected routes properly
> added by ConnectivityService, but a number of Samsung RIL
> libraries seem to be doing "special" things, the end result
> of which is IPv4 mobile data is non-functional due to lack
> of a default route.
> Affected devices have a log entry similar to the below:
>   Error adding route 0.0.0.0/0 -> xxx.xxx.xxx.xxx rmnet0 to table 1002: Network is unreachable
> This reverts, with guards, commit 92e8f96e43320efd5183d7452fb90883fd96415e.
> Change-Id: I6a653d19c1c72c136e78d8d841e87d3c166698ea

Files:
- `M	server/Android.bp`
- `M	server/RouteController.cpp`
- `M	server/RouteController.h`

Stat:
```
server/Android.bp          |  5 ++++-
 server/RouteController.cpp | 24 ++++++++++++++++++++++++
 server/RouteController.h   |  3 +++
 3 files changed, 31 insertions(+), 1 deletion(-)
```

## system/sepolicy

### `7be737429` Initial commit

- full: `7be7374290fc2e40c058e1e9611eae740c1d89ed`
- date/author: 2022-04-22 Khalvat-M

Files:
- `A	README.md`

Stat:
```
README.md | 1 +
 1 file changed, 1 insertion(+)
```

### `1d1b1973e` import minimal sources

- full: `1d1b1973e2962a26443cb847b7d1b2d37a1503f9`
- date/author: 2022-04-22 Khalvat-M

Files:
- `A	.gitignore`
- `A	Android.bp`
- `A	Android.mk`
- `A	CleanSpec.mk`
- `A	METADATA`
- `A	MODULE_LICENSE_PUBLIC_DOMAIN`
- `A	NOTICE`
- `A	OWNERS`
- `A	PREUPLOAD.cfg`
- `A	README`
- `A	TEST_MAPPING`
- `A	apex/Android.bp`
- `A	apex/apex.test-file_contexts`
- `A	apex/com.android.adbd-file_contexts`
- `A	apex/com.android.appsearch-file_contexts`
- `A	apex/com.android.art-file_contexts`
- `A	apex/com.android.art.debug-file_contexts`
- `A	apex/com.android.bluetooth.updatable-file_contexts`
- `A	apex/com.android.bootanimation-file_contexts`
- `A	apex/com.android.cellbroadcast-file_contexts`
- `A	apex/com.android.compos-file_contexts`
- `A	apex/com.android.conscrypt-file_contexts`
- `A	apex/com.android.cronet-file_contexts`
- `A	apex/com.android.extservices-file_contexts`
- `A	apex/com.android.geotz-file_contexts`
- `A	apex/com.android.gki-file_contexts`
- `A	apex/com.android.i18n-file_contexts`
- `A	apex/com.android.ipsec-file_contexts`
- `A	apex/com.android.media-file_contexts`
- `A	apex/com.android.media.swcodec-file_contexts`
- `A	apex/com.android.mediaprovider-file_contexts`
- `A	apex/com.android.neuralnetworks-file_contexts`
- `A	apex/com.android.os.statsd-file_contexts`
- `A	apex/com.android.permission-file_contexts`
- `A	apex/com.android.resolv-file_contexts`
- `A	apex/com.android.runtime-file_contexts`
- `A	apex/com.android.scheduling-file_contexts`
- `A	apex/com.android.sdkext-file_contexts`
- `A	apex/com.android.telephony-file_contexts`
- `A	apex/com.android.tethering-file_contexts`
- `A	apex/com.android.tzdata-file_contexts`
- `A	apex/com.android.virt-file_contexts`
- `A	apex/com.android.vndk-file_contexts`
- `A	apex/com.android.wifi-file_contexts`
- `A	build/Android.bp`
- `A	build/build_sepolicy.py`
- `A	build/file_utils.py`
- `A	build/soong/Android.bp`
- `A	build/soong/build_files.go`
- `A	build/soong/cil_compat_map.go`
- `A	build/soong/compat_cil.go`
- `A	build/soong/filegroup.go`
- `A	build/soong/policy.go`
- `A	build/soong/selinux.go`
- `A	build/soong/selinux_contexts.go`
- `A	build/soong/sepolicy_vers.go`
- `A	build/soong/versioned_policy.go`
- `A	compat.mk`
- `A	contexts_tests.mk`
- `A	definitions.mk`
- `A	mac_permissions.mk`
- `A	policy_version.mk`
- `A	prebuilt_policy.mk`
- `A	prebuilts/api/26.0/nonplat_sepolicy.cil`
- `A	prebuilts/api/26.0/private/access_vectors`
- `A	prebuilts/api/26.0/private/adbd.te`
- `A	prebuilts/api/26.0/private/app.te`
- `A	prebuilts/api/26.0/private/app_neverallows.te`
- `A	prebuilts/api/26.0/private/asan_extract.te`
- `A	prebuilts/api/26.0/private/atrace.te`
- `A	prebuilts/api/26.0/private/attributes`
- `A	prebuilts/api/26.0/private/audioserver.te`
- `A	prebuilts/api/26.0/private/binder_in_vendor_violators.te`
- `A	prebuilts/api/26.0/private/binderservicedomain.te`
- `A	prebuilts/api/26.0/private/blkid.te`
- `A	prebuilts/api/26.0/private/blkid_untrusted.te`
- `A	prebuilts/api/26.0/private/bluetooth.te`
- `A	prebuilts/api/26.0/private/bluetoothdomain.te`
- `A	prebuilts/api/26.0/private/bootanim.te`
- `A	prebuilts/api/26.0/private/bootstat.te`
- ... 3161 more

Stat:
```
 vendor/hal_tetheroffload_default.te                |    5 +
 vendor/hal_thermal_default.te                      |    5 +
 vendor/hal_tv_cec_default.te                       |    5 +
 vendor/hal_tv_input_default.te                     |    6 +
 vendor/hal_tv_tuner_default.te                     |   10 +
 vendor/hal_usb_default.te                          |    5 +
 vendor/hal_usb_gadget_default.te                   |    5 +
 vendor/hal_vehicle_default.te                      |   10 +
 vendor/hal_vibrator_default.te                     |    5 +
 vendor/hal_vr_default.te                           |    5 +
 vendor/hal_weaver_default.te                       |    5 +
 vendor/hal_wifi_default.te                         |    5 +
 vendor/hal_wifi_hostapd_default.te                 |   12 +
 vendor/hal_wifi_supplicant_default.te              |   32 +
 vendor/keys.conf                                   |   19 +
 vendor/mac_permissions.xml                         |   53 +
 vendor/mediacodec.te                               |   38 +
 vendor/rild.te                                     |    9 +
 vendor/tee.te                                      |   17 +
 vendor/vendor_install_recovery.te                  |   24 +
 vendor/vendor_misc_writer.te                       |    1 +
 vendor/vendor_modprobe.te                          |   11 +
 vendor/vndservice_contexts                         |    2 +
 vendor/vndservicemanager.te                        |   22 +
 3241 files changed, 286768 insertions(+)
```

### `e1ca7e899` Fix storaged access to /sys/block/mmcblk0/stat after 48027a00

- full: `e1ca7e899d7334433a579943807b991357cf17d7`
- date/author: 2018-09-25 Vladimir Oltean

Message body:
> * Commit "storaged: remove access to sysfs_type" denied the storaged
>   daemon access to the sysfs node it needed to do its work.
> * It also didn't provide any means necessary for adding the necessary
>   rules at a device level, since its sepolicy is private.
> * Here we define a new sysfs_disk_stat security label, which device
>   maintainers are supposed to add to their genfs_contexts file. This is
>   similar to how hal_health_default and sysfs_batteryinfo is handled.
> * What prevents the genfs_contexts from being added here directly is
>   that in a typical vendor implementation, these sysfs files are
>   actually symlinks and not a single, unified path SELinux-wise.
> Change-Id: I13ca09cf2458b22ffb6c70b8a353e891e810c606
> Signed-off-by: Vladimir Oltean <olteanv@gmail.com>
> (cherry picked from commit 2814cfc532d48f6224d6115ecb1e9fbd7b5ce96e)

Files:
- `M	prebuilts/api/29.0/private/compat/26.0/26.0.ignore.cil`
- `M	prebuilts/api/29.0/private/compat/27.0/27.0.ignore.cil`
- `M	prebuilts/api/29.0/private/compat/28.0/28.0.ignore.cil`
- `M	prebuilts/api/29.0/private/storaged.te`
- `M	prebuilts/api/29.0/public/file.te`
- `M	prebuilts/api/30.0/private/compat/26.0/26.0.ignore.cil`
- `M	prebuilts/api/30.0/private/compat/27.0/27.0.ignore.cil`
- `M	prebuilts/api/30.0/private/compat/28.0/28.0.ignore.cil`
- `M	prebuilts/api/30.0/private/compat/29.0/29.0.ignore.cil`
- `M	prebuilts/api/30.0/private/storaged.te`
- `M	prebuilts/api/30.0/public/file.te`
- `M	prebuilts/api/31.0/private/compat/26.0/26.0.ignore.cil`
- `M	prebuilts/api/31.0/private/compat/27.0/27.0.ignore.cil`
- `M	prebuilts/api/31.0/private/compat/28.0/28.0.ignore.cil`
- `M	prebuilts/api/31.0/private/compat/29.0/29.0.ignore.cil`
- `M	prebuilts/api/31.0/private/compat/30.0/30.0.ignore.cil`
- `M	prebuilts/api/31.0/private/storaged.te`
- `M	prebuilts/api/31.0/public/file.te`
- `M	prebuilts/api/32.0/private/compat/26.0/26.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/27.0/27.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/28.0/28.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/29.0/29.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/30.0/30.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/31.0/31.0.ignore.cil`
- `M	prebuilts/api/32.0/private/storaged.te`
- `M	prebuilts/api/32.0/public/file.te`
- `M	private/compat/26.0/26.0.ignore.cil`
- `M	private/compat/27.0/27.0.ignore.cil`
- `M	private/compat/28.0/28.0.ignore.cil`
- `M	private/compat/29.0/29.0.ignore.cil`
- `M	private/compat/30.0/30.0.ignore.cil`
- `M	private/compat/31.0/31.0.ignore.cil`
- `M	private/storaged.te`
- `M	public/file.te`

Stat:
```
 prebuilts/api/30.0/public/file.te                      | 1 +
 prebuilts/api/31.0/private/compat/26.0/26.0.ignore.cil | 1 +
 prebuilts/api/31.0/private/compat/27.0/27.0.ignore.cil | 1 +
 prebuilts/api/31.0/private/compat/28.0/28.0.ignore.cil | 1 +
 prebuilts/api/31.0/private/compat/29.0/29.0.ignore.cil | 1 +
 prebuilts/api/31.0/private/compat/30.0/30.0.ignore.cil | 1 +
 prebuilts/api/31.0/private/storaged.te                 | 5 +++++
 prebuilts/api/31.0/public/file.te                      | 1 +
 prebuilts/api/32.0/private/compat/26.0/26.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/27.0/27.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/28.0/28.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/29.0/29.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/30.0/30.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/31.0/31.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/storaged.te                 | 5 +++++
 prebuilts/api/32.0/public/file.te                      | 1 +
 private/compat/26.0/26.0.ignore.cil                    | 1 +
 private/compat/27.0/27.0.ignore.cil                    | 1 +
 private/compat/28.0/28.0.ignore.cil                    | 1 +
 private/compat/29.0/29.0.ignore.cil                    | 1 +
 private/compat/30.0/30.0.ignore.cil                    | 1 +
 private/compat/31.0/31.0.ignore.cil                    | 1 +
 private/storaged.te                                    | 5 +++++
 public/file.te                                         | 1 +
 34 files changed, 54 insertions(+)
```

### `9c0571a0b` sepolicy: Treat proc-based DT fstab the same and sys-based

- full: `9c0571a0b79fa975c5c49ce148401b570aff38bc`
- date/author: 2020-11-12 Kevin F. Haggerty

Message body:
> * Older devices have a DT fstab in proc, so we need to expand our
>   policy to make this first-class like the fancy, new, sys devices
> Change-Id: I3cfed1e8e9fdf8665f1348fa07fa42d4f37873e9

Files:
- `M	prebuilts/api/32.0/private/compat/26.0/26.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/27.0/27.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/28.0/28.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/29.0/29.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/30.0/30.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/31.0/31.0.ignore.cil`
- `M	prebuilts/api/32.0/private/genfs_contexts`
- `M	prebuilts/api/32.0/public/file.te`
- `M	prebuilts/api/32.0/public/init.te`
- `M	prebuilts/api/32.0/public/ueventd.te`
- `M	prebuilts/api/32.0/public/uncrypt.te`
- `M	prebuilts/api/32.0/public/update_engine_common.te`
- `M	prebuilts/api/32.0/public/vold.te`
- `M	private/compat/26.0/26.0.ignore.cil`
- `M	private/compat/27.0/27.0.ignore.cil`
- `M	private/compat/28.0/28.0.ignore.cil`
- `M	private/compat/29.0/29.0.ignore.cil`
- `M	private/compat/30.0/30.0.ignore.cil`
- `M	private/compat/31.0/31.0.ignore.cil`
- `M	private/genfs_contexts`
- `M	public/file.te`
- `M	public/init.te`
- `M	public/ueventd.te`
- `M	public/uncrypt.te`
- `M	public/update_engine_common.te`
- `M	public/vold.te`

Stat:
```
 prebuilts/api/32.0/private/compat/28.0/28.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/29.0/29.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/30.0/30.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/31.0/31.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/genfs_contexts              | 1 +
 prebuilts/api/32.0/public/file.te                      | 1 +
 prebuilts/api/32.0/public/init.te                      | 1 +
 prebuilts/api/32.0/public/ueventd.te                   | 3 +++
 prebuilts/api/32.0/public/uncrypt.te                   | 3 +++
 prebuilts/api/32.0/public/update_engine_common.te      | 3 +++
 prebuilts/api/32.0/public/vold.te                      | 3 +++
 private/compat/26.0/26.0.ignore.cil                    | 1 +
 private/compat/27.0/27.0.ignore.cil                    | 1 +
 private/compat/28.0/28.0.ignore.cil                    | 1 +
 private/compat/29.0/29.0.ignore.cil                    | 1 +
 private/compat/30.0/30.0.ignore.cil                    | 1 +
 private/compat/31.0/31.0.ignore.cil                    | 1 +
 private/genfs_contexts                                 | 1 +
 public/file.te                                         | 1 +
 public/init.te                                         | 1 +
 public/ueventd.te                                      | 3 +++
 public/uncrypt.te                                      | 3 +++
 public/update_engine_common.te                         | 3 +++
 public/vold.te                                         | 3 +++
 26 files changed, 42 insertions(+)
```

### `fb4121f8b` Allow init to write to /proc/cpu/alignment

- full: `fb4121f8b76f6820a989493b61afadfb6e0ea41a`
- date/author: 2020-11-12 Kevin F. Haggerty

Message body:
> * AOSP init.rc attempts to write to /proc/cpu/alignment, but
>   following 84e181bc, general access to procfs nodes is prohibited.
> * Add an appropriate type, genfscon, and allow to permit this
>   action.
> Change-Id: I31ad8eaa6ebb6dd57d1b9c4395cb22cdd0d7b3d3
> (cherry picked from commit 6213f5041a6e9242b2a23c8cc85d0d76cbc1fc45)

Files:
- `M	prebuilts/api/32.0/private/compat/26.0/26.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/27.0/27.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/28.0/28.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/29.0/29.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/30.0/30.0.ignore.cil`
- `M	prebuilts/api/32.0/private/compat/31.0/31.0.ignore.cil`
- `M	prebuilts/api/32.0/private/genfs_contexts`
- `M	prebuilts/api/32.0/public/file.te`
- `M	prebuilts/api/32.0/public/init.te`
- `M	private/compat/26.0/26.0.ignore.cil`
- `M	private/compat/27.0/27.0.ignore.cil`
- `M	private/compat/28.0/28.0.ignore.cil`
- `M	private/compat/29.0/29.0.ignore.cil`
- `M	private/compat/30.0/30.0.ignore.cil`
- `M	private/compat/31.0/31.0.ignore.cil`
- `M	private/genfs_contexts`
- `M	public/file.te`
- `M	public/init.te`

Stat:
```
prebuilts/api/32.0/private/compat/26.0/26.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/27.0/27.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/28.0/28.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/29.0/29.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/30.0/30.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/compat/31.0/31.0.ignore.cil | 1 +
 prebuilts/api/32.0/private/genfs_contexts              | 1 +
 prebuilts/api/32.0/public/file.te                      | 1 +
 prebuilts/api/32.0/public/init.te                      | 1 +
 private/compat/26.0/26.0.ignore.cil                    | 1 +
 private/compat/27.0/27.0.ignore.cil                    | 1 +
 private/compat/28.0/28.0.ignore.cil                    | 1 +
 private/compat/29.0/29.0.ignore.cil                    | 1 +
 private/compat/30.0/30.0.ignore.cil                    | 1 +
 private/compat/31.0/31.0.ignore.cil                    | 1 +
 private/genfs_contexts                                 | 1 +
 public/file.te                                         | 1 +
 public/init.te                                         | 1 +
 18 files changed, 18 insertions(+)
```

### `b250c4eb4` sepolicy: allow recovery to operate devpts and kmsg

- full: `b250c4eb47486dce7c5579a660281a05529a8c4b`
- date/author: 2021-06-03 xiaohuin

Message body:
> Fix recovery hang when factory reset.
> 1. Recovery needs devpts permission to call liblogwrap to operate child_ptty for e2fsck
> avc:  denied  { read write } scontext=u:r:recovery:s0 tcontext=u:object_r:devpts:s0 tclass=chr_file permissive=0
> 2. Recovery needs kmsg_device permission to redirect logs from e2fsck to kmsg
> avc:  denied  { getattr } scontext=u:r:recovery:s0 tcontext=u:object_r:kmsg_device:s0 tclass=chr_file permissive=0
> Bug: 189805577
> Test: Manual. Erase all data(factory reset)
> Change-Id: I86ad2109c5199c897462be8b9f1c1cb3d78bc294

Files:
- `M	prebuilts/api/32.0/public/recovery.te`
- `M	public/recovery.te`

Stat:
```
prebuilts/api/32.0/public/recovery.te | 4 ++++
 public/recovery.te                    | 4 ++++
 2 files changed, 8 insertions(+)
```

### `1ee3a34b6` Give mediaprovider_app mlstrustedsubject

- full: `1ee3a34b65edbd64b0d9afe276ca46512ad91fdc`
- date/author: 2022-05-14 Aaron Kling

Message body:
> This is necessary to allow writing to an external sdcard with ext4
> Give mediaprovider_app access to priv_app data so it can access its
> own app data
> Change-Id: I1d7ce713cd5f3d8c3bb4251c5ec06793e538be43

Files:
- `M	prebuilts/api/32.0/private/app_neverallows.te`
- `M	prebuilts/api/32.0/private/mediaprovider_app.te`
- `M	prebuilts/api/32.0/private/mlstrustedsubject.te`
- `M	private/app_neverallows.te`
- `M	private/mediaprovider_app.te`
- `M	private/mlstrustedsubject.te`

Stat:
```
prebuilts/api/32.0/private/app_neverallows.te   | 2 +-
 prebuilts/api/32.0/private/mediaprovider_app.te | 5 ++++-
 prebuilts/api/32.0/private/mlstrustedsubject.te | 3 +++
 private/app_neverallows.te                      | 2 +-
 private/mediaprovider_app.te                    | 5 ++++-
 private/mlstrustedsubject.te                    | 3 +++
 6 files changed, 16 insertions(+), 4 deletions(-)
```

### `f8ad2c601` sepolicy: Add sdcard_posix_contextmount_type attribute

- full: `f8ad2c60111e1218360c8eb05f3eff8991385071`
- date/author: 2020-04-07 LuK1337

Message body:
> * Since we can't use contextmount_type for sdcard_posix
>   due to contextmount_type being read only by design we
>   need to declare our own attribute to bypass relabelto
>   neverallow. That way we can mount external ext4/f2fs
>   SD with sdcard_posix context and write permissions.
> Test: m -j selinux_policy
> Change-Id: I0dfe49cc0b34dfcce2840198843bde1272cbc61c

Files:
- `M	prebuilts/api/31.0/public/attributes`
- `M	prebuilts/api/31.0/public/domain.te`
- `M	public/attributes`
- `M	public/domain.te`

Stat:
```
prebuilts/api/31.0/public/attributes | 3 +++
 prebuilts/api/31.0/public/domain.te  | 2 +-
 public/attributes                    | 3 +++
 public/domain.te                     | 2 +-
 4 files changed, 8 insertions(+), 2 deletions(-)
```

### `34739aef2` Re-order inclusion of mlstrustedsubject to avoid issues

- full: `34739aef20dc71382cb29d2300410d905edba981`
- date/author: 2022-06-23 Nolen Johnson

Message body:
> Change-Id: Id08fc823275fd15c1bd2cc624b51c121fd63836e

Files:
- `M	prebuilts/api/32.0/private/mlstrustedsubject.te`

Stat:
```
prebuilts/api/32.0/private/mlstrustedsubject.te | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### `b566931c7` sepolicy: Add sdcard_posix_contextmount_type attribute to API 32

- full: `b566931c72d865a07034a246376270e870945cf1`
- date/author: 2022-06-23 Nolen Johnson

Message body:
> * Necessary on S.
> Change-Id: I0ac259c64a83e3a6608e6b9aa8d1ee446169d501

Files:
- `M	prebuilts/api/32.0/public/attributes`
- `M	prebuilts/api/32.0/public/domain.te`

Stat:
```
prebuilts/api/32.0/public/attributes | 3 +++
 prebuilts/api/32.0/public/domain.te  | 2 +-
 2 files changed, 4 insertions(+), 1 deletion(-)
```

### `9cb71dc2c` sepolicy: Partial revert Add sdcard_posix_contextmount_type attribute

- full: `9cb71dc2ca3598b160762b19f8c36eba6e7efe2d`
- date/author: 2022-06-24 Aaron Kling

Message body:
> Prebuilt version was wrong.
> Fixup was in I0ac259c64a83e3a6608e6b9aa8d1ee446169d501
> Change-Id: Ie7451894b32c2696fcdbe620aa352d260c687583

Files:
- `M	prebuilts/api/31.0/public/attributes`
- `M	prebuilts/api/31.0/public/domain.te`

Stat:
```
prebuilts/api/31.0/public/attributes | 3 ---
 prebuilts/api/31.0/public/domain.te  | 2 +-
 2 files changed, 1 insertion(+), 4 deletions(-)
```

### `e38c3a86e` private: Exempt system_app from adbd_config_prop neverallow

- full: `e38c3a86edf4ba534e5457c5fcddf7fdc8fbc215`
- date/author: 2022-07-17 Nolen Johnson

Message body:
> * ATV can't use the newer mobile method for ADB over Wi-Fi
>   as ethernet is a massive usecase for us, and that implementation
>   refuses to play nicely with any interface but Wi-Fi.
> * Therefore, to avoid having to carry the crappy intermediate prop
>   solutions in device/lineage/atv, relax this, as it's still a
>   system namespace and still a limited context that is allowed to
>   set the property.
> Change-Id: Id87ebae6d0552bb8b9faac3114dca42128eaf5b0

Files:
- `M	private/property.te`

Stat:
```
private/property.te | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
```

### `dc611dc7d` fixup! private: Exempt system_app from adbd_config_prop neverallow

- full: `dc611dc7d10ae2825673d2f50c787a1f5ca65b2a`
- date/author: 2022-07-19 nift4

Message body:
> Change-Id: Idf4a2f0a1b67fc840c4897f6142e70469edddf6a

Files:
- `M	prebuilts/api/32.0/private/property.te`

Stat:
```
prebuilts/api/32.0/private/property.te | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
```

### `f656c9413` Partial Associate hal_service_type with all HAL services

- full: `f656c9413c5436f5a739442b281432a945acd483`
- date/author: 2022-02-16 Thiébaud Weksteen

Message body:
> By default, HAL's services are not accessible by dumpstate. HIDL
> implementations were silenced via a dontaudit on hwservice_manager. But
> AIDL implementations will trigger a denial, unless authorized via
> `dump_hal`. Mark all HAL services with a new attribute
> `hal_service_type` so they can be ignored by dumpstate.
> Test: m selinux_policy
> Bug: 219172252
> Change-Id: Ib484368fdeff814d4799792d57a238d6d6e965fd
> (cherry picked from commit 373cf3ba8e1d8dbf7da6a196e3295c0f4073e771)

Files:
- `M	public/attributes`

Stat:
```
public/attributes | 2 ++
 1 file changed, 2 insertions(+)
```

### `a0b2ff338` fixup! Partial Associate hal_service_type with all HAL services

- full: `a0b2ff3384698a21e7786d359afbca50dd27ec93`
- date/author: 2024-02-21 LuK1337

Message body:
> Change-Id: I9992ce370700fe700adaa6e98db924410234e057

Files:
- `M	prebuilts/api/32.0/public/attributes`

Stat:
```
prebuilts/api/32.0/public/attributes | 2 ++
 1 file changed, 2 insertions(+)
```

### `8cbaeac80` RESTRICT AUTOMERGE Allow system_server to call IKeystoreMaintenance.deleteAllKeys()

- full: `8cbaeac806df1bbd74f680c3a1c199c7e96bef51`
- date/author: 2024-06-25 Nikolay Elenkov

Message body:
> This allows RecoverySystem to destroy all synthetic blob protector keys
> and make FBE-encrypted data unrecoverable even if data wipe in recovery
> is interrupted or skipped.
> Bug: 324321147
> Test: Manual - System -> Reset options -> Erase all data.
> Test: Hold VolDown key to interrupt reboot and stop at bootloader
> screen.
> Test: fastboot oem bcd wipe command && fastboot oem bcd wipe recovery
> Test: fastboot reboot
> Test: Device reboots into recovery and prompts to factory reset:
> Test: 'Cannot load Android system. Your data may be corrupt. ...
> (cherry picked from https://android-review.googlesource.com/q/commit:3941b6874350fb1c8558fcd539ec0ec5038c1d7e)
> (cherry picked from https://googleplex-android-review.googlesource.com/q/commit:837b024352038cb552b7c2473bf0707345550b78)
> Merged-In: I5be2f9e8314d36448994f4f14ff585ded7095c8c
> Change-Id: I5be2f9e8314d36448994f4f14ff585ded7095c8c

Files:
- `M	prebuilts/api/31.0/private/system_server.te`
- `M	private/system_server.te`

Stat:
```
prebuilts/api/31.0/private/system_server.te | 1 +
 private/system_server.te                    | 1 +
 2 files changed, 2 insertions(+)
```

### `58c5a1433` fixup! RESTRICT AUTOMERGE Allow system_server to call IKeystoreMaintenance.deleteAllKeys()

- full: `58c5a14336d09b5009bc6c24fd0a0af6c9ff3994`
- date/author: 2024-06-25 Nikolay Elenkov

Message body:
> Change-Id: I04a314c71a1d1825e2a151d1d7a9a7fea9a85ccd

Files:
- `M	prebuilts/api/32.0/private/system_server.te`

Stat:
```
prebuilts/api/32.0/private/system_server.te | 1 +
 1 file changed, 1 insertion(+)
```

## vendor/lineage

### `5b77ff27` soong: Update camera_in_mediaserver_defaults

- full: `5b77ff279ffe0bef6fef1fa57bc9db5b006feb7b`
- date/author: 2021-10-27 Kyle Harrison

Message body:
> - Add android.hardware.camera.provider@2.7
> Change-Id: I1ad534d87ce3b35d0116bccdbc0ac7f70c799c00

Files:
- `M	build/soong/Android.bp`

Stat:
```
build/soong/Android.bp | 1 +
 1 file changed, 1 insertion(+)
```
