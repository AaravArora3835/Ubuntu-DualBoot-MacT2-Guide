# Changelog

## 2026-12-22

- Rewrote all the docs in plainer language.
- Fixed details that didn't match my own screenshots:
  - The SSD is 256 GB. The docs said 512 GB.
  - macOS was 12.6.1 Monterey. The docs said Ventura.
  - rEFInd was 0.14.2. The docs said 0.14.0.2.
  - The Ubuntu partition is 119 GB. The docs said about 70 GB.
  - I used Manual installation. The guide said "Install alongside macOS."
  - The firmware password was off. The docs said it was on.
- Removed the claim that Wi-Fi worked in Ubuntu. My network screenshot only shows Ethernet.
- Removed the `firmware-b43-installer` step. That package is for older Broadcom cards.
- Replaced the `apple-bce` install commands with links to t2linux, because the repo they cloned from doesn't open.
- Removed the claim that Secure Boot and SIP had been turned back on.
- Removed the advice to use Medium Security, since Ubuntu won't boot with it.
- Listed all 24 screenshots and removed links to three that were never uploaded.

## 2025-11-02

- Installed Ubuntu 24.04.3 next to macOS.
- Added the guide, the reflection, and the install screenshots.
- Added notes on the boot order and the keyboard and trackpad.

## 2025-10-31

- Turned off SIP and installed rEFInd.
- Flashed the USB installer.
- Added notes on SIP, Secure Boot, and the USB drive not showing up.

## 2025-10-30

- Started the repo.
- Set Secure Boot to No Security and allowed external boot.
