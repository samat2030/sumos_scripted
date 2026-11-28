# Open design questions

This document tracks decisions that are still required. Accepted decisions are recorded in the relevant subsystem documents and should not be reopened without a concrete reason.

## Kernel and task model

- [ ] Define the exact distinction between process, thread and kernel task.
- [ ] Decide whether each user thread maps one-to-one to a kernel task in the first ABI.
- [ ] Define task states, priority range, affinity, preemption and blocking semantics.
- [ ] Specify the kernel worker/work-queue model.

## Dynamic native extensions

- [ ] Define native extension binary format and relocation rules.
- [ ] Define the stable native driver ABI and version negotiation.
- [ ] Decide whether kernel extensions and user-space native drivers use separate formats.
- [ ] Define dependency resolution, rollback and safe unload guarantees.
- [ ] Define what happens when a native extension faults.

## Machine Manager

- [ ] Define device identity and matching rules.
- [ ] Define resource-handle types and rights.
- [ ] Define MMIO cache attributes and I/O-port policy.
- [ ] Define DMA ownership, IOMMU domains and fallback behavior without an IOMMU.
- [ ] Define interrupt registration and deferred work semantics.

## Memory

- [ ] Define kernel/user virtual address layout.
- [ ] Choose physical-memory allocator and kernel heap strategy.
- [ ] Define per-process memory limits and OOM behavior.
- [ ] Decide swap support and huge-page policy.
- [ ] Define shared-memory object lifecycle.

## VFS and filesystems

- [ ] Define VFS object model and filesystem-driver ABI.
- [ ] Select the first writable on-disk filesystem.
- [ ] Decide whether the initial ext2-like design must be ext2 on-disk compatible.
- [ ] Define mount namespaces, permissions, links and crash consistency.
- [ ] Define block cache and writeback behavior.

## Networking

- [ ] Select initial protocol set (IPv4, IPv6, TCP, UDP, ARP/NDP).
- [ ] Define network-device registration and interface activation APIs.
- [ ] Define socket ABI and packet-buffer ownership.
- [ ] Decide firewall/filtering hooks.
- [ ] Define which startup scripts configure loopback and physical interfaces.

## Runtimes

- [ ] Select implementation/version strategy for each runner.
- [ ] Define runner-to-kernel IPC and syscall bridge.
- [ ] Define module/package search paths and package format.
- [ ] Define runtime resource limits and sandbox profiles.
- [ ] Decide whether WASM AOT artifacts use a custom format or a standard toolchain output.
- [ ] Define supported Python bytecode versions and cache compatibility rules for `.pyc`.

## Initramfs and startup

- [ ] Define exact archive root layout and path rules.
- [ ] Define how BIOS and UEFI boot paths locate and pass the same initramfs.
- [ ] Define init candidate selection and multiple-candidate behavior.
- [ ] Define runner bootstrap and how the kernel starts the matching runner.
- [ ] Define missing-init, missing-runner and init-crash recovery behavior.
- [ ] Define initramfs integrity verification and trust policy.

## Boot and platform

- [ ] Define common BootInfo binary layout and versioning.
- [ ] Define BIOS stage layout and disk format.
- [ ] Define UEFI loader responsibilities and runtime-service policy.
- [ ] Define ACPI, APIC and SMP initialization requirements.

## POSIX and LXT

- [ ] Select the POSIX target edition and conformance profile.
- [ ] Select libc and its native syscall backend.
- [ ] Select the first Linux kernel ABI profile for LXT.
- [ ] Define LXT module isolation and privileged-instruction policy.
- [ ] Define the initial LXT test-driver set.

## Project engineering

- [ ] Select project license.
- [ ] Define build system, compiler versions and cross-toolchain.
- [ ] Define automated tests and QEMU configurations.
- [ ] Define milestone criteria for the first bootable image.
