# Ubuntu 24.04 on a MacBook Pro with a T2 chip

I put Ubuntu 24.04.3 LTS next to macOS on a 2019 13" MacBook Pro. The Mac still boots macOS, and I pick between the two at startup with rEFInd. I did it between October 30 and November 2, 2025, because I wanted Linux running directly on a laptop for security labs instead of in a VM.

The T2 chip is what makes this annoying. Out of the box it won't boot Linux, won't boot from a USB drive, and macOS won't let you write a boot manager to the EFI partition. This repo has the steps I followed, what broke, and how I got past it.

![rEFInd menu with macOS and Linux entries](Screenshots/2025-11-02_rEFInd_Boot_Manager.jpeg)

## What broke

| Problem | Why | Notes |
|---|---|---|
| Mac refused to boot the USB installer | T2 only allows Apple-signed systems by default | [Secure Boot](Troubleshooting/SecureBoot_Configuration_Error.md) |
| rEFInd wouldn't install | SIP blocks writes to the EFI partition | [SIP](Troubleshooting/SIP_Issue_and_Resolution.md) |
| USB installer didn't show up at startup | Drive needed to be flashed and plugged in again | [USB](Troubleshooting/USB_Not_Detected.md) |
| Mac skipped rEFInd and went straight to Ubuntu | Ubuntu's installer put GRUB first in the boot order | [Boot order](Troubleshooting/rEFInd_BootOrder_Reset.md) |
| Built-in keyboard and trackpad were dead in Ubuntu | They need the `apple-bce` driver, which stock Ubuntu doesn't have | [Keyboard and trackpad](Troubleshooting/T2_Keyboard_Trackpad_Fix.md) |

## The setup

| | |
|---|---|
| Laptop | 13" MacBook Pro, 2019, four Thunderbolt ports (MacBookPro15,2) |
| Processor | 2.4 GHz quad-core Intel Core i5 |
| Memory | 16 GB |
| Storage | 256 GB SSD: 132 GB for macOS, 119 GB for Ubuntu |
| macOS | 12.6.1 (Monterey) |
| Ubuntu | 24.04.3 LTS, kernel 6.14.0-27-generic |
| Boot manager | rEFInd 0.14.2 |

## Where it stands

- macOS and Ubuntu both show up in rEFInd.
- SIP and Secure Boot were still off as of November 2, 2025. Secure Boot has to stay off for Ubuntu to boot. SIP can go back on, and the steps are in the [guide](Guide.md#5-turn-sip-back-on).
- I was online through a USB Ethernet connection. Wi-Fi on this Mac needs firmware copied over from macOS, and I don't have a screenshot of it working. The [t2linux Wi-Fi guide](https://wiki.t2linux.org/guides/wifi-bluetooth/) covers it.

## What's in here

- [Guide.md](Guide.md): the steps, start to finish
- [Troubleshooting](Troubleshooting/): one page for each thing that broke
- [Resources](Resources/): hardware specs, firmware settings, downloads, and checksums
- [Screenshots](Screenshots/): 24 screenshots and photos from the install
- [Reflection.md](Reflection.md): what I learned and what I'd change

If you try this, back up macOS first. You're repartitioning the drive it lives on.
