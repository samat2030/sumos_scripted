# Machine Manager and driver framework

**Status:** Machine Manager concept and dynamic native-driver support accepted; interfaces proposed.

## Machine Manager

The Machine Manager (MM) is the central hardware-resource discovery and mediation subsystem. It does not need to implement every device-specific driver itself.

Expected responsibilities:
- PCI/PCIe discovery and device enumeration;
- BAR inspection and authorized MMIO mapping;
- I/O-port access mediation;
- IRQ allocation and registration;
- DMA allocation and mapping;
- IOMMU integration;
- device identity, topology and resource ownership;
- ACPI/platform information;
- USB and storage-bus coordination;
- timers and platform devices.

## Resource handles

Drivers should receive scoped handles for resources they are authorized to use. A device handle may expose selected BARs, interrupt lines, DMA domains and device metadata. It must not imply unrestricted physical-memory access.

Every handle must carry ownership and permission information. The kernel validates operations performed through it and revokes resources during driver teardown.

## Driver execution models

Both models are required:

1. **Isolated driver process:** a driver executes in its own process and communicates with the kernel and other components through defined interfaces.
2. **Shared driver host:** multiple cooperating drivers execute inside one process, commonly under one runner/runtime.

Native drivers and script drivers must fit into the driver registry and lifecycle model, but their trust and failure boundaries differ.

## Dynamic lifecycle

Hot-unload and replacement are desired. A safe lifecycle should include:
1. discover and match device;
2. resolve dependencies;
3. allocate and grant resources;
4. initialize driver;
5. register interfaces;
6. quiesce new requests during unload;
7. stop asynchronous activity and interrupts;
8. release DMA mappings and resource handles;
9. unregister interfaces and release memory.

The kernel must prevent unloading code while callbacks, interrupt handlers, work items or references can still reach it.

## Native and script drivers

Native drivers are dynamically loadable native extensions subject to a versioned driver ABI.

Script drivers run under a language runner. The runner mediates calls to privileged SUMOS APIs. A script driver does not gain unrestricted kernel privileges simply because it is called a driver.

## Conceptual Squirrel API

The following is illustrative only; it is not a finalized API:

```squirrel
local gpu = Machine.find_device("PCI", 0x1234, 0x5678);
local bar = gpu.get_bar(0);
local memory = gpu.map_memory(bar);
gpu.request_irq();
local dma = gpu.dma_allocate(4096);
```

Exact types, errors, permissions and resource lifetime rules remain to be designed.
