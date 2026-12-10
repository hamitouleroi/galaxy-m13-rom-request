# Samsung Galaxy M13 SM-M135F/DSN — a ROM for every owner of this exact model

**One model only: `SM-M135F/DSN` (Galaxy M13 4G, codename `m13`).**

Not the M13 5G (`SM-M136B`). Not the `SM-M135M`. Not another Samsung. This page is
about one phone, the one I own and the one other people own.

**This page is not for me. It is for everyone who owns an SM-M135F/DSN.**

The phone shipped with Android 12, reached Android 14, and no Android 17 is planned
for it. Many of these phones are still in use, and each one will stop receiving
security updates.

I am one of those owners. I am a software developer, but **not an Android ROM
developer**: I cannot do the device bring-up, and I do not flash unfinished builds
on my only phone. So I am asking the people who can.

---

## Age and 32-bit are not the reason

A Samsung Galaxy S2 from **2011** runs Android 17 today. Unofficial LineageOS 24.0,
maintained by rINanDO, on a phone with a **32-bit** Exynos 4210 and a **kernel 3.0**.

The status of that port, in the maintainer's own words: the ROM builds and boots to
the home screen with SELinux enforcing. Working: display, Wi-Fi, camera preview,
video recording with sound, hardware video playback, GPS, calls with volume, SMS,
mobile data, Bluetooth audio, FM radio with RDS, Magisk.

- Patches and instructions: https://github.com/rINanDO/galaxys2-patches/tree/main/LOS-24.0
- XDA thread « [UNOFFICIAL][17.0][r1][I9100] LineageOS 24.0 [STABLE] »:
  https://forum.xda-developers.com/t/rom-unofficial-17-0-r1-i9100-lineageos-24-0-stable.4810440/
- Build of 13 Nov 2026: `lineage-24.0-20261113-UNOFFICIAL-i9100.zip`

So "Android 17 is impossible on a 32-bit phone" is not true. A phone 14 years older,
with a kernel three major versions behind, has it. The M13 has a 32-bit userspace
on a 64-bit Exynos 850 and a 4.19 kernel — a better starting point than the S2.

What is true: it takes a maintainer with the phone in hand, and it takes months.
That is the whole request.

---

## Who this helps

- **Owners of `SM-M135F/DSN`**, and only them. Every one of them gets the same
  result: a phone that can leave Android 14.
- A developer who wants a small, well-defined target: one model, one SoC, one
  userspace, a known list of 16 checks.

One port, every `SM-M135F/DSN` still in use.

---

## You are not working for me

- **The work is yours.** Your repo, your commits, your name on the release page.
  Fork this request, ignore it, or start from your own tree — all fine.
- **You keep the credit and the ownership.** I am not a maintainer and I do not
  want to be one. Once the ROM works, you decide what happens next.
- **No deadlines.** I do not ask for ETAs, and I do not chase you.
- **Your donations stay yours.** If you open a donation link, it goes to you and I
  will share it. I am not collecting money for this.
- **I do not touch your code.** I do not review it, I do not request changes.
- **I step back when it works.** You are the maintainer. I am a user who asked,
  and who helps around the ROM for free, if you want that help.

Nobody owes me anything. If no developer takes this, nothing happens and my phone
stays on Android 14. That is a real possible outcome, and I accept it.

---

## I accept a project start

You do not have to arrive with a finished ROM. Any of these counts as an answer:

- a first commit with a device tree, even if it does not build yet;
- a tree that builds and fails at boot;
- a kernel that compiles from Samsung sources for a recent Android;
- a recovery that mounts `/data` on a recent firmware;
- a draft pull request, a plan in an issue, a link to your branch;
- "I started, here is where I am blocked."

If you start, I work around you: build scripts, GitHub Actions, release pages and
notes, documentation in French and English, a download page, issue triage, and
answers about the phone. Free, and you can refuse it.

---

## Why 16 checks, and why they matter to every owner

A ROM that boots is not a phone people can live with. These checks are the
difference between "a build exists" and "an owner can switch and keep the phone".
Skip one, and the build is useless to most `SM-M135F/DSN` owners.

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
12. **Battery:** charges to 100 %, loses under 3 % over 8 hours asleep.
13. **Security:** encryption on, lock screen works, no warning on boot.
14. **Recovery:** the recovery reflashes this ROM and installs Magisk.
15. **Updates:** a second build installs over the first without a wipe.
16. **Real use:** 7 full days as a daily phone, no random reboot, no fatal crash.

Target is **Android 17**. If 32-bit makes Android 17 impossible on this model, show
why on this model — the S2 above shows 32-bit alone is not the answer.

---

## The device — SM-M135F/DSN

| | |
|---|---|
| Model | **SM-M135F/DSN** (dual SIM) |
| Name | Galaxy M13 (4G) |
| Codename | `m13` |
| SoC | Exynos 850 (8 nm), Mali-G52 |
| Userspace | 32-bit, 64-bit binder (`arm32_binder64`) |
| Kernel | 4.19 |
| RAM / storage | 4 GB / 64–128 GB |
| Shipped with | Android 12, One UI Core 4.1 |
| Stock now | One UI 6.1, Android 14, no Android 17 planned |

## What already exists for this model (checked December 2026)

- **Recovery:** unofficial TWRP v3 by physwizz, built from an **E135F U6**
  recovery image: https://github.com/physwizz/m13-TWRP-11-dt/releases
  Not built from an `SM-M135F/DSN` image, and it targets one firmware binary.
  No official TWRP exists.
- **Device trees:** TWRP only —
  https://github.com/twrpdtgen/android_device_samsung_m13 (branch
  `m13nsxx-…-M135FXXSCEYK2`, which matches this model) and
  https://github.com/Andrexxxxxxxx/android_device_samsung_m13
- **Kernels:** physwizz, one firmware binary at a time, One UI 5.1 and 6.1 only —
  https://t.me/a127f_res and
  https://xdaforums.com/t/exynos-850-resources-twrps-kernels.4546963

These people did real work already, for free. Any port for this model starts from
their work.

## What is missing for this model

- A device + vendor + kernel tree that boots a recent LineageOS on `SM-M135F/DSN`.
- A kernel rebuilt from Samsung sources for the new Android.
- Someone who owns this model and wants to maintain it for every owner.

## Code starting points

The A13 (`SM-A135F`) has the same SoC and real LineageOS trees. It is the closest
base to copy from for `m13`. These links are references, not devices to support.

- https://github.com/Samsung-Galaxy-A13-A135F-Development/android_device_samsung_a13 (`lineage-24.0`)
- https://github.com/VThang51/android_device_samsung_a13xxv
- 32-bit limit, closed by Google as infeasible: https://issuetracker.google.com/issues/478392163
- GSIs reported to boot on this SoC: LineageOS (AndyYan 21 and 23), Evolution X,
  Axion, Infinity X, Voltage. Failing: crDroid, PixelExperience, PixelOS.

## How to answer

Open an issue. A start, a plan, a link, or a clear no. All of them help the next
owner of an `SM-M135F/DSN` who reads this page.
