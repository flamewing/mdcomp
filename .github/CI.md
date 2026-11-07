# CI, snapshots, and releases

Current baseline status: all nine CI workflows pass at `1d9f210`; see [Baseline gate closed](#baseline-gate-closed) for run links and qualification scope. The testing-framework gate is closed and the buffer refactor is unblocked. Historical limitations below are retained at their original checkpoints; publication remains separately qualified.

The workflow structure follows the pinned ASL reference under `tests/third_party/asl/.github`: explicit permissions, pinned actions, independent matrix failures, bounded execution, complete failure artifacts, native architecture coverage, and publishing owned drafts only after all required packages are ready. Dependabot groups action-pin updates weekly. Compiler/test caches do not replace pinned source inputs.

## Continuous integration

| Workflow | Coverage |
| --- | --- |
| `ci-linux.yml` | GCC on x86-64 and ARM64, a Makefiles generator check, Clang 19 on both architectures, ASan/UBSan on x86-64, weekly/manual stress, optional manual GCC coverage |
| `ci-macos.yml` | Homebrew LLVM/libc++, Intel and Apple Silicon |
| `ci-windows-mingw.yml` | UCRT64, Ninja; 32-bit Windows coverage is provided by MSVC |
| `ci-windows-msvc.yml` | VS2022 x86/x64 and the latest installed VS generator on x64, each Debug/Release; pinned vcpkg and the published-binary comparison |
| `ci-freebsd.yml` | Native build and C++/assembly tests inside a FreeBSD VM |
| `ci-omnios.yml` | GCC 13 native build and C++/assembly tests inside an OmniOS VM; hash-pinned Boost headers where system packaging is unavailable |
| `ci-android.yml` | NDK ARM64/API 24 cross build; no device or emulator execution claim |
| `ci-emscripten.yml` | Pinned emsdk cross build and ten command-line round trips under Node |

Native jobs enable the pinned ASL/emulator suite and explicitly import hash-verified original-derived Sega sources. Cross builds do not attempt to run host-only assembly fixtures. Catch2 v3.8.1 is built with the selected compiler, or supplied by the selected MinGW environment/vcpkg; tests remain optional for library consumers. CMake 3.30 is the actual minimum required by the existing policy and test integration. Native jobs pin CMake 4.2.3/Ninja 1.13.2 where the runner's system tooling may be older; MinGW and VM jobs use their package managers.

Shared CI scripts and workflows trigger the native checks. Documentation-only changes are excluded. CI has read-only repository access, no persisted checkout credentials, job timeouts, and failure artifacts retained for seven days. Source and package archives exclude test dependencies. See [the test contribution workflow](../tests/CONTRIBUTING.md) for local test commands and [compiler coverage](../tests/references/coverage.md) for diagnostic measurement.

## Packaging and publication

`.github/packages.json` defines six hosted native targets, required MSVC x86 and FreeBSD jobs, and optional Android. `package-targets.yml` builds the same package set for snapshots and stable releases. Native builds must pass CTest and staged CLI smoke checks. Android is a nonblocking cross build and carries its shared C++ runtime; its build metadata records that it is cross-compiled. There is no WebAssembly or OmniOS release asset in this initial ASL-aligned snapshot matrix.

The staged installation contains all ten working command-line codecs, libraries, installed headers/CMake exports, licenses, and `BUILD-INFO.json` with the exact commit/target/build ID. Windows dependencies are resolved with the target environment's `ntldd`; non-system DLLs are copied recursively using its resolved paths. Application DLLs are inspected in turn, while Windows system-library subtrees and API-set aliases are excluded. Missing application dependencies, unrecognized scanner output, and accidental MSYS/Cygwin dependencies fail packaging. The Windows package jobs install UCRT64 `ntldd:p` through pacboy. The MSVC x86 package uses `-A Win32`, the `x86-windows` vcpkg triplet, and the redistributable MSVC runtime DLLs. The 64-bit scanner receives the SysWOW64 search path for 32-bit system imports, so no MINGW32 packages are required. Linux C++ runtimes are copied with an origin-relative search path. macOS dylib paths are relocated and modified Mach-O files are signed ad hoc; these are not Apple-notarized packages. Packages target the corresponding runner OS baseline, rather than every historical version of that OS.

`snapshots.yml` runs daily at 01:00 UTC or manually. Scheduled runs skip a commit only when this workflow already completed successfully for the same branch/SHA; a failed attempt remains eligible for the next schedule. Snapshot tags include the project version, UTC run-creation date, and run ID, so retries across midnight retain their identity. Snapshots are prereleases, leaving GitHub's latest stable release separate.

`release.yml` builds on a pushed `v<version>` tag or a manual run naming an existing tag. The tag must match the CMake/vcpkg version, and its resolved commit must match the checked-out source. Annotated tags are resolved and checked too. Neither workflow uses `pull_request_target`. Build jobs have read-only permissions; only preparation/publication jobs receive repository-write permissions. No release or tag is created merely by running local tests.

`prepare_release.py` and `release.py` record a run/SHA ownership marker in a draft. `finish-release.yml` downloads packages from that same workflow run, validates ZIP integrity and metadata, writes `SHA256SUMS`, uploads the complete asset set, and publishes only after every required native package and checksum file is present. A rerun reuses its owned draft, or recreates a draft cleaned up by its previous failed attempt. A published release is left unchanged. A failed build/upload/publish can delete only its own validated draft by recorded ID; tags and unrelated/published releases are never deleted. Cancellation leaves the draft available for investigation or retry. Publishing runs are serialized rather than cancelled midway.

VirusTotal scanning is optional when `VT_API_KEY` is configured. Automated builds scan local archives without making scanner availability a publication gate. `released.yml` retains the separate scan/body-link update for manually published GitHub releases. GitHub-token-created releases do not retrigger that event workflow. Coverity retains its existing secrets and schedule, compares against the last successful scan SHA, disables test dependencies during capture, and verifies an accepted server response before reporting success.

## Validation and limitations

Run `python3 -B -m unittest discover -s .github/scripts/tests -v` for offline publishing/package checks. They do not need credentials or contact GitHub. Run actionlint on the workflow files to check syntax, expressions, action inputs, and reusable-workflow wiring. The release and snapshot scripts should be reviewed together with the package catalog when changing the required matrix.

The local validation of this update includes the passing 134-case Windows native suite, a WebAssembly build and all ten Node CLI round trips, Linux packaging with relocated C++ runtimes, Windows packaging with development directories removed from PATH, all ten packaged CLI round trips on both hosts, 24 offline release/package/documentation tests on Windows and Linux, and actionlint with ShellCheck. Both real package ZIPs also pass publisher integrity/provenance validation without performing an upload. Newly added remote architectures, VMs, NDK builds, action downloads, Coverity submissions, VirusTotal requests, and publication still require their own remote qualification. Earlier [baseline CI results](../tests/references/baseline.md) describe the preceding workflow revision; they do not establish that every new matrix entry has run.

## First expanded-matrix results

This section retains the first failures, fixes, and local checks as implementation history. Pending-confirmation statements below are superseded by [Baseline gate closed](#baseline-gate-closed).

At `b1b21e8`, UCRT64, Linux GCC x86-64/ARM64, and Linux Clang x86-64 with ASan/UBSan passed remotely. Android, Emscripten, and workflow validation also passed. The following failures remain recorded rather than treated as successful qualification:

| Run | Cause and fix |
| --- | --- |
| [MINGW32](https://github.com/flamewing/mdcomp/actions/runs/40605003718) | The deprecated environment no longer provides its Boost package. Replace this CI/package target with MSVC Win32; retain UCRT64 for 64-bit MinGW. |
| [Linux Clang ARM64](https://github.com/flamewing/mdcomp/actions/runs/40605003571) | CMake enabled C++ module dependency scanning, but `clang-scan-deps` was absent. This project has no modules; scanning is now disabled in its build and installed-consumer check. A local Clang build with an explicitly unavailable scanner passes. |
| [FreeBSD](https://github.com/flamewing/mdcomp/actions/runs/40605003694) and [both Mac architectures](https://github.com/flamewing/mdcomp/actions/runs/40605003635) | Two tests expected a write to an already-failed stream to throw, which libc++ did not do. Tests now trigger actual rejected transfers on initially healthy streams with exception masks set. The failures reproduce with local libc++ before the change and pass afterward; codec/assembly behavior was not weakened. |
| [OmniOS](https://github.com/flamewing/mdcomp/actions/runs/40605003676) | Catch2's `isnan` declaration collides with the illumos math macro before `<cmath>` removes it. Bootstrap pre-includes `<cmath>` only for SunOS, preserving the pinned source. A simulated macro collision reproduces the diagnostic and verifies the include-order workaround; remote OmniOS confirmation remains required. |

The first local MSVC Win32 qualification additionally exposed optimized 128-bit writes changing the caller's integer-class value. Encoding now uses a fresh immutable temporary, with direct runtime source-preservation tests alongside the existing constexpr checks. The new local totals are 134 cases on MSVC Win32 and Linux libc++, and 135 on Windows GCC with stress enabled; MSVC x64 also passes all 44 unit cases. The extracted MSVC ZIP has verified x86 PE headers and passes all ten CLI round trips with only system directories on PATH. All 26 offline tooling tests and actionlint/ShellCheck pass. These passing local results do not replace remote reruns of the updated workflows. The MSVC 32-bit dependency build used this machine's older vcpkg checkout and hash-verified cached getopt source; CI continues to use its unchanged pinned vcpkg revision and newer getopt port.

In the [MSVC follow-up run](https://github.com/flamewing/mdcomp/actions/runs/40609803628), all three Release jobs passed; all three Debug jobs failed. The assembly machine setup waited on a Debug CRT assertion because the module-header comparison formed its iterator range from two distinct string literals. Both endpoints now come from one array, and Debug CRT assertions go to stderr instead of a modal dialog. The installed-package test now generates only the configuration it installed, avoiding vcpkg's Release mappings for uninstalled configurations in a Debug-only stage. The module wire cross-product passes locally in roughly 34–37 seconds in Win32 Debug; it is now tagged `slow`, and slow codec cases get a 180-second CTest limit while small codec cases retain 30 seconds. Test assertions and emulator execution budgets are unchanged.

After these fixes, local MSVC 19.44 Win32 Debug and Release each pass all 134 tests. MSVC x64 Debug passes all 136 tests, including the optional stress sweep and published-binary comparison. Both Debug runs execute all eight assembly groups and the installed-package consumer check. Remote confirmation was pending at this checkpoint and is now recorded below.

## Baseline gate closed

Verified on 2026-11-07: all nine CI workflows completed successfully for refactor commit `1d9f2104e65c291020367958b21807215284c19d`, triggered on 2026-11-06. Every native matrix job passed, including both macOS architectures, Linux Clang ARM64, FreeBSD, OmniOS, and all six MSVC configurations. These runs confirm the fixes described above and close the testing framework's remote baseline gate.

| Workflow | Qualified scope | Result |
| --- | --- | --- |
| [ci-workflows](https://github.com/flamewing/mdcomp/actions/runs/42298184198) | Workflow/tooling validation | Success |
| [ci-windows-mingw](https://github.com/flamewing/mdcomp/actions/runs/42298184117) | UCRT64 native job | Success |
| [ci-linux](https://github.com/flamewing/mdcomp/actions/runs/42298184111) | Five native jobs: GCC x86-64/ARM64, Makefiles, Clang ARM64, and Clang x86-64 ASan/UBSan | Success |
| [ci-android](https://github.com/flamewing/mdcomp/actions/runs/42298184083) | NDK ARM64/API 24 cross build | Success |
| [ci-windows-msvc](https://github.com/flamewing/mdcomp/actions/runs/42298184037) | All six jobs: VS2022 Win32/x64 and latest VS x64, Debug/Release | Success |
| [ci-macos](https://github.com/flamewing/mdcomp/actions/runs/42298183947) | Intel and Apple Silicon native jobs | Success |
| [ci-omnios](https://github.com/flamewing/mdcomp/actions/runs/42298183875) | Native VM job | Success |
| [ci-emscripten](https://github.com/flamewing/mdcomp/actions/runs/42298183874) | Cross build and ten CLI round trips under Node | Success |
| [ci-freebsd](https://github.com/flamewing/mdcomp/actions/runs/42298183863) | Native VM job | Success |

The optional manual coverage job was skipped in this push run; the scheduled/manual stress sweep was not enabled. Their local evidence remains recorded separately. Android is a cross-build check, and Emscripten executes CLI checks under Node; neither claims native emulator-suite execution. These CI passes do not establish snapshot/stable publication, VirusTotal scans, or real-hardware behavior.

The buffer refactor is unblocked. Codec implementation's testing-framework prerequisite is satisfied, while its buffer prerequisites remain outstanding. Historical counts above belong to their checkpoints; the current normal suite has 126 CTest entries on 128-bit-capable configurations, plus eight assembly groups and one entry each for optional stress and binary comparison.
