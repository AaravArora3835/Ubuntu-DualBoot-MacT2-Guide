# The USB installer didn't show up at startup

October 31, 2025

I flashed the Ubuntu ISO with balenaEtcher, but the drive wasn't in the Mac's startup menu.

## Why

macOS seemed to be holding on to the drive's old layout, and Etcher had left a hidden EFI volume unmounted.

## Fix

1. Flash the ISO again with Etcher.
2. Unplug the drive and plug it back in.
3. In Disk Utility, choose View, then Show All Devices, and check that the drive is there.
4. Restart, hold Option, and pick **EFI Boot**.

If it still doesn't show up, erase the drive and flash it again. Run `diskutil list` first and replace `diskX` with your USB drive. The wrong number erases a different disk.

```bash
sudo diskutil eraseDisk MS-DOS UBUNTU MBR /dev/diskX
sudo diskutil unmountDisk /dev/diskX
```

[Photo of the drive showing up](../Screenshots/2025-10-31_EFI_Boot_Menu.jpg)
