# The Mac refused to boot the USB installer

October 30, 2025

Booting from the Ubuntu USB drive gave this message:

> "Security settings do not allow this Mac to use an external startup disk."

## Why

The T2 chip's default setting is Full Security, which only starts systems signed by Apple. Booting from external drives is a separate setting, and it's off by default too.

## Fix

1. Hold Command + R at startup to open Recovery.
2. Open Startup Security Utility and sign in as an admin.
3. Set Secure Boot to **No Security**.
4. Choose **Allow booting from external or removable media**.
5. Restart with the USB drive plugged in, hold Option, and pick **EFI Boot**.

[Photo of the settings](../Screenshots/2025-10-30_SecureBoot_Settings.jpg) and [the drive showing up at startup](../Screenshots/2025-10-31_EFI_Boot_Menu.jpg)
