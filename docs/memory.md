# Memory management

**Status:** required capabilities accepted; algorithms and limits proposed.

## Address translation

The target is x86-64 paging with support for the platform's available paging depth (four-level and, where supported, five-level paging). The kernel must detect and configure supported CPU features rather than assume that every machine has identical capabilities.

## Required features

- Physical memory manager (PMM).
- Virtual memory manager (VMM).
- Kernel and user address-space separation.
- Page permissions and protection faults.
- Copy-on-write (COW).
- Shared memory mappings.
- Address Space Layout Randomization (ASLR).
- NX support and a strict W^X policy.
- Kernel and user allocators.
- Memory mapping for files and devices where permitted.
- Out-of-memory policy and diagnostics.
- IOMMU integration for device DMA isolation where hardware supports it.

## Protection rules

User processes must not be able to map arbitrary physical memory or kernel pages. Device memory mappings require an authorized device-resource capability and appropriate cache attributes.

Writable and executable mappings must not coexist by default. Any exceptional transition between writable and executable states must be controlled and documented.

## DMA

CPU page tables do not constrain a device's DMA transactions. DMA isolation requires IOMMU mappings or another platform-specific hardware mechanism. The DMA API must define buffer ownership, pinning, mapping lifetime, cache coherency and teardown.

## Shared memory and COW

Shared memory must have explicit creation, mapping and permission semantics. COW must be used only where page-fault handling can safely distinguish shared read-only mappings from private copies.

## Open details

- Kernel/user virtual address layout.
- Physical allocator strategy and memory zones.
- Page size policy and huge-page support.
- Kernel heap design and allocation constraints.
- Swap support (if any).
- Memory accounting and per-process limits.
- Secure random source and ASLR entropy requirements.
