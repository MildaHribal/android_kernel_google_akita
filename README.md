# Sultan kernel for the Pixel 8a (akita)

This is the Sultan kernel ported to the Pixel 8a. The original supports the Pixel 7, 8 and 9 series, but not the 8a.

It is based on the `17.0.0-cp4a` branch of [Ante0's fork](https://github.com/Ante0/android_kernel_google_tensynos), which follows [kerneltoast's Sultan kernel](https://github.com/kerneltoast/android_kernel_google_tensynos) and adds the changes needed for Android 17 QPR2.

- Linux 6.1.145, Android 17 (tested on CP4A.261105.040.A1)
- KernelSU-Next and SUSFS built in
- Everything is built into the kernel image, there are no loadable modules

## What I changed for the 8a

The 8a uses the same Tensor G3 as the Pixel 8, so most of the kernel works as it is. The differences are in the parts around it:

- **Board option.** `CONFIG_BOARD_GOOGLE_AKITA` in the zuma Kconfig picks the 8a drivers. The Pixel 8 stays the default.
- **Display.** Builds the 8a panel drivers (`ak3a`, `ak3b`) instead of the Pixel 8 ones.
- **WiFi.** The 8a has a bcm4383 instead of the bcm4398. The driver was already in the tree, but had to be changed to build into the kernel. I also carried over the changes Sultan made to the bcm4398 driver.
- **Audio.** Adds the tas256x amplifier driver.
- **Left out.** The FTS touch and UWB drivers, because the 8a doesn't have that hardware.
- **Config.** `akita_defconfig` is `zuma_defconfig` with the changes above and MGLRU turned on.

My first build was based on the older `17.0.0-cp2a` branch and booted to a black screen. It looked like a display problem, but the cause was memory management: Android 17 QPR2 needs PSI, and without it `lmkd` keeps crashing and SystemUI never starts. The `cp4a` branch already has this fixed.

## Status

I use it on my own 8a, which has the `ak3b` panel. Display, touch, WiFi, LTE, VoLTE, cameras and root work. I haven't been able to test the `ak3a` panel.

Idle battery drain on my phone is high. It was just as high with the kernel I used before, and I haven't found the cause yet.

## Building

You need an aarch64 GCC. I use the 14.2.0 nolibc build from [kernel.org](https://mirrors.edge.kernel.org/pub/tools/crosstool/).

```sh
export ARCH=arm64 CROSS_COMPILE=aarch64-linux-
make O=out akita_defconfig
make O=out -j$(nproc)
cat out/google-devices/zuma/dts/*.dtb > dtb
```

The kernel ends up in `out/arch/arm64/boot/Image.lz4`.

## Installing

You need an unlocked bootloader. Back up your current `boot` and `vendor_kernel_boot` first.

Take `boot.img` and `vendor_kernel_boot.img` from the [factory image](https://developers.google.com/android/images) that matches your build. With magiskboot, replace the kernel in `boot.img` with `Image.lz4` and the dtb in `vendor_kernel_boot.img` with the `dtb` file from above. Then flash both:

```sh
fastboot flash boot boot.img
fastboot flash vendor_kernel_boot vendor_kernel_boot.img
```

Leave `dtbo` stock. To go back, flash the original two images.

For root, install a KernelSU-Next manager built from the `dev` branch. The 3.4.2 release doesn't match the KernelSU version in this kernel, and modules won't load with it.

Flash at your own risk.

## Credits

- [kerneltoast](https://github.com/kerneltoast/android_kernel_google_tensynos) (Sultan Alsawaf) for the Sultan kernel
- [Ante0](https://github.com/Ante0/android_kernel_google_tensynos) for the Android 17 branch and the [KernelSU patches](https://github.com/Ante0/kernel_patches)
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) by simonpunk
- [NoMount](https://github.com/maxsteeel/nomount) by maxsteeel
- [LeeGarChat](https://github.com/leegarchat/twrp_device_google_pixels) for the OTG host shim

The kernel is licensed under GPL-2.0, see [COPYING](COPYING).
