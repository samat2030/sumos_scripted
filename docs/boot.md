# Boot and platform support

**Status:** x86-64, Legacy BIOS and UEFI targets accepted; shared boot protocol proposed.

## Firmware targets

SUMOS_scripted targets x86-64 machines with:
- Legacy BIOS boot;
- UEFI boot.

The firmware-specific stages should converge on a common kernel entry contract.

## Boot stages

The current intended flow is:

```text
Legacy BIOS boot path ----+
                          +--> kernel + BootInfo
UEFI boot path -----------+          |
                                     v
                         Load initramfs.tar.xz
                                     |
                                     v
                          Initialize kernel core
                                     |
                                     v
                         Find and launch init.*
                                     |
                                     v
                         Script-controlled startup
```

The archive is currently specified at `EFI/BOOT/initramfs.tar.xz`. The exact way the Legacy BIOS boot path locates the same archive must be defined in the boot-medium layout; the path must not be interpreted as requiring BIOS firmware to understand EFI filesystem paths.

## BootInfo

A common BootInfo structure should describe, at minimum:
- memory map;
- memory-map ownership and type information;
- ACPI RSDP pointer;
- boot command line;
- boot device information;
- framebuffer information when available;
- initramfs location, size and archive format;
- firmware mode and relevant runtime-service information;
- CPU/platform feature data collected by the loader.

The exact binary layout, versioning and pointer validity rules are open.

## Kernel initialization

The kernel should validate BootInfo before using it, initialize early serial/logging output, establish page tables and CPU state, initialize interrupt handling, discover CPUs and platform devices, initialize the VFS/initramfs view and start the first runtime task.

The supported init entries include source and compiled forms: `.nut`/`.bnut` for Squirrel and `.lua`/`.luac` for Lua. `.bnut` and `.luac` are bytecode formats. `.pyc` is Python bytecode; its version and cache compatibility rules remain to be specified.

The kernel does not need to hard-code one language runtime as the system init. It identifies the selected `init.*` entry point and starts its matching runner.

## UEFI runtime services

Whether the kernel retains access to UEFI runtime services after boot is not decided. If retained, the memory map and virtual-address transition requirements must be specified.
