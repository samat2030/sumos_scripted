# Language runtimes and system scripting

**Status:** selected runtimes and privilege separation accepted; detailed runner ABI proposed.

## Runners

Planned runtime components:

| Runner | Language | Role |
|---|---|---|
| `sq_runner` | Squirrel | Primary system-extension and script-driver runtime |
| `py_runner` | Python | General-purpose Python runtime |
| `lua_runner` | Lua | Lua runtime |
| `js_runner` | JavaScript | Node.js-like runtime environment |
| `wasm_runner` | WebAssembly | WASM interpreter and/or AOT execution |

These names are provisional executable/component names.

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
