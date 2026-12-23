# Hardware

| | |
|---|---|
| Model | 13" MacBook Pro, 2019, four Thunderbolt 3 ports (MacBookPro15,2) |
| Processor | 2.4 GHz quad-core Intel Core i5, 8th generation |
| Memory | 16 GB LPDDR3, 2133 MHz |
| Graphics | Intel Iris Plus 655 |
| Security chip | Apple T2 |
| Storage | 256 GB Apple SSD (AP0256M) |
| Wi-Fi | Broadcom BCM4364 |
| macOS | 12.6.1 (Monterey) |

## How the drive is split

There was about 130 GB available before I started. Afterward:

| Partition | Size | Used for |
|---|---|---|
| `nvme0n1p1` | Small | EFI, shared by both systems |
| `nvme0n1p2` | 132 GB | macOS (APFS) |
| `nvme0n1p3` | 119 GB | Ubuntu (ext4) |

Before: [Disk Utility on October 30](../Screenshots/2025-10-30_DiskUtility_Layout.jpg). After: [Disk Utility on November 2](../Screenshots/2025-11-02_Mac_DiskUtility_Final_Partitions.jpeg).

## What the T2 chip gets in the way of

- Booting anything Apple hasn't signed, until you change Secure Boot
- Booting from USB, until you allow external media
- The built-in keyboard and trackpad, which go through the T2 and need the `apple-bce` driver in Linux

Wi-Fi is a separate problem. The BCM4364 needs firmware from macOS that Ubuntu doesn't come with. See the [t2linux guide](https://wiki.t2linux.org/guides/wifi-bluetooth/).
