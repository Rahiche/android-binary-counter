# Binary Counter — 5.20 KiB GPU-Accelerated Pure `0`/`1` Android App

A **120 FPS GPU-accelerated** Android Counter App weighing only **`5,326` bytes (`5.20 KiB`)** whose **entire repository code is strictly `0`s and `1`s** — zero Java, zero Kotlin, zero C/C++, zero Assembly, zero Python, zero scripts, zero external libraries.

## GPU Visual Effects (OpenGL ES 2.0/3.0 + EGL + 120 Hz `AChoreographer`)

- **Animated cosmic aurora nebula** & reactive micro-dot matrix computed 100% in parallel on the GPU
- **Fingertip-origin expanding shockwave ripples** (emerald on `+`, crimson on `-`, cyan on `0` reset, violet on card tap) with dynamic combo energy that intensifies as you tap faster
- **Frosted glassmorphic counter card** with a rotating iridescent holographic neon border & animated glass sheen
- **Neon-blooming SDF 7-segment digits** with ghost segments, spring-bounce pop animation, and color shift for positive vs. negative counts
- **3 glowing glassmorphic SDF squircle buttons** (`-`, `○` reset, `+`) with tactile press-flash feedback

## Files

- [`counter.bits`](counter.bits) — **`42,608` pure `0` and `1` bits** (`5,326` bytes / `5.20 KiB`) representing the entire signed ARM64 Android APK (UTF-8 Binary `AndroidManifest.xml`, 16 KB-aligned ELF64 with 448 raw AArch64 CPU instructions + embedded GLSL GPU shaders, and ECDSA P-256 APK Signature Scheme v2).
- [`counter.apk`](counter.apk) — The exact `5,326`-byte signed Android APK decoded bit-for-bit from `counter.bits`.

## Recreate `counter.apk` from `counter.bits`

```bash
tr -cd '01' < counter.bits | perl -0777 -pe '$_=pack("B*",$_)' > counter.apk
```

## Run in DroidSim (macOS Apple Silicon / Linux) or Android Device

```bash
# Lightweight native desktop simulator (Android CLI + DroidSim)
ANDROID_CLI_APKSIM=1 android apksim -- counter.apk

# Or install on any ARM64 Android phone / emulator
adb install -r counter.apk
adb shell am start -n a.b/android.app.NativeActivity
```
