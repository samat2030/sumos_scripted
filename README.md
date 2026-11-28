# SUMOS_scripted

**SUMOS_scripted** is an independent x86-64 operating system project in the SUMOS family. It is not a Linux distribution.

> **Status:** architecture and specification phase. The design described here is not yet an implemented or stable ABI.

## Goals

- Boot on x86-64 through Legacy BIOS and UEFI.
- Use a hybrid kernel: a native core with dynamically loadable native extensions.
- Support native drivers and script-based system components.
- Use Squirrel as the primary language for script drivers and system extensions.
- Provide Python, Lua, JavaScript and WebAssembly runners.
- Keep ordinary language APIs separate from the privileged `sumos` API.
- Keep VFS and the network stack in the kernel.
- Provide a POSIX compatibility layer alongside the native SUMOS ABI.
- Offer an optional LXT compatibility runtime for selected Linux kernel modules.

## High-level architecture

```text
Applications and system scripts
        |
Language runners: Squirrel / Python / Lua / JavaScript / WASM
        |
Native SUMOS ABI + POSIX compatibility layer
        |
Kernel
  |-- Task scheduler
  |-- Memory, process and thread management
  |-- IPC and synchronization primitives
  |-- VFS
  |-- Network stack
  |-- Security and capabilities
  |-- Machine Manager
  |-- Native driver framework
        |
x86-64 hardware
```

The kernel scheduler schedules **tasks**. Coroutines, goroutines, GILs and other language-level execution models belong to runtimes and libraries unless a runtime deliberately maps them to separate kernel tasks.

## Runtimes

| Runtime | Intended role |
|---|---|
| `sq_runner` | Primary environment for system extensions and script drivers |
| `py_runner` | Python runtime with normal Python standard-library behavior |
| `lua_runner` | Lua runtime |
| `js_runner` | JavaScript runtime with a Node.js-like API |
| `wasm_runner` | WebAssembly interpreter and/or AOT execution |

The privileged `sumos` module is a separate, permission-controlled interface intended for SUMOS drivers and internal system components. It is not a replacement for standard language modules.

## Documentation

See [docs/README.md](docs/README.md) for the specification index.

## Design principles

1. Native core, dynamically loadable native extensions.
2. Explicit capabilities and scoped hardware-resource handles.
3. Language standard APIs remain separate from privileged SUMOS APIs.
4. VFS and the network stack are kernel subsystems.
5. Compatibility is provided through explicit, versioned layers.
6. Interfaces remain proposals until explicitly marked stable.

## Current non-goals

- Being a Linux distribution.
- Running a separate Linux kernel as a guest.
- Guaranteeing arbitrary Linux `.ko` compatibility without a matching LXT ABI profile.
- Giving scripts unrestricted physical-memory or device access.

## License

The project license has not yet been selected.
