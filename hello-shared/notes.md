# L1 Homework — Notes

## Toolchain
- Host: Linux x86_64
- Target: AArch64 Linux (glibc)
- Toolchain: Bootlin `aarch64--glibc--stable-2026.08-1` (GCC 15.3.0)
- `CROSS_COMPILE`: `aarch64-linux-`

## Commands Used
```bash
export PATH="/home/divine/toolchains/aarch64--glibc--stable-2026.08-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-

make clean
make

file hello libmessage.so
aarch64-linux-readelf -d hello | grep -E 'NEEDED|RPATH|RUNPATH'
aarch64-linux-readelf -d libmessage.so | grep -E 'NEEDED|SONAME'
aarch64-linux-readelf --dyn-syms hello | grep -E 'print_message|puts|printf'
aarch64-linux-readelf --dyn-syms libmessage.so | grep -E 'print_message|puts|printf'
```

## Architecture Check (`file`)
```text
hello:         ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, with debug_info, not stripped
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, with debug_info, not stripped
```

## Dynamic Linkage (`readelf`)

Dependencies and RPATH/SONAME:
```text
# hello
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]

# libmessage.so
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000e (SONAME)             Library soname: [libmessage.so]
```

Symbols:
```text
# hello
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message

# libmessage.so
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
     8: 00000000000005e0    32 FUNC    GLOBAL DEFAULT   11 print_message
```
`hello` expects `print_message` from `libmessage.so`. `libmessage.so` exports `print_message` and calls `puts` from `libc.so.6` (GCC optimized `printf` with a plain string and `\n` into `puts`).

## Design Choices
- **Why `-fPIC`:** Shared libraries can be loaded at different memory addresses in each process, so the code needs to use relative addressing instead of hardcoded addresses.
- **Why host build != host run:** The cross-compiler runs on x86_64 but outputs AArch64 instructions linked against the AArch64 loader (`/lib/ld-linux-aarch64.so.1`). The x86_64 host cannot run it natively.
- **Why `$ORIGIN` over `LD_LIBRARY_PATH`:** Setting `-Wl,-rpath,'$ORIGIN'` tells the loader to look for `libmessage.so` in the same folder as `hello`, so it runs without needing `LD_LIBRARY_PATH` set every time.

## Issues Faced
- Running `./hello` directly on the host gave `aarch64-binfmt-P: Could not open '/lib/ld-linux-aarch64.so.1'` instead of an exec format error because `binfmt_misc` handed it to QEMU without the Bootlin sysroot.
- Initially ran `qemu-system-aarch64` (which asked for `-machine`) before switching to `qemu-aarch64` with `-L $(aarch64-linux-gcc -print-sysroot)`.
- Added `\n` to `printf` to get rid of the trailing `%` in Zsh.
- Setting `CROSS_COMPILE=aarch64-linux-gnu-` failed with `command not found` because the Bootlin toolchain uses the `aarch64-linux-` prefix. Fixed by exporting `CROSS_COMPILE=aarch64-linux-`.

## Target Run 
- Physical hardware: Skipped
- Tested with QEMU user-mode:
  ```bash
  qemu-aarch64 -L $(aarch64-linux-gcc -print-sysroot) ./hello
    Output: Hello from a shared library!
  ```