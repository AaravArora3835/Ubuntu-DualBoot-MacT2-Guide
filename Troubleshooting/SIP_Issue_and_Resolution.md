# rEFInd wouldn't install

October 31, 2025

Running `./refind-install` failed with:

```
Error: Cannot write to EFI directory. Operation not permitted.
```

## Why

System Integrity Protection (SIP) stops anything in macOS from changing protected locations, even with `sudo`. rEFInd has to write to the EFI partition, so SIP blocked it.

## Fix

1. Hold Command + R at startup to open Recovery.
2. Open Terminal from the Utilities menu and run:

   ```bash
   csrutil disable
   reboot
   ```

3. Back in macOS, check that it's off:

   ```bash
   csrutil status
   ```

4. Run the installer again:

   ```bash
   ./refind-install
   ```

It finished with "Installation has completed successfully." [Screenshot](../Screenshots/2025-10-31_rEFInd_Install_Success.jpg)

Turn SIP back on from Recovery with `csrutil enable` when you're done.
