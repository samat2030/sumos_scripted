# Network stack

**Status:** kernel network stack and script-controlled activation accepted.

## Placement

The network protocol stack is part of the kernel. This does not mean that networking must be active immediately after boot.

The system must not automatically bring up loopback (`lo`), Ethernet or Wi-Fi interfaces. A system script or explicitly started service configures and activates the interfaces it needs.

## Responsibilities

The kernel network subsystem is expected to provide:
- network device registration interfaces;
- packet buffers and queues;
- link-layer abstractions;
- address and route management primitives;
- protocol implementations such as IPv4/IPv6, ARP/NDP, UDP and TCP;
- sockets and the socket-related syscall/API surface;
- filtering hooks and resource accounting.

The precise protocol set and feature priorities remain open.

## Activation model

Device discovery and interface activation are separate concepts. A driver may be loaded and a device may be registered without the interface being administratively enabled or configured.

A startup script should be able to:
1. load or select the network driver;
2. inspect available interfaces;
3. configure addresses and routes;
4. enable the chosen interface;
5. start optional network services.

Loopback is treated as an interface and is not implicitly enabled.

## User-space services

DHCP clients, DNS configuration helpers, Wi-Fi authentication managers, network policy tools and other orchestration components may run in user space. The kernel retains the protocol stack and socket implementation.

Names such as `netd` are provisional; no service layout is frozen.
