# Tasks, processes, threads and concurrency

**Status:** task-only kernel scheduler is accepted; detailed semantics are open.

## Kernel task

The kernel scheduler knows and schedules one fundamental execution entity: a **task**. A task is the unit that can be dispatched onto a CPU and context-switched by the kernel.

The scheduler should not need to understand language-specific concepts such as:
- coroutines;
- goroutines;
- green threads;
- async/await futures;
- a runtime's GIL;
- language event loops.

These concepts are implemented above the kernel scheduler.

## Processes and threads

A process is a resource and protection container: address space, handles, credentials/capabilities and other process-wide state.

A thread is an execution context associated with a process. The exact mapping between a user-visible thread and a kernel task must be specified. The intended simple mapping is one schedulable kernel task per kernel-visible thread, but runtimes may multiplex many user-level execution units over fewer tasks.

## Runtime-managed concurrency

A runtime may implement:
- cooperative coroutines;
- work-stealing goroutine schedulers;
- event loops;
- green threads;
- a GIL or another runtime lock;
- thread pools;
- async I/O abstractions.

The kernel provides the lower-level primitives needed by these systems: tasks, synchronization, timers, IPC, shared memory and blocking operations.

A runtime may choose to create more kernel tasks for parallel execution. That is a runtime policy decision, not a scheduler feature.

## Driver hosting

The system supports both isolated driver processes and multiple cooperating drivers within one host process. Each driver still needs an identity, declared dependencies, resource capabilities and lifecycle state, even when several drivers share a process.

## Open details

- Whether kernel task and user thread are one-to-one in the initial ABI.
- Task states, priorities, affinity and preemption rules.
- Cancellation, signals/notifications and task exit semantics.
- Whether user-level runtimes receive futex-like primitives.
- How a process hosting multiple drivers isolates faults between those drivers.
