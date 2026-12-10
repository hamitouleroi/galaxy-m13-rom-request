# Samsung Galaxy M13 — ROM request (SM-M135F/DSN)

**This repository is a request, not a project.**

I am a software developer, but **not an Android ROM developer**. I cannot do the
device bring-up, and I do not flash unfinished builds on my only phone.
I am asking a developer who can build it and test it **on their own device**.

Two things are true at the same time:

- **I accept a project start.** You do not have to arrive with a finished ROM.
- **I switch only when every check passes.** The 16 checks are for the day I use
  it as my daily phone, not for your first commit.

---

## I accept a project start

A beginning counts. Any of these is a real answer to this page:

- a first commit with a device tree, even if it does not build yet;
- a tree that builds and fails at boot;
- a kernel that compiles from Samsung sources for a recent Android;
- a TWRP or recovery that mounts `/data` on a recent firmware;
- a draft pull request, an issue with your plan, or a link to your branch;
- "I started, here is where I am blocked."

If you start, I work around you: build scripts, GitHub Actions, release pages and
notes, documentation in French and English, a download page, issue triage, and
answers about the phone. I do not touch your code, and I do not ask for ETAs.

What I will not do: install a half-working build and call it done. That is the
only line.

---

## Definition of done — all 16 checks, on the phone, by the developer

1. **Boot:** 10 cold starts in a row reach the home screen. No bootloop.
2. **Calls:** incoming and outgoing, sound both ways, on 2G, 3G and 4G.
3. **Data:** 4G/LTE works, APN settings fill themselves.
4. **SMS and MMS:** send and receive both.
5. **Wi-Fi:** 2.4 GHz and 5 GHz connect, hotspot shares the connection.
6. **Bluetooth:** headset plays and calls work through a car kit.
7. **NFC:** reads a tag, the payment app opens and runs.
8. **Cameras:** both, photo and video, with flash and without.
9. **Fingerprint:** unlocks, 50 tries in a row, no failure.
10. **Sound:** speaker, earpiece, microphone and jack all clean.
11. **Sensors:** screen turns off during a call, auto brightness moves.
12. **Battery:** charges to 100 %, and loses under 3 % over 8 hours asleep.
13. **Security:** encryption on, lock screen works, no warning on boot.
14. **Recovery:** the recovery reflashes this ROM and installs Magisk.
15. **Updates:** a second build installs over the first without a wipe.
16. **Real use:** 7 full days as a daily phone, no random reboot, no fatal crash.

If one item fails, the build is not final. "Works for me" is not a test.

Target is **Android 17**. If 32-bit makes Android 17 impossible on this phone, say
it with the reason and give the newest Android that passes all 16. A clear no is
a good answer; "maybe" is not.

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

Not the **M13 5G (SM-M136B)**. That is a different phone and has nothing at all.

## What already exists (checked December 2026)

- **Recovery:** unofficial TWRP v3 by physwizz, built from an **E135F U6**
  recovery image: https://github.com/physwizz/m13-TWRP-11-dt/releases
  Shared with the F13 because the SoC is the same. Not built from a M13 image,
  and it targets one firmware binary. No official TWRP exists.
- **Device trees:** TWRP only —
  https://github.com/twrpdtgen/android_device_samsung_m13 (branch
  `m13nsxx-…-M135FXXSCEYK2`, which matches this model) and
  https://github.com/Andrexxxxxxxx/android_device_samsung_m13
- **Kernels:** physwizz, one firmware binary at a time, One UI 5.1 and 6.1 only —
  https://t.me/a127f_res and
  https://xdaforums.com/t/exynos-850-resources-twrps-kernels.4546963

## What is missing

- A device + vendor + kernel tree that boots a recent LineageOS.
- A kernel rebuilt from Samsung sources for the new Android.
- A maintainer who owns the phone and tests on it.

## Useful starting points — same SoC

- SM-A135F LineageOS tree, `lineage-24.0`: https://github.com/Samsung-Galaxy-A13-A135F-Development/android_device_samsung_a13
- SM-A135F tree: https://github.com/VThang51/android_device_samsung_a13xxv
- 32-bit limit, closed by Google as infeasible: https://issuetracker.google.com/issues/478392163
- GSIs reported to boot on this SoC: LineageOS (AndyYan 21 and 23), Evolution X,
  Axion, Infinity X, Voltage. Failing: crDroid, PixelExperience, PixelOS.
  None passes the 16 checks, which is why a real tree is needed.

## What I cannot do

- I cannot write the device, vendor or kernel tree. This is not my field.
- I will not flash test builds on my only phone.

## What I can do

- Build scripts, GitHub Actions, release pages and notes, docs in French and
  English, a download page, issue triage.
- Install the final build, go through all 16 checks with you, and report what
  fails, with logs and screenshots.
- Answer questions about the phone: build number, region, CSC, sensors.

## What I ask

1. Say yes or no. If yes, say which Android version can pass the 16 checks.
2. A first commit or a plan is enough to count as a start.
3. If you already started an `m13` tree, post the link here.

Open an issue to answer.
