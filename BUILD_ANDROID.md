# Building The Suffering — Android (arm64)

This repository contains the Android port source code of **The Suffering (Xbox, USA, Title ID `0x4D570015`)**.

- **Base project / original static recompilation:** [Anthonyp85/TheSuffering-Recomp](https://github.com/Anthonyp85/TheSuffering-Recomp) (Xbox -> native Windows D3D12 / Linux Vulkan + SDL3).
- **Android arm64 port and adaptation:** [alexandercorp287](https://github.com/alexandercorp287) — Vulkan Android runtime, SDL3 Android shell, touch controls, layout editor, keyboard/mouse menu emulation, aim assist, brightness control, build scripts.

This repository contains **no game data**: no Xbox ISO, no `default.xbe`, and no recompiled game code (`generated/`). You must own the original USA Xbox disc and generate the game code locally from your own `default.xbe`.

## Repository layout

| Path | Contents |
|---|---|
| `src/` | Host/game hooks, aim assist, menu input, settings, launcher logic |
| `XboxXBERecomp/` | XboxXBERecomp runtime patched for Android arm64 (Vulkan, SDL3, AAudio, BCn CPU decode) |
| `android/` | Android Gradle project, Java UI (`MainActivity`, `GameActivity`, `TouchControlsView`), JNI bridge (`src/suffering_android.cpp`), CMake build |
| `config/game.toml` | Recompiler configuration/symbols for The Suffering (USA) |
| `patches/`, `tools/`, `docs/` | Upstream tooling, patches and documentation |

## Requirements

- Linux or Windows with Git Bash / MSYS2
- JDK 17
- Android SDK (build-tools 34.0.0, platform 34)
- Android NDK `27.2.12479018`
- CMake `3.22.1` and Ninja
- Git
- Your own USA Xbox ISO and extracted `default.xbe` (SHA-1 `55c902f622047484bc6c7ea4b1b1d714da2096fc`)

## 1. Fetch third-party dependencies

The Android CMake build expects pinned dependency sources in `deps/`:

```bash
bash android/fetch_deps.sh
```

This clones the exact revisions used by the port:

| Dependency | Revision |
|---|---|
| SDL3 | `fa2c02bb6e21974a89ea9824bc53c9932abe5f9c` (release-3.4.16) |
| glslang | `c34bb3b6c55f6ab084124ad964be95a699700d34` (11.8.0) |
| Dear ImGui | `8199457a7d9e453f8d3d9cadc14683fb54a858b5` (v1.91.0) |
| Vulkan-Headers | `d4a196d8c84e032d27f999adcea3075517c1c97f` (v1.4.304) |
| toml++ | `30172438cee64926dc41fdd9c11fb3ba5b2ba9de` (v3.4.0) |

## 2. Generate the recompiled game code

`generated/game/` is not committed because it is derived from the copyrighted Xbox executable. Generate it locally from your own `default.xbe` using the XboxXBERecomp recompiler from this repository / upstream:

1. Build the host recompiler tools (`xbe_recomp`, `xbe_symbols`) following the upstream `TheSuffering-Recomp` build instructions (CMake with `config/game.toml`).
2. Put your extracted `default.xbe` at `.local/xbe/default.xbe` (or pass the path explicitly).
3. Generate the game translation units into `generated/game/`, for example:

```bash
xbe_recomp config/game.toml .local/xbe/default.xbe generated/game
```

The generated folder must contain `x86_func_mapping.cpp` and `x86_recomp.*.cpp`.

## 3. Build the native Android library (`libsuffering_android.so`)

Edit `android/build_native.sh` if your SDK/NDK is not at the default path, or export `ANDROID_HOME` / `NDK_VERSION`:

```bash
export ANDROID_HOME=/path/to/android-sdk
export NDK_VERSION=27.2.12479018
bash android/build_native.sh
```

The script configures CMake with the NDK toolchain (`arm64-v8a`, API 26, static libc++) and copies the result to `android/native-libs/arm64-v8a/libsuffering_android.so`.

## 4. Build the APK

```bash
cd android
# create local.properties with sdk.dir=/path/to/android-sdk if needed
gradle assembleRuDebug      # Russian UI
gradle assembleEnDebug      # English UI
gradle assembleRuRelease assembleEnRelease
```

Debug APKs are written to `android/app/build/outputs/apk/{ru,en}/debug/`. Release APKs are unsigned; sign them with your own keystore (`zipalign` + `apksigner`).

## Notes

- The runtime is a single shared library (`libsuffering_android.so`) containing SDL3 static, glslang, the patched XboxXBERecomp runtime, the recompiled game code and the Android/touch bridge.
- The APK loads the game image from `/storage/emulated/0/thesuffering/` (automatically or via the launcher file picker) and requires the "All files access" permission on Android 11+.
- `aim assist` is implemented in `src/game/cheats.cpp` and `src/game/hooks.cpp`; it activates only while the FIRE/RT button is pressed (with a short follow-through after release).
- Brightness boost is implemented as a Vulkan gamma ramp multiplier (`src/suffering_android.cpp` -> `nativeSetBrightness` -> `runtime/gpu/vulkan.cpp`).
- All game code and assets remain the property of their respective rights holders. This is a non-commercial fan project.
