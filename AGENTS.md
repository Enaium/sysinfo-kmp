# AGENTS.md

Build, packaging and release notes for `sysinfo-kmp`. User-facing docs are in
[README.md](README.md).

## Project layout

| Path | Purpose |
|---|---|
| `rust/` | `syskmp` crate: C ABI (`src/lib.rs`) + JNI exports (`src/jni.rs`) over the `sysinfo` crate; `include/syskmp.h` is the cinterop header. `crate-type = ["staticlib", "cdylib"]`. |
| `sysinfo-kmp/` | The published KMP module: `commonMain` API, `nativeMain` cinterop actuals, `jvmSharedMain` (JNI bridge + `NativeLoader`, shared by desktop JVM and Android ART), `nativeInterop/cinterop/syskmp.def`. |
| `jni-jvm/<classifier>/` | Per-OS/arch artifact that runs cargo for a `cdylib` and bundles `libsyskmp.{so,dylib,dll}` as a classpath resource. |
| `examples/simple/` | Console demo, project dependency, JVM + all native targets. |
| `examples/android-compose/` | Standalone Gradle build (own `settings.gradle.kts`) with a Compose app; consumed as a composite build via `includeBuild`. |

## Architecture

- **One Rust artifact per platform.** The same crate produces the `staticlib`
  embedded into Kotlin/Native klibs and the `cdylib` used by JNI, so both paths
  share one implementation.
- **Kotlin/Native**: cinterop links `libsyskmp.a` from
  `sysinfo-kmp/build/native/<target>/` through
  `extraOpts("-libraryPath", …, "-staticLibrary", "libsyskmp.a")`; the archive
  ends up inside the published `*-cinterop-syskmp.klib`. Required frameworks /
  import libraries are declared as `linkerOpts` in `syskmp.def`.
- **JVM**: `NativeLoader` extracts the resource matching `os.name`/`os.arch`,
  hashes it into a temp dir and `System.load()`s it. On Android it detects
  `android.os.Build` and calls `System.loadLibrary("syskmp")` instead.
- **Android (ART)**: cargo links each ABI's `libsyskmp.so` with the NDK clang
  wrapper into `build/androidJniSrc/<abi>/`; `injectAndroidJni` adds them to the
  AAR (`jni/<abi>/…`) after AGP bundles it. Nothing is written to the source
  tree.
- **Publishing split** (coordinates are immutable, one runner per artifact):
  macOS → metadata/jvm/macos klibs/darwin JNI; Linux → linux/mingw klibs/linux
  JNI; Windows → windows JNI; Ubuntu → androidNative klibs + ART AAR.

## Toolchain prerequisites

Gradle drives cargo/rustup directly and treats "rust target not installed" as
"skip embedding" (bindings still compile, klib publishes without the static
library), so partial toolchains do not break the build.

| Gradle target | Rust triple | Extra tooling for the cdylib |
|---|---|---|
| `macosArm64` / `macosX64` | `aarch64-apple-darwin`, `x86_64-apple-darwin` | — |
| `linuxX64` / `linuxArm64` | `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu` | `aarch64` cross-linking needs `CARGO_TARGET_AARCH64_UNKNOWN_LINUX_GNU_LINKER=aarch64-linux-gnu-gcc` (set in CI) |
| `mingwX64` / windows-x86_64 | `x86_64-pc-windows-gnu` | building it *on Linux* needs `x86_64-w64-mingw32-dlltool` (`gcc-mingw-w64-x86-64`) for the `windows-*` crates |
| `androidNative*` | `aarch64-linux-android`, `armv7-linux-androideabi`, `x86_64-linux-android`, `i686-linux-android` | static archives only — no NDK |
| Android ART AAR | same four android triples | NDK clang (`<triple>24-clang`, armv7 uses `armv7a-…`) |

