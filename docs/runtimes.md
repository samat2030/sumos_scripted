# Language runtimes and system scripting

**Status:** selected runtimes, init entry extensions and privilege separation accepted; detailed runner ABI proposed.

## Runners

Planned runtime components:

| Runner | Language | Init entry point |
|---|---|---|
| `sq_runner` | Squirrel | `init.bnut`, `init.nut` |
| `py_runner` | Python | `init.py`, `init.pyc` (source / bytecode) |
| `lua_runner` | Lua | `init.lua`, `init.luac` |
| `js_runner` | JavaScript | `init.js` |
| `wasm_runner` | WebAssembly | `init.wasm` |

These names are provisional executable/component names. `.nut` and `.lua` are source files; `.bnut` is Squirrel bytecode and `.luac` is Lua bytecode. `.pyc` is Python bytecode; its version and cache compatibility rules remain to be specified.

## Init entry point

The initial system script is stored in the initramfs archive. The kernel or an early startup component identifies the supported `init.*` entry point and starts the corresponding runner. The selected init script then orchestrates system startup.

The accepted extension set is:
- `init.bnut`;
- `init.nut`;
- `init.wasm`;
- `init.py`;
- `init.pyc`;
- `init.lua`;
- `init.js`.

The archive should contain one unambiguous active init entry point. Behavior when multiple candidates exist, when none exists, or when the selected runner is unavailable must be specified.

## Standard APIs versus SUMOS API

A language's standard API remains available according to that language's runtime implementation. Examples include Python's `os`, `sys`, `pathlib`, `json`, `threading`, `asyncio` and `io`; JavaScript's Node.js-like `fs`, `path`, `process`, `events` and `net`; and ordinary Lua libraries.

The privileged `sumos` API is separate. It exists for SUMOS drivers and internal system components, not as a mandatory replacement for standard language modules.

If a context lacks permission to use `sumos`, importing it should behave as if the module does not exist (for example, Python `ModuleNotFoundError` or the language-equivalent missing-module error). The same authorization must be enforced by every privileged object and handle after import; hiding the module alone is not a security boundary.

## Squirrel libraries

Squirrel may import ordinary libraries, for example:

```squirrel
import "sdl/sdl3.nut";
```

Such a library may be a script wrapper that communicates with a system service through sockets or IPC. The implementation behind the wrapper may be native, hosted by another runtime, or provided through a compatibility subsystem. Importing an ordinary library does not grant it SUMOS privileges.

## Execution and concurrency

Runners own language-specific scheduling abstractions such as coroutines, goroutines, event loops, GILs and green threads. The kernel scheduler only schedules kernel tasks.

Runners should define:
- module search and package resolution;
- process and runtime initialization;
- memory and CPU accounting;
- cancellation and shutdown;
- IPC bindings;
- error and exception propagation;
- native extension policy;
- crash containment and diagnostics.

## WebAssembly

WASM execution may use interpretation or AOT compilation. A custom AOT artifact format is not yet selected. WASM modules must receive explicit imports/capabilities and must not inherit privileged access implicitly.
