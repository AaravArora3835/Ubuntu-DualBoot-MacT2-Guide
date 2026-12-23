# Install guide

How I installed Ubuntu 24.04.3 next to macOS on a 2019 13" MacBook Pro with a T2 chip.

## 1. Get ready

You need:

- The Ubuntu 24.04.3 desktop ISO
- balenaEtcher (I used 2.1.4)
- rEFInd (I used 0.14.2)
- A 16 GB USB drive
- A USB keyboard and mouse, since the built-in ones won't work in Ubuntu at first
- Wired internet, such as a USB Ethernet adapter, since Wi-Fi won't work at first either

Then:

1. Back up macOS with Time Machine.
2. Download the ISO from [ubuntu.com](https://ubuntu.com/download/desktop) and check it:

   ```bash
   shasum -a 256 ubuntu-24.04.3-desktop-amd64.iso
   ```

   Compare the result to the SHA-256 on Ubuntu's site.
3. Flash the ISO to the USB drive with Etcher.
4. In Disk Utility, split the SSD and leave a partition for Ubuntu. Mine was 119 GB.

## 2. Change the firmware settings

1. Restart and hold Command + R to get into macOS Recovery.
2. Open Startup Security Utility.
3. Set Secure Boot to **No Security**, and allow booting from external media.
4. Open Terminal from the Utilities menu and turn off SIP:

   ```bash
   csrutil disable
   reboot
   ```

5. Back in macOS, install rEFInd from the folder you downloaded:

   ```bash
   ./refind-install
   ```

## 3. Install Ubuntu

1. Restart, hold Option, and pick **EFI Boot**.
2. Choose **Install Ubuntu**.
3. Check the box for third-party drivers.
4. Choose **Manual installation**. The other option I got was to erase the whole disk.
5. Set the partitions. Mine were:
   - `nvme0n1p1` as `/boot/efi`, not formatted
   - `nvme0n1p3` formatted as ext4, mounted at `/`

   Check these twice. Formatting the wrong one deletes macOS.
6. Make your user account and let it install.
7. Take out the USB drive and restart.

## 4. Fix what's broken after the install

1. Update everything:

   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

2. If the Mac skips rEFInd and goes straight to Ubuntu, [fix the boot order](Troubleshooting/rEFInd_BootOrder_Reset.md).
3. Get the built-in keyboard and trackpad working with the [`apple-bce` driver](Troubleshooting/T2_Keyboard_Trackpad_Fix.md).
4. For Wi-Fi, follow the [t2linux Wi-Fi guide](https://wiki.t2linux.org/guides/wifi-bluetooth/).

## 5. Turn SIP back on

SIP only needs to be off while you're installing rEFInd. When you're done changing the EFI partition, go back into Recovery, open Terminal, and run:

```bash
csrutil enable
```

Leave Secure Boot on No Security for as long as you want to boot Ubuntu. Medium Security only runs systems Apple has signed.

## Check that it worked

- rEFInd shows up when you turn the Mac on
- macOS boots
- Ubuntu boots
- Keyboard, trackpad, and internet work in Ubuntu
