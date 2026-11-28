# Architecture overview

**Status:** mixed accepted decisions and proposals.

## Project identity

SUMOS_scripted is an independent operating system for x86-64. It belongs to the SUMOS project family but is not based on Linux.

The system combines a native kernel with a dynamic extension model. Kernel mechanisms and privileged hardware control remain native. Native extensions can be loaded and unloaded dynamically. Script runtimes provide an additional way to implement drivers and system components without turning every script into kernel code.

## Architectural layers

```text
+---------------------------------------------------------+
| Applications, shells, system scripts                    |
+---------------------------------------------------------+
| Runners and language environments                        |
| Squirrel | Python | Lua | JavaScript | WebAssembly       |
+---------------------------------------------------------+
| Native SUMOS API | POSIX compatibility API               |
+---------------------------------------------------------+
| Kernel                                                 |
|  Scheduler | Processes | Memory | IPC | VFS             |
|  Network stack | Security | Native driver framework     |
|  Machine Manager | Interrupts | Syscalls                 |
+---------------------------------------------------------+
| x86-64 hardware, firmware and devices                    |
+---------------------------------------------------------+
```

## Accepted architectural decisions

- Target architecture: x86-64.
- Firmware boot modes: Legacy BIOS and UEFI.
- Initial system archive: `EFI/BOOT/initramfs.tar.xz`.
- Startup entry point: a script named `init` with a supported runtime extension, selected from the initramfs.
- Supported entry extensions: `.bnut`, `.nut`, `.wasm`, `.py`, `.bpy`, `.lua` and `.js`.
- Kernel style: hybrid, consisting of a native core and dynamically loadable native extensions.
- Driver deployment: both isolated driver processes and multiple cooperating drivers hosted in one process must be possible.
- Scheduler contract: the kernel scheduler schedules tasks. Coroutines, goroutines, GILs and similar abstractions are implemented above that layer by runtimes or libraries.
- VFS: kernel subsystem, with filesystem implementations connected through a driver interface.
- Networking: network stack in the kernel. Interfaces and network configuration are not automatically brought up; startup is controlled by system scripts.
- Memory: x86-64 paging, kernel/user isolation, COW, shared memory, ASLR, NX/W^X and IOMMU support are design requirements.
- Compatibility: own native ABI plus a POSIX compatibility layer.
- Native driver hot-unload and replacement are desired, subject to safe lifecycle rules.

## Design boundaries

### Kernel

Owns privileged mechanisms: task scheduling, address spaces, interrupt handling, memory management, IPC primitives, VFS core, network stack, security enforcement, syscall dispatch and hardware-resource mediation.

### Initial system process

The kernel loads the initramfs and starts the matching runtime for its `init.*` entry point. The init script is responsible for orchestrating the rest of system startup. A separate mandatory native init program is not part of the current design.

### Runners

Host language runtimes and provide language-specific execution environments. They may implement higher-level scheduling and concurrency abstractions. A runner is not automatically trusted merely because it is part of the system image.

### Machine Manager

Mediates access to hardware resources. Drivers request explicit capabilities/handles for device resources instead of receiving unrestricted access to all physical memory and ports.

### Compatibility layers

POSIX and LXT are compatibility layers with explicit scope and versioning. Neither should silently redefine the native SUMOS ABI.

## Design rule

Every subsystem specification must distinguish:
- what the kernel guarantees;
- what a user-space service or runner implements;
- what a driver implements;
- what is optional or architecture-specific;
- what is not yet decided.
