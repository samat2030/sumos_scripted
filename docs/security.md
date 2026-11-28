# Security model

**Status:** capability-oriented design accepted in principle; detailed policy proposed.

## Principles

- Least privilege by default.
- Explicit resource ownership.
- Kernel validation at every privilege boundary.
- Isolation between unrelated processes and driver hosts.
- No implicit privilege inheritance from importing a library.
- Safe revocation and teardown of device resources.

## Capabilities

Processes and drivers should receive explicit capabilities for operations and resources. Examples include:
- access to a specific device;
- mapping a selected MMIO range;
- allocating or submitting DMA buffers in an assigned domain;
- registering or handling a particular interrupt;
- mounting or managing a filesystem;
- administering a network interface.

A handle is an unforgeable reference to a kernel-managed object with a defined rights set. The kernel checks rights on each privileged operation.

## SUMOS module access

The `sumos` module is a privileged API for internal components and drivers. A context without permission should not be able to import it. This import behavior is a usability and API-visibility rule, not the only security control: each privileged handle must continue to validate authority.

## Driver isolation

An isolated driver process should not be able to read or corrupt unrelated process memory. A shared driver host intentionally shares an address space among its hosted drivers; this is a weaker fault-isolation boundary and must be documented as such.

Native kernel extensions have the greatest trust level because memory corruption can compromise the kernel. Script drivers should use runner-mediated operations and scoped capabilities wherever possible.

## Memory protections

Required memory protections include kernel/user separation, NX, W^X, ASLR and IOMMU-backed DMA isolation where available.

## Open policy

User/group model, ACLs, executable signing, secure boot integration, privilege escalation, audit logging, sandbox profiles and recovery policy require separate specifications.
