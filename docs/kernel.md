# Kernel architecture

**Status:** hybrid kernel is accepted; subsystem details are proposed.

## Kernel model

The kernel consists of a native core and dynamically loadable native extensions. Core mechanisms remain available independently of script runtimes. The design does not require every driver or service to execute in kernel mode.

The system must support both:
- isolated driver processes, each with its own protection boundary;
- multiple cooperating drivers hosted inside one process, sharing that process's address space and runtime.

The second model is an explicit hosting option, not a reason to remove per-driver permissions or lifecycle tracking.

## Core responsibilities

Proposed kernel responsibilities:

- x86-64 architecture layer and CPU initialization;
- GDT, IDT, TSS and exception/interrupt entry;
- syscall entry and dispatch;
- SMP initialization and CPU management;
- physical and virtual memory management;
- process address spaces and kernel task scheduling;
- IPC and low-level synchronization primitives;
- VFS core and file-descriptor infrastructure;
- network stack;
- security, capabilities and access checks;
- Machine Manager resource mediation;
- native driver loader and registry;
- kernel logging, panic and diagnostics.

## Privilege boundaries

The kernel must validate every operation that crosses a privilege boundary. A successful import of a privileged module is not itself sufficient authorization for every later operation. Handles and objects must retain their own access rights and validate them on use.

## Syscalls

The syscall ABI is not yet frozen. The specification must eventually define:
- syscall numbers and ABI version;
- register argument convention;
- return-value and error convention;
- pointer validation and copy-in/copy-out rules;
- interruption and restart semantics;
- compatibility behavior for 32-bit or foreign ABIs, if supported.

## Interrupts and deferred work

Interrupt handlers should perform bounded, latency-sensitive work. Longer work should be deferred to kernel worker tasks or driver/runtime mechanisms. The exact bottom-half/work-queue model remains open.

## Failure handling

A fault in an isolated driver process should not automatically crash the kernel. A fault in a native kernel extension may be unrecoverable unless the extension obeys strict isolation and resource-lifetime rules. Recovery guarantees must be specified per driver class.

## Kernel ABI stability

Internal kernel interfaces may evolve during development. External native extensions need a versioned kernel-driver ABI; an arbitrary compiler ABI or C++ object layout is not sufficient as a long-term contract.
