# Device sheet

I fill this from the phone settings. Nothing here needs root, flashing or a modified phone.

| Item | Value |
|---|---|
| Model | SM-M135F/DSN |
| Region / CSC | _to fill_ |
| Stock build number | _to fill_ (Settings → About phone → Software information) |
| Binary / bit (U?) | _to fill_ |
| Bootloader unlocked | _to fill_ |
| Android version now | _to fill_ |
| One UI version | _to fill_ |
| NFC present | _to fill_ |
| Dual SIM or single SIM | _to fill_ |

## How to read the binary bit

Open Settings → About phone → Software information → Build number.
The 5th character from the end is the binary bit.
Example: `M135FXXS9CXK1` → binary **9**.

## What I can still read without root

- The build number, the Android and One UI version, the CSC.
- The list of sensors and the camera models, from a normal app.
- Screenshots of every settings page you ask for.

## What needs a decision from you

Partitions and blobs come from the phone with root or TWRP. I do not flash
anything unfinished, so tell me first if you need a dump, and which partitions.
Then I decide, with the exact steps written down.
