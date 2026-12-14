# BioShock Infinite — Android Port Verification Status

**Version:** `0.1.0` (`versionCode 1`)  
**Package:** `ch.plum.bioshockinfiniterecomp`  
**Architecture:** `arm64-v8a` (`minSdk 29`, `targetSdk 35`, `16 KiB` ELF & APK page alignment)  
**Mode:** Dual-Mode — 100% Clean-Room Lazy-JIT APK + Reproducible Self-Build AOT APK (`./build.sh`)

---

## 1. Target Inventory (`port/target-inventory.json`)

- **Main Executable:** `Binaries/Win32/BioShockInfinite.exe` (`19.82 MiB`, PE32 x86, unpacked / no SteamStub, image base `0x00400000`, entry `0x01190895`, VS2015+ UCRT `VCRUNTIME140.dll` + `MSVCP140.dll` + 12 `api-ms-win-crt-*-l1-1-0.dll` modules, static TLS `8 B`).
- **Bundled Win32 DLLs loaded & relocated at non-overlapping guest bases:**
  - `binkw32.dll` (`0x18000000`, 2,776 relocs, 77 exports)
  - `PhysX3_x86.dll` (`0x19000000`, 20,700 relocs, 98 exports, static TLS `520 B`)
  - `ApexFrameworkSHIPPING_x86.dll` (`0x19800000`, 14,929 relocs, 3 exports)
  - `APEX_ClothingSHIPPING_x86.dll` (`0x19A00000`, 13,673 relocs, 3 exports)
  - `nvtt.dll` (`0x19C00000`, 1,423 relocs, 81 exports)
- **Graphics API:** Direct3D 11 (`d3d11.dll`, `dxgi.dll`, feature level `11_0` / `0xB000`) + minimal `d3d9.dll` probe (`Direct3DCreate9`, `D3DPERF_*`).
- **Audio API:** Statically linked Wwise (`AKAudio.XAKAudioDevice`) + `binkw32.dll` over multi-instance XAudio2.7 (`48.0 kHz` stereo) + DirectSound 8.
- **Steamworks:** Offline AppID `8870` (`SteamClient020`, `SteamUser020`, `SteamFriends017`, `SteamUtils009`, `STEAMREMOTESTORAGE_INTERFACE_VERSION014` backed by `$BSI_SAVES_DIR`, `STEAMUSERSTATS_INTERFACE_VERSION011` with `UserStatsReceived_t` / `UserStatsStored_t` callback dispatch, `STEAMAPPS_INTERFACE_VERSION008`, `SteamNetworking006`).

---

## 2. Offline ARM64 AOT Compiler (`bsi-aot`)

Command: `./work/jit-target/release/bsi-aot <Win32> work/aot/bsi_aot_arm64.bin --target aarch64`

| Metric | Result |
|---|---|
| Modules compiled | `6 / 6` (`BioShockInfinite.exe` + 5 bundled Win32 DLLs) |
| Functions compiled | `121,194 / 133,987` (`compile_skip = 0`, `panics = 0`, `decode_skip = 12,793`) |
| Compile time (16 threads) | `5.5 s` |
| ARM64 code size / bundle size | `121.9 MiB` code / `129.1 MiB` bundle (`bsi_aot_arm64.bin`) |
| Fallback for uncompiled/indirect VAs | Automatic on-device Cranelift Lazy JIT + persistent `jit-cache/` |

---

## 3. Host Verification (Linux x86-64, Xvfb `1280×720` + Mesa Lavapipe Vulkan)

- **Boot & Modules:** All 6 PE32 modules load, relocate, pass `DllMain`, and resolve all imports (`0` unresolved calls).
- **Direct3D 11 → DXVK Native 1.9.2b → Vulkan:** `D3D11CreateDevice` (`feature level B000`), `CreateSwapChain(1280×720)` succeed.
- **Engine Threads Active:** `RenderingThread`, `ShaderCreateThread`, `PhysX3` (`PxWorker00`/`01`), `APEX_Clothing`, `MorphemeThread × 4`, `AsyncIOSystem`, `AK::IOThread`, `AK::BankManager`, `AK::EventManager`, `AkQueryThread`, `AsyncSaveCompressor`.
- **Intro Movies (Bink):** All 5 startup movies render full-screen crisp `1280×720` at `30.1–30.3 fps` with `48.0 kHz` XAudio2 stereo audio (`peak 0.800`, `ur=0`).
- **3D Title Screen / Main Menu (`XEntry_P`):**
  - Reached full **3D Columbia Title Screen (`BIOSHOCK INFINITE · PRESS ANY KEY`)** at `1280×720` (`57,400/57,600` non-black sampled pixels, golden-hour lighting, bloom, depth of field, animated NPCs, crisp Scaleform GFx UI, `7.6 fps` on CPU software Lavapipe) with live **`48.0 kHz` Wwise main-menu music** (`peak 0.126`, `ur=0`).
  - Also verified 42-pass UE3 deferred/post-process pipeline capture (`work/cap23`: 3D Blue Ribbon cafe in Columbia, G-buffer, occlusion queries `max 831,034 px`, color grading LUT, tonemapper, Scaleform GFx).
