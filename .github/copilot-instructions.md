# Copilot Instructions — `odayX2004/outlast-re`

## Project & Target Hardware
- Upstream base: `VinTeRuS/outlast-re` (branch `worktree-bringup`): static x86→ARM64 recompilation of *Outlast* (2013, UE3) with a lightweight Win32/D3D9 host, SDL2, FAudio, and DXVK.
- Primary test device: **Samsung Galaxy A32 4G (`SM-A325F`)** — MediaTek Helio G80 (`mt6768`, 2× Cortex-A75 + 6× Cortex-A55), **Mali-G52 MC2** (Vulkan 1.1.131, no native BC/DXT, supports ASTC 4×4 LDR), 7671 MB RAM, Android 13.
- Shared game files live in **`/sdcard/Outlast`**, readable by both this fork and the original APK; keep that path compatible and never require duplicating PC assets.

## Side-by-Side Installation Rule (CRITICAL)
- Keep this fork installable **alongside** the original `com.outlastre.game` APK:
  - Manifest `package`: **`com.outlastre.mali`**
  - App & activity `android:label`: **`Outlast Mali`**
  - `ContentProvider` `android:authorities` and `LogSender.AUTHORITY`: **`com.outlastre.mali.logs`** (avoids `INSTALL_FAILED_CONFLICTING_PROVIDER`).
  - Keep Java source package names (`com.outlastre.game.*`) unchanged so rebases against `upstream` (`VinTeRuS/outlast-re`) stay clean.
  - Keep `tools/autoplay.sh` and `tools/prof_report.py` pointed at `com.outlastre.mali`.
  - App-specific config/logs/saves stay isolated under `/sdcard/Android/data/com.outlastre.mali/files/`.

## Engineering Guardrails
1. **No fake fixes or gameplay/DSP breakage:** Never alter UE3 gameplay logic, physics determinism, or audio DSP algorithms without equivalence tests (`tools/difftest/`).
2. **Texture memory & Mali-G52:**
   - Do **not** enable `decode_16bit` (`A1R5G5B5`) by default — `d3d9.cpp` documents vanishing character models.
   - Prefer **ASTC 4×4 (`AS44`)** via `src/native/dxt_astc.h` for both **DXT1 (`Rows<1>`) and DXT5 (`Rows<5>`)**, gated by `decode_astc` / `decode_astc_dxt5` and `CheckDeviceFormat(..., kAstc)`.
   - On Android big.LITTLE SoCs (Helio G80), default `decode_threads` to `2` (big cores only).
3. **DXVK 1.x / Mali compatibility:**
   - Vulkan 1.1-only Mali drivers (`GameActivity.dxvkLibrary`) default to `libdxvk_d3d9_19.so`, which currently lacks `AS44`.
   - Backport from `VinTeRuS/dxvk` (`android` branch):
     - `8bd41b5d` (`AS44` ASTC 4×4 + `isUnifiedMemory()`)
     - `ebb2060f` (Mali-G52 unbound image crash fix)
     - `098790ba` (render-pass barrier vertex stall fix)
     - `798366ea` (fewer render-pass splits/loads on tile-based GPUs)
   - Also keep `GameActivity`'s custom Vulkan driver loader working for testing **Mesa PanVK** (`mali-panvk`).
4. **UE3 config & runtime hot paths:**
   - In `src/native/ue3_config.cpp`, keep `ue3_quality = 0` auto-selecting `level = 0` for `mt6768`, disable heavy full-screen passes (`DepthOfField`, `Bloom`, `MobileModShadows`, `bEnableForegroundShadowsOnWorld`, `AllowImageReflectionShadowing`), and expose opt-in `ue3_no_shadows`.
   - In `src/native/runtime.cpp`, default `lookup_hot_bits` to `14` (16384 entries / 128 KiB).
   - Never drop fatal traps or crash backtraces when trimming verbose logs.
5. **Audio & cross-repo lessons:**
   - From `PopeyeP1ay/Outlast-Android` (also tested on **Mali-G52 MC2**): frequent `starved` counts on guest source voices do **not** equal hardware underruns; prefer an independent PCM producer queue in FAudio rather than synchronous callback mixing, and keep scene/resolution/quality fixed during benchmarks.
   - From `phys-winner/pc_decomp_ut3` (UE3 ARM64): reference its **PanVK** integration (`dependencies-panvk.json`), **`astcenc`** quality checks, and **PhysX CPU SDK boundary** handling when debugging `PhysXCore.dll` crashes.
   - From `open-bf2-android`: reuse Mali-G52 discipline (`mediump` FP16 where safe, avoid Late-Z `discard` on opaque draws, avoid synchronous flash logging spikes, build with unstripped symbols for `llvm-symbolizer`).
   - From `odayX2004/outlast-android` (`Pamudu13/outlast-android`): runs the Linux x86-64 edition (`OLGame.x86_64`) via Cranelift ARM64 Lazy JIT + AOT and a direct **OpenGL ES 3.2** bridge (`runtime/src/gl_bridge.c`, real-time `#version 150 -> 320 es` translator, dual-context EGL, `GL_TEXTURE_SWIZZLE_R/B`, O(1) VAO state guard) with a working clean-room **`.github/workflows/build.yml`** (no PC binaries needed to build the APK).
6. **Build constraints:**
   - Recompiled C sources of `OLGame.exe` / `PhysXCore.dll` and `third_party/recompkit` are not committed in this repo. Do not assume `make` can regenerate guest code in CI without the user's PC game binaries.
   - Diagnose `PhysXCore.dll` `SEGV_ACCERR` crashes on `LoadMap` (e.g., `f_1000ae50`) using `trace_vfree = 1`, `perf: slow SEH` logs in `kernel32.cpp`, and `tools/syms.py`.
   - Keep `outlastre.ini` changes backward-compatible and env/ini-gated.
