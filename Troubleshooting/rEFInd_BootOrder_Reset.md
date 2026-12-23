# The Mac skipped rEFInd after installing Ubuntu

November 2, 2025

After the install, the Mac went straight to Ubuntu's GRUB menu and never showed rEFInd.

## Why

Ubuntu's installer puts GRUB first in the EFI boot order.

## Fix

1. In Ubuntu, list the boot entries:

   ```bash
   sudo efibootmgr
   ```

2. Find the numbers for rEFInd, Ubuntu, and macOS. They'll look like `Boot0001`, and yours will probably be different from mine.
3. Put rEFInd first. With rEFInd as 0001, Ubuntu as 0000, and macOS as 0002:

   ```bash
   sudo efibootmgr -o 0001,0000,0002
   ```

4. Restart. The rEFInd menu should come up.

Here's [what the menu looks like](../Screenshots/2025-11-02_rEFInd_Boot_Manager.jpeg).