`cargo`/`rustup` are resolved from `CARGO_HOME`, then `/opt/homebrew/bin`,
`/usr/local/bin`, then `PATH` (never via a shell — Windows has no `bash`).

## Build and verify

```bash
# Rust shim only
cargo build --release --manifest-path rust/Cargo.toml
cargo clippy --release --manifest-path rust/Cargo.toml && cargo fmt --check --manifest-path rust/Cargo.toml

# Library (host platform)
./gradlew :sysinfo-kmp:jvmTest :sysinfo-kmp:macosArm64Test   # macOS
./gradlew :sysinfo-kmp:jvmTest :sysinfo-kmp:linuxX64Test    # Linux
./gradlew :sysinfo-kmp:assemble                             # AAR + klibs for the host

# Local publication (what CI does before testing)
./gradlew :sysinfo-kmp:publishToMavenLocal
./gradlew :jni-jvm-darwin-aarch64:publishToMavenLocal       # per applicable classifier

# Examples
./gradlew :examples:simple:jvmRun
./gradlew :examples:simple:runDebugExecutableMacosArm64
./gradlew :sysinfo-kmp:publishAndroidPublicationToMavenLocal
./gradlew -p examples/android-compose -PsysinfoVersion=<version> assembleDebug
```

Checks to run after touching code:

1. `cargo clippy` + `cargo fmt --check` (0 warnings is the current baseline).
2. `:sysinfo-kmp:jvmTest` and the host native test task.
3. `:sysinfo-kmp:assemble` — also verifies the AAR contains
   `unzip -l …/sysinfo-kmp.aar | grep jni/`.
4. Both examples.

## Versioning and release

- Root `build.gradle.kts` holds the version, scheme
  `<semver>-fixed.<sysinfo-version>` (e.g. `1.0.2-fixed.0.40.5`). The Rust crate
  version in `rust/Cargo.toml` tracks the upstream release.
- `examples/android-compose` reads `-PsysinfoVersion` (default in its script);
  CI fills it from the root build so the example never pins a stale AAR.
- Release: run `test.yml` (manual dispatch) until green, then `publish.yml`
  (manual dispatch). Both are `workflow_dispatch` only.
- Secrets: `MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD`, `SIGNING_KEY`
  (base64 GPG keyring), `SIGNING_KEY_ID`, `SIGNING_PASSWORD`.
- `publish.yml` has a `concurrency` guard: never run two releases for the same
  ref.

## Known constraints and gotchas

- **AGP 9 + version catalog**: applying `com.android.kotlin.multiplatform.library`
  in the same script as `alias(libs.plugins.maven.publish)` breaks script
  compilation on the `.publish` accessor. The module therefore applies the
  vanniktech plugin by id + explicit version; keep it that way.
- **AGP 9 built-in Kotlin vs KGP**: a plain `com.android.application` module
  inside this build fails (`BaseVariant` missing) because the root classpath
  carries KGP. The Compose example is an isolated build (`includeBuild`), not a
  subproject.
- **CI runners**: `macos-14` no longer provisions runners; use `macos-latest`.
- **AAR injection** takes the newest `build/outputs/aar/*.aar`, so stale
  versioned AARs do not break packaging.
- **`gpu` cargo feature stays disabled** (would drag DXGI/IOKit link
  requirements into every target): `Gpus` and per-process `gpu_usage`/
  `gpu_memory` are intentionally unbound, as are `RefreshKind` builders,
  `ProcessesToUpdate`, and the `kill_*_and_wait`/`wait` helpers.
- **Process snapshots** cost ~20 JNI calls per process (`processes()` on ~900
  processes is fine, but avoid calling it in tight loops).
- **`InterfaceOperationalState` codes** cross the ABI as numbers:
  0 Other, 1 Up, 2 Down, 3 Testing, 4 Unknown, 5 Dormant, 6 NotPresent,
  7 LowerLayerDown — keep Rust and Kotlin in sync when upstream changes them.