- **Key Runtime & D3D11 Fixes Landed:**
  - Per-DLL static TLS slot allocator in `loader.c` (`PhysX3_x86.dll` requires `520 B` static TLS).
  - Full UCRT (`api-ms-win-crt-*-l1-1-0.dll`) + `VCRUNTIME140.dll` (`__vcrt_InitializeCriticalSectionEx` `__cdecl`) + `MSVCP140.dll` (all 33 imports).
  - `gfx/d3d11/d3d11_bridge.cpp`: 3D texture staging buffer sizing (`m.DepthPitch * mip_d`), safe BC-compressed 2D texture sizing, NULL-safe `ctx_Unmap`, and 10 implemented `ID3D11DeviceContext::*Get*` state getters.
  - `fc3_xaudio2.c`: Multi-instance `StopEngine()` fix so closing Bink's temporary `IXAudio2` instance does not silence Wwise.
  - `bsi_shims.c`: Exact Steamworks `__thiscall` arities (`ISteamUtils009`, `ISteamRemoteStorage014`, `ISteamUserStats011`, `ISteamNetworking006`) + `UserStatsReceived_t` (`1101`) / `UserStatsStored_t` (`1102`) MSVC `CCallbackBase` slot-1 callback dispatch.

---

## 4. Packaging, Clean-Room & ISA Gates (PASS)

| Gate | Result |
|---|---|
| `tools/audit_clean_tree.py` | **PASS** (`0` findings; `0` game assets, `0` lifted C/symbols, `0` private IPs) |
| Clean-Room Lazy-JIT APK (`out/BioShockInfinite-Android-0.1.0-lazy.apk`) | **PASS** (`13 MB`, SHA-256 `91165ae45ef101874af3c397b7c831f593c2e6e4421270e9d9561fc2681b663c`, `0` lifted symbols) |
| Self-Build AOT APK (`out/BioShockInfinite-Android-0.1.0-aot.apk`) | **PASS** (`142 MB`, SHA-256 `68806d4072f46ad0bf61564d506adca13427cb4c51fcdbe0df97887e721cda18`, local-only) |
| `16 KiB` ELF `PT_LOAD` alignment (all 5 `.so` in `arm64-v8a`) | **PASS** |
| `zipalign -c -P 16 4` | **PASS** (both APKs) |
| `apksigner verify` | **PASS** (`v1=false`, `v2=true`, `v3=true`, `v4=false`, no `.idsig`) |
| `ARMv8.2` LRCPC/LRCPC2 instructions in `libbioshockinfiniterecomp.so` | **PASS** (`0`) |
| Bundled `libvulkan_turnip.so` inside `jniLibs/` | **PASS** (`0` — uses on-demand `Droid-Deck/Drivers` `DD-Turnip-Emu` + SAF Custom Driver) |
| Launcher standards | **PASS** (EN+DE localization, Plum Productions logo `192 dp` clickable, 3-path SAF/ZIP/SD import, accessible saves in `Android/media/<pkg>/saves/`, Gyro Aiming toggle/mode/sensitivity/Y-invert, 1-tap Copy Log + SAF Export Log with diagnostic header, `.vk_boot_pending` crash guard, `GameTaskService` clean restart) |

---

## 5. Real Android Hardware Verification

- **Status:** **Pending physical ARM64 Android device** (no ADB-attached Android device was present in this environment during build & host verification).
- **Next hardware checks once an Android device is connected (`tools/device.sh`):**
  1. Launcher screenshot QA (EN + DE, Plum Productions logo legibility, DD-Turnip downloader, Gyro Aiming controls).
  2. Real-device 3D Title Screen → New Game (Lighthouse rowboat → Columbia Welcome Center) gameplay screenshots, sustained FPS, thermal stability, touch/controller + Gyro Aiming verification, AAudio verification, and Save/Load + Recents swipe clean restart.
