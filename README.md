# Outlast for Android

An unofficial Android port of Outlast (2013, Red Barrels). The Windows game (OLGame.exe, Unreal Engine 3) is
statically recompiled from x86 to C and runs natively on arm64, with a small Win32 host, DXVK for Direct3D 9 and SDL2.

**No game files are included.** You need your own copy of Outlast for PC (tested with the GOG version).

## Requirements

- arm64 phone with Android 10 or newer and Vulkan 1.1
- 6 GB RAM or more (8 GB recommended)
- Tested on Pixel 6 (Mali-G78): 25-40 fps at 720p

## Install

1. Install `outlast.apk` from [Releases](../../releases).
2. From your PC install of Outlast, copy these into a folder named `game`:
   - `Binaries/Win32`, `OLGame` and `Engine`
   - an `extra` folder with these DLLs from `Binaries/Win32`: `PhysXCore.dll`, `PhysXCooking.dll`,
     `PhysXExtensions.dll`, `PhysXLoader.dll`, `NxCharacter.dll`, `APEX_Clothing_x86.dll`,
     `APEX_Destructible_x86.dll`, `ApexFramework_x86.dll`, `libogg.dll`, `libvorbis.dll`, `libvorbisfile.dll`;
     plus `msvcr100.dll` and `msvcp100.dll` (32-bit Visual C++ 2010, `C:\Windows\SysWOW64`)
3. Put the `game` folder in `Outlast/` on the phone's storage (`/sdcard/Outlast`, shared with the original APK) or in the app-specific files folder.
4. Start the app and tap **Check again**.

The gear button in the game opens the settings (resolution, upscaling, language). Logs for bug reports:
the **Send logs** button in the settings.

## Recommended Galaxy A32 4G settings

For the Samsung Galaxy A32 4G (`SM-A325F`, Helio G80 / Mali-G52 MC2), add this to `outlastre.ini`:

```ini
ue3_quality=-1
ue3_no_shadows=0
decode_astc=1
decode_astc_dxt5=1
decode_threads=2
lookup_hot_bits=14
render_height=480
texture_skip_mips=1
fps_limit=24
battery_saver=1
occl_wait_ms=2
max_aniso=1
dxvk_version=110
dxvk_config=dxvk.maxMemoryChunkSize=16
```

ASTC 4x4 cuts texture RAM and bandwidth by 4x, so `texture_skip_mips=1` keeps sharper original textures; use `2` only
if memory is tight. `battery_saver=1` reduces heat and battery use; if it stutters on Helio G80, try
`battery_saver=0`, `big_cores=1`, `render_top_cores=1`, and `dxvk_big_cores=0` to keep main/render on A75 while DXVK
workers stay cooler on A55 cores.
DXVK 1.10 enables D3D9DeviceMutex, noSwizzleFormats, AS44, m_tiler, the barrier split, and maxMemoryChunkSize; it falls
back to 1.9 automatically if it crashes before frame 300. `occl_wait_ms=2` keeps occlusion culling enabled to save
Mali GPU work. Keep `decode_16bit` disabled; it breaks character models. For emergency low-end fallback only, use
`ue3_quality=0` and `ue3_no_shadows=1`.

## Building

`tools/` and `src/native/Makefile` build the recompiled game and the native host; `android/build-apk.sh` packs the
APK. The game's executable is needed to build.

## Legal

This project contains no code or data from Outlast. Outlast is a trademark of Red Barrels; this port is not
affiliated with or endorsed by Red Barrels.
