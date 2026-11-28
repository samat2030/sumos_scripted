# Initramfs and system entry point

**Status:** initramfs-based script startup and listed entry extensions accepted; archive layout and selection rules proposed.

## Initial archive

The initial userspace environment is provided as:

```text
EFI/
└── BOOT/
    └── initramfs.tar.xz
```

The archive is a compressed TAR initramfs. The bootloader makes it available to the kernel and describes its location and size in BootInfo.

The path above defines the intended location on the boot medium. Legacy BIOS boot stages must locate and load the archive using the BIOS boot implementation; BIOS firmware itself does not interpret EFI paths.

## Init entry point

The system starts from a script entry point inside the archive:

```text
init.bnut
init.nut
init.wasm
init.py
init.pyc
init.lua
init.luac
init.js
```

Each extension selects its matching runner:

| Entry | Runner |
|---|---|
| `init.bnut` | `sq_runner` (Squirrel bytecode) |
| `init.nut` | `sq_runner` (Squirrel source) |
| `init.wasm` | `wasm_runner` |
| `init.py` | `py_runner` (Python source) |
| `init.pyc` | `py_runner` (Python bytecode) |
| `init.lua` | `lua_runner` (Lua source) |
| `init.luac` | `lua_runner` (Lua bytecode) |
| `init.js` | `js_runner` |

The kernel's startup mechanism must be able to start the selected runner before the rest of the user-space system exists. This creates an early-boot dependency: the required runner executable, its essential runtime dependencies and the init script must all be available from the initramfs or from kernel-provided facilities.

## Startup responsibilities

The init script is the system's first high-level startup authority. It may:
- mount or prepare persistent filesystems;
- load and configure drivers;
- initialize selected services;
- configure network interfaces (none are automatically brought up);
- start shells, login managers or other system processes;
- decide recovery or fallback behavior.

The kernel remains responsible for enforcing permissions, managing tasks and providing the underlying VFS, network stack, IPC and hardware-resource interfaces.

## Archive layout proposal

A possible initial layout is:

```text
/
├── init.<extension>
├── bin/
│   └── <runner executables>
├── lib/
│   └── <essential runtime libraries>
├── drivers/
├── dev/
├── proc/
├── sys/
└── etc/
    └── <early boot configuration>
```

This is illustrative, not a frozen filesystem hierarchy. The final archive layout must account for the fact that the selected runner is needed before ordinary persistent filesystems are mounted.

## Failure behavior to define

The system specification still needs explicit behavior for:
- no init entry point;
- multiple init candidates;
- unsupported extension;
- missing or damaged runner;
- script syntax/runtime failure;
- init process exit or crash;
- emergency shell or recovery mode;
- archive decompression or integrity failure.

The archive should eventually support integrity verification and a defined trust policy.
