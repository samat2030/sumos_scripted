# Virtual filesystem

**Status:** VFS-in-kernel and filesystem-driver model accepted.

## Architecture

The VFS core resides in the kernel. Filesystem implementations connect to it through a defined filesystem-driver interface, similar in broad concept to Linux's VFS and filesystem modules.

The architecture separates:
- path resolution and mount namespace;
- vnode/inode-like object model;
- open-file descriptions and file descriptors;
- filesystem operations;
- block-device and storage interfaces;
- page/buffer caching;
- permissions and mount options.

## Filesystem drivers

A filesystem driver may be native or hosted through an approved driver/runtime interface. It must implement the operations required by the VFS contract and obey lifetime and concurrency rules.

An ext2-like filesystem is a useful initial design/reference target, but the on-disk format and exact compatibility requirements are not yet selected. Do not assume ext2 compatibility until explicitly specified.

## Initial filesystem candidates

- initramfs or RAM filesystem for early boot;
- a simple writable native filesystem for initial development;
- an ext2-like on-disk filesystem;
- FAT support for firmware/EFI interoperability and removable media, if required.

## Virtual filesystems

Potential kernel-provided virtual filesystems include process/device/system information interfaces analogous in purpose to `/proc` and `/sys`. Their paths, data model and security rules remain open.

## Required semantics

The full specification must define:
- path syntax and namespace rules;
- mount/unmount behavior;
- file descriptor inheritance and close-on-exec;
- permissions, ownership and special files;
- symlinks and hard links;
- locking and concurrent operations;
- cache coherency and writeback;
- crash consistency and journaling policy;
- filesystem-driver crash and unmount behavior.
