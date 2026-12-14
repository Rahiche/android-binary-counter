# Binary Counter (`2,978` bytes / `23,824` bits)

A complete, signed, interactive Android Counter App whose **entire repository code is strictly `0`s and `1`s** — zero Java, zero Kotlin, zero C/C++, zero Assembly, zero Python, zero scripts, zero external libraries.

## Files

- [`counter.bits`](counter.bits) — **23,824 pure `0` and `1` bits** (`2,978` bytes / `2.91 KiB`) representing the entire signed ARM64 Android APK (UTF-8 Binary `AndroidManifest.xml`, 16 KB-aligned ELF64 with 365 raw AArch64 CPU instructions & 5×7 digit font, and ECDSA P-256 APK Signature Scheme v2).
- [`counter.apk`](counter.apk) — The exact `2,978`-byte signed Android APK decoded bit-for-bit from `counter.bits`.

## Recreate `counter.apk` from `counter.bits`

```bash
tr -cd '01' < counter.bits | perl -0777 -pe '$_=pack("B*",$_)' > counter.apk
```

## Install on Android (ARM64 Device or Apple Silicon Emulator)

```bash
adb install -r counter.apk
adb shell am start -n a.b/android.app.NativeActivity
```

## Controls

- **Red `-` (left)**: Decrement counter
- **Slate `0` (center)**: Reset counter to `0`
- **Green `+` (right)**: Increment counter
