# lavapipe test

A personal experiment: can [iDroid](https://github.com/tiann/iDroid) v0.10 draw iOS,
including Liquid Glass, on a phone whose GPU it does not support?

> **Unofficial and untested.** This is not the iDroid project and its authors do not
> support it. Please don't report problems with this build to them.

## The idea

My phone (realme 12x, Mali-G57 MC2) fails iDroid's GPU check. This swaps one graphics
driver in the official APK for **lavapipe**, a Vulkan driver from Mesa that runs on the
processor. Expect it to be very slow, if it works at all.

## Build it

1. Open the **Actions** tab.
2. Pick **iDroid with lavapipe (experimental)** and press **Run workflow**.
3. When it turns green, download **idroid-lavapipe** from that run.

The first run is slow because it builds LLVM.
Or you could just download it from the releases page.

## Install it

1. Uninstall the official iDroid. **This deletes the iOS set up inside it.**
2. Install `idroid-lavapipe.apk`.
3. Turn **CPU rendering** off.
4. Choose the **Turnip** graphics driver. In this build, that slot holds lavapipe.
5. Boot iOS and check that **Reduce Transparency** is off.

## Status

- [x] APK builds
- [x] GPU check passes
- [x] iOS boots
- [x] Liquid Glass shows up
- [ ] Optimized

## Screenshot

![iDroid running iOS with lavapipe](screenshot.jpg)

## Credits and license

- [iDroid](https://github.com/tiann/iDroid) by the iDroid authors, GPL-3.0-or-later.
- [Mesa](https://mesa3d.org) (lavapipe) and [LLVM](https://llvm.org), under their own licenses.

This repository contains no Apple software.
