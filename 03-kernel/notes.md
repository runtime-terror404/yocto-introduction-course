# L3 homework: Linux kernel build for Raspberry Pi 4

## Build summary

- Source tree: `https://github.com/raspberrypi/linux.git`, branch `rpi-6.18.y` (shallow clone)
- Commit: `ffa063910` (`regulator: edatec-panel-regulator: Switch backlight off when it is off`)
- Base config: `arch/arm64/configs/bcm2711_defconfig`
- Local version: `CONFIG_LOCALVERSION="-v8-dibyendu"`
- Kernel release: `6.18.70-v8-dibyendu+`
- Toolchain: Bootlin AArch64 (`aarch64-linux-gcc` 15.3.0, GNU Binutils 2.45.1)
- Build time: 14m 29s
- Image check: `arch/arm64/boot/Image: Linux kernel ARM64 boot executable Image, little-endian, 4K pages`
- Image SHA-256: `290e725acf82e21b2f8636d5bab0c1c91e5050858a7fb47884f4681d49463a38`
- Verification target: QEMU 11.1.4 (`-M virt`, `cortex-a72`, 1 GiB RAM) with a static ARM64 BusyBox initramfs

## Captured outputs

`uname -a`:
```text
Linux (none) 6.18.70-v8-dibyendu+ #1 SMP PREEMPT Wed Dec 23 23:28:57 IST 2026 aarch64 GNU/Linux
```

`cat /proc/version`:
```text
Linux version 6.18.70-v8-dibyendu+ (divine@divine) (aarch64-linux-gcc.br_real (toolchains.bootlin.com 2026.08-1) 15.3.0, GNU ld (GNU Binutils) 2.45.1) #1 SMP PREEMPT Wed Dec 23 23:28:57 IST 2026
```

`cat /proc/cmdline`:
```text
console=ttyAMA0 rdinit=/init
```

The full boot log from timestamp `0.000000` through the shell prompt is in `boot.log`. The kernel unpacked the initramfs and started `/init` at `1.618764` s.

## Checkpoints

### 1. Kernel source

The Raspberry Pi 4 needs the downstream `raspberrypi/linux` tree. Mainline Linux lacks several Pi-specific drivers and device-tree overlays, and mainline `arm64` only ships one generic `defconfig` for all SoCs. The downstream tree provides `bcm2711_defconfig` and the matching Broadcom device-tree sources.

I cloned the assigned `rpi-6.18.y` branch with `--depth=1`:

```bash
git clone --depth=1 --branch rpi-6.18.y [https://github.com/raspberrypi/linux.git](https://github.com/raspberrypi/linux.git) rpi-linux
```

### 2. Configuration and personal marker

`make bcm2711_defconfig` reads `arch/arm64/configs/bcm2711_defconfig` and expands it into a full `.config` with all Kconfig dependencies resolved.

`CONFIG_LOCALVERSION` in `bcm2711_defconfig` is already set to `-v8`. Setting it replaces the string completely, so I kept `-v8` and appended my name:

```bash
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-

make bcm2711_defconfig
./scripts/config --set-str CONFIG_LOCALVERSION "-v8-dibyendu"
make prepare
make -s kernelrelease
```

Running `make prepare` and `make -s kernelrelease` took a few seconds and printed `6.18.70-v8-dibyendu+`. That confirmed the configuration and version marker before I started the full compile. (`make savedefconfig` can also distil `.config` back to a short `defconfig` diff if the config needs to be committed.)

### 3. Cross-compilation and deliverables

Cross-compiling for the RPi 4 requires `ARCH=arm64` and `CROSS_COMPILE=aarch64-linux-` (the prefix of the Bootlin toolchain).

```bash
make -j"$(nproc)" Image modules dtbs
```

The build produces three runtime deliverables:
- Bootable arm64 kernel image at `arch/arm64/boot/Image` (the Pi firmware expects it as `kernel8.img` when booting without U-Boot).
- Loadable kernel modules (`*.ko`) across the build tree.
- Device tree blobs under `arch/arm64/boot/dts/broadcom/` (including `bcm2711-rpi-4-b.dtb`).

`vmlinux` in the tree root is the raw ELF binary with debug symbols for `gdb` and `objdump` and is never booted directly.

To verify the architecture without booting, I ran `file arch/arm64/boot/Image`, which printed `Linux kernel ARM64 boot executable Image, little-endian, 4K pages`.

### 4. SD card layout and deployment 

I do not have a physical Raspberry Pi 4 on hand, so checkpoint 5 was not run on an SD card.



### 5. Booting in QEMU

I booted the `bcm2711_defconfig` `Image` on QEMU `virt` instead of `raspi4b` because `raspi4b` has an output-only serial console in QEMU 11, so interactive commands cannot be run. On `virt`, the `serial0` Pi device-tree alias does not exist, so I passed `console=ttyAMA0` (the emulated PL011 UART at `0x9000000`).

To avoid a `VFS: Unable to mount root fs` panic and reach a shell, I cross-compiled a statically-linked ARM64 BusyBox (`1_36_1`), wrote a minimal `/init` script, and packed them into `initramfs.cpio.gz`:

```sh
#!/bin/sh
/bin/busybox mount -t proc none /proc
/bin/busybox mount -t sysfs none /sys
echo "--- Booted into minimal initramfs ---"
exec /bin/sh
```

I then booted the image with `-initrd` and captured the serial output:

```bash
qemu-system-aarch64 \
  -M virt \
  -cpu cortex-a72 \
  -m 1G \
  -kernel ~/toolchains/rpi-linux/arch/arm64/boot/Image \
  -initrd ~/toolchains/initramfs.cpio.gz \
  -append "console=ttyAMA0 rdinit=/init" \
  -nographic | tee boot.log
```

## What broke and how it was fixed

On the first QEMU boot, `/bin/busybox uname -a` worked, but `/bin/busybox cat /proc/version` and `/bin/busybox cat /proc/cmdline` failed with `No such file or directory`. The `/init` script ran `mount -t proc none /proc`, which failed because the minimal initramfs only had a symlink for `/bin/sh` pointing to `/bin/busybox`, with no `/bin/mount` symlink.

I changed `/init` to invoke BusyBox explicitly (`/bin/busybox mount -t proc none /proc` and `/bin/busybox mount -t sysfs none /sys`), repacked `initramfs.cpio.gz`, and rebooted. Both `/proc/version` and `/proc/cmdline` then returned the expected values immediately at the shell prompt.

