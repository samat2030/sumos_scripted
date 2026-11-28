# POSIX compatibility

**Status:** POSIX compatibility layer is accepted; scope is open.

## Goal

SUMOS_scripted has its own native ABI and also provides a POSIX compatibility layer for porting and running POSIX-oriented software.

POSIX compatibility must be implemented as a defined layer over SUMOS kernel facilities. It must not force the native ABI to adopt every POSIX internal detail.

## Areas to specify

- process creation and execution;
- file descriptors and file operations;
- pipes and sockets;
- signals;
- threads and synchronization;
- virtual memory interfaces;
- clocks and timers;
- user and group identity;
- terminal and TTY behavior;
- environment variables and process startup;
- errno mapping and interrupted calls.

## Compatibility levels

The project should publish a named POSIX target/profile and a test suite. "POSIX-compatible" must not be used as an unqualified promise until the exact standard edition, optional interfaces and conformance results are known.

## libc

A native C library or a port of an existing libc may implement the POSIX user-space API. The choice of libc and its syscall backend remains open.
