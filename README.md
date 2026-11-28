# ARK-5 666MHz Overclock Patch (PSP)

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

1. Backup your current `ms0:/PSP/SAVEDATA/ARK_01234/FLASH0.ARK`.
2. Copy `build/FLASH0.ARK` to `ms0:/PSP/SAVEDATA/ARK_01234/FLASH0.ARK`.
3. If ARK is installed via cIPL/flash0, reinstall/update ARK so flash0 gets the new FLASH0.ARK.
4. Full reboot PSP, then check **Settings -> ARK/CFW Settings -> CPU Clock in Game**.

## Warning

666MHz is **unsafe on many PSP units**. Can cause overheating, instability, battery drain, or crashes. Use at your own risk; test lower clocks first (500/533 etc.).

## License

ARK-5 is GPL-3.0. This patch is published under the same license.
