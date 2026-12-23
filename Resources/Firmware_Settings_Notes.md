# Firmware settings I changed

| Setting | Before | After | Why |
|---|---|---|---|
| Secure Boot | Full Security | No Security | Ubuntu's bootloader isn't signed by Apple |
| External boot | Not allowed | Allowed | To boot the USB installer |
| SIP | On | Off | To let rEFInd write to the EFI partition |
| Boot order | macOS only | rEFInd first | To get a menu at startup |

Secure Boot and SIP were both still off on November 2, 2025.

## Secure Boot and external boot

1. Hold Command + R at startup to open macOS Recovery.
2. Open Startup Security Utility.
3. Choose No Security, and allow booting from external or removable media.

[Photo of the settings](../Screenshots/2025-10-30_SecureBoot_Settings.jpg)

## SIP

In Recovery, open Terminal from the Utilities menu:

```bash
csrutil disable
reboot
```

To check it from macOS:

```bash
csrutil status
```

[Photo of SIP turned off](../Screenshots/2025-10-31_SIP_Status_Disabled.jpg)

## rEFInd

From the rEFInd folder in macOS:

```bash
./refind-install
```

[Screenshot of the install](../Screenshots/2025-10-31_rEFInd_Install_Success.jpg)

Ubuntu's installer put GRUB first in the boot order, so I had to [move rEFInd back to the top](../Troubleshooting/rEFInd_BootOrder_Reset.md).

## Putting things back

- Run `csrutil enable` in Recovery once you're done with the EFI partition.
- Keep Secure Boot on No Security while Ubuntu is installed. Medium Security only runs systems Apple has signed.
- If you remove Ubuntu, set Secure Boot back to Full Security.
- Back up with Time Machine before changing any of this again.
