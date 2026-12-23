# The keyboard and trackpad didn't work in Ubuntu

November 2, 2025

Ubuntu booted, but the built-in keyboard and trackpad did nothing. Only USB ones worked.

## Why

On a T2 Mac, the keyboard and trackpad go through the T2 chip. Linux needs a driver called `apple-bce` to talk to it, and the standard Ubuntu kernel doesn't include it.

## Fix

1. Plug in a USB keyboard and mouse.
2. Get online with Ethernet or USB tethering.
3. Install `apple-bce`. The [t2linux post-install guide](https://wiki.t2linux.org/guides/postinstall/) has the current steps for Ubuntu, and the driver's code is at [t2linux/apple-bce-drv](https://github.com/t2linux/apple-bce-drv).
4. Restart and check that it loaded:

   ```bash
   lsmod | grep bce
   ```

   You should see `apple_bce`.

I didn't save a screenshot of this one.
