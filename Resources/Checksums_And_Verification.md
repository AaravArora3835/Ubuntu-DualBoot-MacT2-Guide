# Checking the downloads

A checksum tells you the file you downloaded is the same one the developer published. It matters here because the installer gets full control of the laptop.

| File | How I checked it |
|---|---|
| Ubuntu ISO | SHA-256 against the one on Ubuntu's site |
| rEFInd zip | SHA-256 |
| balenaEtcher | macOS checked the developer's signature when I opened it |

```bash
shasum -a 256 ubuntu-24.04.3-desktop-amd64.iso
shasum -a 256 refind-bin-0.14.2.zip
```

I didn't save the output, so the hashes aren't in this repo. If you're following along, get the current ones from Ubuntu and rEFInd and compare them yourself.

Etcher also checks the USB drive after it finishes writing. [Screenshot of the finished flash](../Screenshots/2025-10-31_Etcher_Flash_Complete.jpg)
