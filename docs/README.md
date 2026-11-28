# SUMOS_scripted documentation

This directory contains the evolving architecture and subsystem specification.

## Specification

1. [Architecture overview](architecture.md)
2. [Kernel architecture](kernel.md)
3. [Task, process and thread model](execution-model.md)
4. [Memory management](memory.md)
5. [Machine Manager and driver framework](machine-and-drivers.md)
6. [VFS and filesystems](vfs.md)
7. [Network stack](network.md)
8. [Runtimes and language integration](runtimes.md)
9. [Boot process and platform support](boot.md)
10. [Initramfs and system entry point](initramfs.md)
11. [Security model](security.md)
12. [POSIX compatibility](posix.md)
13. [Linux Translator (LXT)](lxt.md)
14. [Open design questions](open-questions.md)

## Status labels

- **Accepted** — explicitly selected as a project requirement.
- **Proposed** — a concrete design proposal that still needs review.
- **Open** — requires a decision or a more precise specification.
- **Future** — intentionally outside the first implementation milestone.

A design being documented does not mean it has already been implemented. ABI details, structure layouts, syscall numbers and binary formats must not be treated as stable until separately versioned and frozen.
