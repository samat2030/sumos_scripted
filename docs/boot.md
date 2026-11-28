# Boot and platform support

**Status:** x86-64, Legacy BIOS and UEFI targets accepted; boot protocol proposed.

## Firmware targets

SUMOS_scripted targets x86-64 machines with:
- Legacy BIOS boot;
- UEFI boot.

The firmware-specific stages should converge on a common kernel entry contract.

## Boot stages

A proposed flow:

```text
Legacy BIOS -> BIOS boot stages --+
                                  +--> common BootInfo --> kernel entry
UEFI -> EFI application ---------+
```

The bootloader is responsible for collecting platform information and preparing the environment required by the kernel.

## BootInfo

A common BootInfo structure should describe, at minimum:
- memory map;
- memory-map ownership and type information;
- ACPI RSDP pointer;
- boot command line;
- boot device information;
- framebuffer information when available;
- initramfs location and size;
- firmware mode and relevant runtime-service information;
- CPU/platform feature data collected by the loader.

The exact binary layout, versioning and pointer validity rules are open.

## Kernel initialization

The kernel should validate BootInfo before using it, initialize early serial/logging output, establish page tables and CPU state, initialize interrupt handling, discover CPUs and platform devices, and then start the initial task and system startup sequence.

## UEFI runtime services

Whether the kernel retains access to UEFI runtime services after boot is not decided. If retained, the memory map and virtual-address transition requirements must be specified.
