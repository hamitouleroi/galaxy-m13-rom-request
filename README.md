# Samsung Galaxy M13 — ROM request (SM-M135F/DSN)

**This repository is a request, not a project.**

I am a software developer, but **not an Android ROM developer**. I cannot do the
device bring-up, and I do not flash unfinished builds on my only phone.
I am asking a developer who can build and test this **on their own device**.

Goal: **Android 17, native (LineageOS, crDroid, PixelExperience or a One UI port — I do not mind which),
tested by the person who builds it, with everything working: 4G/LTE calls and data, Wi-Fi, Bluetooth,
NFC, camera (front and back), fingerprint, sound, sensors, charging, encryption.**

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
- A maintainer who owns the phone and tests on it.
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

## What I cannot do

- I cannot write the device, vendor or kernel tree. This is not my field.
- I will not flash test builds. I will not risk my only phone on an unfinished ROM,
  and a phone that stays half broken is no help to you.

## What I can do

- **Help around the ROM**, which is work you should not spend time on:
  build scripts, GitHub Actions, release pages and notes, documentation in French and English,
  a simple download page, issue triage.
- **Install your build once you say it is final**, then report bugs like a normal user.
- Answer questions about the phone: partitions, stock build, region, CSC.

## What I ask

1. A developer who owns an SM-M135F/DSN (or can get one) and can test on it.
2. A clear "no" if that is the answer, so this page stays honest.
3. If you already started an `m13` tree, post the link here.

Open an issue to answer.
