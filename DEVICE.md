# Device details to fill before flashing anything

Fill this before the first build. It saves days to the developer.

| Item | Value |
|---|---|
| Model | SM-M135F/DSN |
| Region / CSC | _fill_ |
| Stock build number | _fill_ (Settings → About phone → Software information) |
| Binary / bit (U?) | _fill_ |
| Bootloader unlocked | _yes / no_ |
| Android version now | _fill_ |
| One UI version | _fill_ |
| NFC present | _yes / no_ |
| Dual SIM or single SIM | _fill_ |

## How to get the binary bit

Open Settings → About phone → Software information → Build number.
The 5th character from the end of the baseband/build string is the binary bit.
Example: `M135FXXS9CXK1` → binary **9**.

## What to send a developer

- Partitions from stock (boot, dtbo, vendor_boot, super if requested).
  With root or TWRP: `adb shell su -c "dd if=/dev/block/by-name/boot of=/sdcard/boot.img"`.
- `adb shell getprop > props.txt`
- `adb shell ls -l /vendor/lib /vendor/lib64 > vendor_libs.txt`
- A photo of the About phone screen.
