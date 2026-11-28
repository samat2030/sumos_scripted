# LXT — Linux Translator

**Status:** optional compatibility subsystem; architecture selected, ABI scope open.

## Purpose

LXT is an API compatibility runtime intended to load selected original Linux x86-64 ELF kernel modules (`.ko`) and execute their machine code directly on the CPU.

LXT does not boot or run a separate Linux kernel. It also does not translate Linux modules into WebAssembly.

## Core approach

LXT must provide a compatibility implementation of the Linux kernel interfaces required by a selected module and ABI profile, backed by SUMOS kernel services and the Machine Manager.

Expected components include:
- ELF64 module loader;
- relocations and symbol resolution;
- dependency handling;
- module init/exit lifecycle;
- Linux kernel symbol compatibility;
- memory allocation and mapping semantics;
- synchronization and atomic operations;
- scheduler and work-queue compatibility;
- PCI device model integration;
- IRQ and DMA compatibility;
- VFS, networking and device-model adapters where needed.

## ABI profiles

Linux kernel internals are not a stable cross-version module ABI. LXT therefore needs explicit compatibility profiles, such as a selected Linux 6.x build/configuration profile. Compatibility must be tested against exact headers, configuration, compiler assumptions and module build outputs.

A module built against ordinary Linux headers is not automatically compatible. DKMS support would require LXT-compatible headers and a compatible build environment.

## Isolation and safety

Linux module code executes native machine instructions and must be treated as privileged native code. LXT needs a controlled execution boundary, strict resource mediation and a defined policy for privileged instructions, interrupts, DMA and memory access. Ordinary process MMU isolation alone does not make an arbitrary kernel module safe.

## NVIDIA and complex drivers

Complex driver stacks may consist of several kernel modules and matching user-space libraries and firmware. Supporting one module does not imply support for the entire driver stack.

## Scope

LXT is a major optional subsystem, not a prerequisite for the first bootable kernel. Its supported Linux ABI profiles and driver list must be documented and tested explicitly.
