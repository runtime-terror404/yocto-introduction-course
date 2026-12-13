# L2 Homework — U-Boot Build from Source (Raspberry Pi 4)

## Build Environment & Target
- **Target board:** Raspberry Pi 4 Model B (BCM2711, 64-bit `arm64`)
- **U-Boot version:** `v2026.10` (`U-Boot 2026.10`, built `Dec 13 2026 - 22:50:24 +0530`)
- **Defconfig:** `rpi_arm64_defconfig`
- **Cross-compiler:** Bootlin AArch64 toolchain — `aarch64-linux-gcc` 15.3.0 (`toolchains.bootlin.com 2026.08-1`), `GNU ld` 2.45.1
- **Verification environment:** QEMU `11.1.4` (`-M raspi4b`) — used in place of physical RPi 4 hardware

---


## Commands Used

```bash
# Add the AArch64 toolchain bin directory to PATH if not already set:
# export PATH="/path/to/aarch64-toolchain/bin:$PATH"
export ARCH=arm64
export CROSS_COMPILE="${CROSS_COMPILE:-aarch64-linux-}"

# Clone U-Boot (shallow clone of release tag)
git clone --depth=1 --branch v2026.10 https://github.com/u-boot/u-boot.git
cd u-boot

# Configure and build out-of-tree
make O=build rpi_arm64_defconfig
cd build
make -j"$(nproc)"

# Verify generated artifacts
ls -lh build/u-boot.bin build/arch/arm/dts/bcm2711-rpi-4-b.dtb
```

---

## Verification (QEMU `raspi4b`)

Because physical Raspberry Pi 4 hardware was not available, `u-boot.bin` and `bcm2711-rpi-4-b.dtb` were verified on `qemu-system-aarch64` v11.1.4 using the `raspi4b` machine model.

```bash
qemu-system-aarch64 \
  -M raspi4b \
  -kernel build/u-boot.bin \
  -dtb build/arch/arm/dts/bcm2711-rpi-4-b.dtb \
  -display none \
  -serial null \
  -serial stdio | tee boot.log
```

### Observed Output (`boot.log`)
- U-Boot booted cleanly as `RPI 4 Model B (0xb03115)` with `960 MiB` DRAM and landed at the interactive `U-Boot>` prompt.
- `version` confirmed `U-Boot 2026.10` built with `aarch64-linux-gcc.br_real (toolchains.bootlin.com 2026.08-1) 15.3.0`.
- `bdinfo` confirmed `Build = 64-bit`, `devicetree = board`, and `fdt_blob = 0x000000003baf7ff0`.
- The `Card did not respond to voltage select! : -110` messages are expected because no SD card image was attached to QEMU.

---

## Hardware Boot Configuration (`config.txt`)

For flashing onto a physical RPi 4 FAT32 SD card alongside `start4.elf`, `fixup4.dat`, `bcm2711-rpi-4-b.dtb`, `u-boot.bin`, and `overlays/disable-bt.dtbo`, `config.txt` is included in this directory:

```ini
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```
