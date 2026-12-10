# Samsung Galaxy M13 — ROM request (SM-M135F/DSN)

**This repository is a request, not a project.** I am not a developer and I cannot build Android.
I own the phone. I want a modern Android on it and I am asking a developer to do the port.

Goal: **Android 17, native (LineageOS, crDroid, PixelExperience or a One UI port — I do not mind which),
working every day: 4G/LTE calls and data, Wi-Fi, Bluetooth, NFC, camera (front and back), fingerprint,
sound, sensors, charging, encryption.**

---

## The device

| | |
|---|---|
| Model | SM-M135F/DSN |
| Name | Galaxy M13 (4G) |
| Codename | `m13` |
| SoC | Exynos 850 (8 nm), Mali-G52 |
| Userspace | 32-bit, 64-bit binder (`arm32_binder64`) |
| RAM / storage | 4 GB / 64–128 GB |
| Shipped with | Android 12, One UI Core 4.1 |
| Stock now | One UI 6.1, Android 14, no Android 17 planned |

Do not confuse it with the **M13 5G (SM-M136B)**. That is a different phone and has nothing at all.

## What already exists (checked December 2026)

- **Recovery: solved.** Unofficial TWRP v3 by physwizz, built from an E135F U6 recovery image:
  https://github.com/physwizz/m13-TWRP-11-dt/releases
  No official TWRP exists and none is listed on twrp.me.
- **Device trees: TWRP only.**
  https://github.com/twrpdtgen/android_device_samsung_m13 ·
  https://github.com/Andrexxxxxxxx/android_device_samsung_m13
- **Kernels:** physwizz, indexed here — https://t.me/a127f_res and
  https://xdaforums.com/t/exynos-850-resources-twrps-kernels.4546963

## What is missing

- A **device + vendor + kernel tree that boots a recent LineageOS** (or a One UI port).
- A maintainer who wants to keep it updated.
- That is all. Flashing is not the blocker: TWRP works today.

## Useful starting points — same SoC, so most of the work is done

- SM-A135F LineageOS tree, `lineage-24.0` branch:
  https://github.com/Samsung-Galaxy-A13-A135F-Development/android_device_samsung_a13
- SM-A135F tree, `lineage_a13.mk`:
  https://github.com/VThang51/android_device_samsung_a13xxv
- The known limit: 32-bit userspace on a 64-bit SoC, closed as infeasible by Google —
  https://issuetracker.google.com/issues/478392163
- GSIs reported to boot on this SoC family: LineageOS (AndyYan 21 and 23), Evolution X, Axion,
  Infinity X, Voltage. Reported failing: crDroid, PixelExperience, PixelOS.

## What I offer

- One **SM-M135F/DSN**, bootloader unlocked, kept free for flashing.
- **Same-day testing**: I flash any build you send and return logcat, dmesg, photos of the screen,
  and a written report in French and English.
- Testing of the full list: calls, 4G data, Wi-Fi, Bluetooth, NFC, both cameras, fingerprint, sound,
  sensors, battery drain, charging, encryption.
- I accept data loss. I know an IMEI loss is possible with a GSI.
- I answer fast. I do not ask for ETAs.

## What I ask

1. Tell me if you take this device, so I stop asking.
2. Say what you need from the phone (dumps, partitions, blobs, stock build) and I run it the same day.
3. If you already started an `m13` tree, post the link here.

Open an issue to answer. Any answer is useful, even "no".
