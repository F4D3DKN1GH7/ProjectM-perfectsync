# Rooting the Lenovo Idea Tab Pro (TB373FU)

> These steps are the standard Magisk procedure for a MediaTek tablet that
> launched on Android 14. They have **not** been verified on this exact model.
> Check every step's result before you move on. Unlocking the bootloader
> **erases all data**.

## Step 0: check before rooting

Root only helps if Spotify blocks capture for normal apps but not for system
apps. Play a song in Spotify, enable USB debugging, then run:

```
adb shell dumpsys audio | grep -i -A3 spotify
```

Find `allowedCapturePolicy` for Spotify's player:

| Value | Meaning |
|---|---|
| `ALLOW_CAPTURE_BY_SYSTEM` / `2` | Blocked for normal apps, allowed for system apps. Root works. |
| `ALLOW_CAPTURE_BY_NONE` / `3` | Blocked for everyone. Root won't help; use a Spotify Connect receiver (librespot) instead. |

## Step 1: prepare

- Back up everything on the tablet.
- On your computer, install Android SDK Platform-Tools (`adb`, `fastboot`).
- On Windows, install **Lenovo Software Fix** (Lenovo's official
  firmware/rescue tool). Note your exact build number under
  Settings → About tablet.

## Step 2: enable OEM unlocking

1. Settings → About tablet → tap **Build number** 7 times.
2. Settings → System → Developer options → turn on **OEM unlocking** and
   **USB debugging**.

## Step 3: unlock the bootloader

```
adb reboot bootloader
fastboot flashing unlock
```

Confirm on the tablet with the volume keys. The tablet wipes itself and
reboots. Redo the initial setup and turn USB debugging back on.

If `fastboot` refuses, write down the exact error. Some Lenovo models need an
unlock code from Lenovo's unlock site, or a MediaTek-specific method.

## Step 4: get the boot image

Use Lenovo Software Fix to download the firmware that **exactly matches your
current build**. From the firmware, take `init_boot.img` (expected for a
device that launched on Android 14). If there is no `init_boot.img`, use
`boot.img`.

## Step 5: patch with Magisk

1. Install the Magisk APK (from its official GitHub releases) on the tablet.
2. Copy the image to the tablet. In Magisk: Install → Select and Patch a File.
3. Copy `Download/magisk_patched-*.img` back to the computer.

## Step 6: flash

```
adb reboot bootloader
fastboot flash init_boot magisk_patched-XXXX.img   # or: fastboot flash boot ... if you patched boot.img
fastboot reboot
```

Open Magisk and confirm it shows an installed version.

## Recovery

If the tablet won't boot, use Lenovo Software Fix's rescue/flash function to
restore stock firmware. Keep the firmware you downloaded in Step 4.

## Side effects

- Netflix and other streaming apps may drop to lower video quality.
- Some banking apps may refuse to run.
- After each system update you must patch and flash `init_boot` again.
- It may affect your warranty.
