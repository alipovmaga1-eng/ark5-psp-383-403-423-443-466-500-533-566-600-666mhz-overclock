# ARK-5 666MHz Overclock Patch (PSP)

![Preview](preview.jpg)

Patch for [PSP-Arkfive/ARK-5](https://github.com/PSP-Arkfive/ARK-5) that raises PSP CPU overclock limit from **483MHz** to **666MHz** and adds selectable clock steps in ARK XMB settings.

## What changed

- `Compat/PSP/include/overclock.h` - `MAX_ALLOWED_FREQUENCY` 483 -> 666
- `XMBControl/src/xmbpatch.c` - adds clock options: 466/500/533/566/600/633/666(OC) in "CPU Clock in Game" and "CPU Clock in XMB"
- `XMBControl/src/settings.c` - parse/save `cpuclock:466..666`
- `SystemControl/src/settings.c` - matching clock enum defines

## Files

- `ark5-666mhz-overclock.patch` - combined diff against ARK-5
- `patch/` - per-file patches
- `build/FLASH0.ARK` - prebuilt FLASH0.ARK (ARK-5 latest base + patched modules)
- `build/*.prx` - patched modules (pspcompat, systemctrl, xmbctrl)

## Install (PSP)

### Quick install (easiest)
1. Download `ARK-666-PSP-install.zip` from [Releases](../../releases/latest).
2. Extract it to the **root** of your PSP memory stick (`ms0:/`) - it will put `FLASH0.ARK` into `PSP/SAVEDATA/ARK_01234/`.
3. If you use cIPL/flash0 install, run FasterARK/ARK updater again to update flash0, then fully reboot PSP.
4. Check: **Settings -> ARK/CFW Settings -> CPU Clock in Game** -> you should see up to `666(OC)`.

### Manual install
- A PSP with ARK-5 installed (FasterARK/cIPL/Infinity etc.)
- USB cable / Memory Stick reader
- File from this repo: `build/FLASH0.ARK`

### Steps

1. **Backup first**
   - Copy your current `ms0:/PSP/SAVEDATA/ARK_01234/FLASH0.ARK` somewhere safe (rename to `FLASH0.ARK.bak`).

2. **Copy the patched file**
   - Download/copy `build/FLASH0.ARK` from this repo.
   - Put it into: `ms0:/PSP/SAVEDATA/ARK_01234/FLASH0.ARK` (replace the old one).

3. **If you use cIPL / flash0 install (important)**
   - Replacing the file in SAVEDATA is not enough by itself.
   - Run FasterARK installer again (or your ARK updater) so it reinstalls/updates ARK to flash0 with the new `FLASH0.ARK`.
   - Then fully power off the PSP and turn it on.

4. **Check it**
   - On XMB go to: **Settings -> ARK/CFW Settings -> CPU Clock in Game**.
   - You should see: `466(OC), 500(OC), 533(OC), 566(OC), 600(OC), 633(OC), 666(OC)`.

### Rollback
- If something goes wrong, replace `FLASH0.ARK` with your backup and reinstall/update ARK again.

## Warning

666MHz is **unsafe on many PSP units**. Can cause overheating, instability, battery drain, or crashes. Use at your own risk; test lower clocks first (500/533 etc.).

## License

ARK-5 is GPL-3.0. This patch is published under the same license.
