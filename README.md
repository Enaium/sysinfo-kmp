# sysinfo-kmp

Kotlin Multiplatform bindings for the Rust [`sysinfo`](https://github.com/GuillaumeGomez/sysinfo) crate (0.40.5), with a snapshot-style common API.

```kotlin
implementation("cn.enaium:sysinfo-kmp:1.0.2-fixed.0.40.5")
```

The coordinate's `fixed.<version>` suffix is the bound upstream release.

## Features

- Host, kernel/OS versions, uptime, load average, physical cores, open-file limit
- Memory/swap, per-CPU usage/frequency/vendor/brand
- Processes: cmd, environ, exe/cwd/root, status, user/group IDs, session, accumulated CPU, disk I/O, open files, tasks/threads, cgroup limits
- Disks, networks (byte/packet/error counters, MAC, MTU, link speeds, IPs, state), temperature components, users/groups, motherboard/product
- Values are snapshots (data classes); no native pointers escape the API
- Self-contained natives: JNI library per OS/arch on JVM, static library embedded in each klib on Kotlin/Native

## Supported platforms

| Platform | Targets |
|---|---|
| JVM | Linux/macOS x64+arm64, Windows x64 |
| Android (ART) | `sysinfo-kmp-android` AAR with `jni/<abi>` for arm64-v8a, armeabi-v7a, x86_64, x86 |
| macOS | `macosArm64`, `macosX64` |
| Linux | `linuxX64`, `linuxArm64` |
| Windows | `mingwX64` |
| Android Native | `androidNativeArm64`, `androidNativeArm32`, `androidNativeX64`, `androidNativeX86` |

## Usage

```kotlin
import cn.enaium.sysinfo.*

fun main() {
    println("${System.longOsVersion()} (${System.cpuArch()}, ${System.physicalCoreCount()} cores)")

    System().use { sys ->
        sys.refreshAll()
        println("memory used ${sys.usedMemory} / ${sys.totalMemory} B")
        sys.cpus.forEach { println("${it.name}: ${it.usage}% @ ${it.frequencyMHz} MHz") }
        sys.processes().sortedByDescending { it.memoryBytes }.take(5)
            .forEach { println("[${it.pid}] ${it.name} ${it.memoryBytes} B") }
    }

    Disks().use { disks -> disks.list.forEach { println("${it.mountPoint} ${it.availableSpaceBytes} B free") } }
}
```

Notes:

- CPU usage is a delta between refreshes; wait at least `System.minimumCpuUpdateIntervalMs()`.
- Klibs are built with Kotlin 2.4.10 — keep the consumer's Kotlin/Native version in sync.
- On JVM the matching `sysinfo-kmp-jni-jvm-{os}-{arch}` artifact is a transitive runtime dependency and is loaded automatically.
- `kill_and_wait`/`kill_with_and_wait` and the `gpu` feature APIs are not bound.

## Examples

- `examples/simple` — console demo covering the whole API (JVM + all native targets):
  `./gradlew :examples:simple:jvmRun` · `./gradlew :examples:simple:runDebugExecutableMacosArm64`
- `examples/android-compose` — Jetpack Compose app for Android (ART):
  `./gradlew :sysinfo-kmp:publishAndroidPublicationToMavenLocal` then
  `./gradlew -p examples/android-compose assembleDebug`

## Contributing

Build, test, release and design notes live in [AGENTS.md](AGENTS.md).

## License

MIT. The bound sysinfo crate is MIT licensed.
