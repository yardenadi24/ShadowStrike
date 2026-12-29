# Core: driver start, stop, filter registration

- `DriverEntry.c`: `DriverEntry`, unload, `CleanupByFlags`.
- `FilterRegistration.c`: operation and context tables.
- `Globals.h`: `g_DriverData`, the global state.

## Start order (DriverEntry)

1. Version check, globals, boot phase (90 s boot grace), WPP tracing, locks, rundown.
2. Registry config: `ScanTimeoutMs`, `CacheTTLSeconds`, `SelfProtectionEnabled`.
3. Memory/process utilities, lookasides, work queues, thread pool, timers, DPCs.
4. Performance, power, ETW, telemetry buffer.
5. `FltRegisterFilter`, encryption, communication port, telemetry events.
6. Scan cache, exclusions, hash/file utilities.
7. Behavior engine, memory monitor, syscall monitor, network filter.
8. Process, thread, image callbacks; registry callback; object callbacks; self-protection.
9. Named pipe, AMSI bypass, file backup, USB, WSL, AppControl, firmware, clipboard.
10. Message handler, scan bridge, message queue, ELAM.
11. Handle protection, integrity, anti-debug, anti-unload, file and callback protection.
12. ALPC, KTM, namespace, threat scoring, file-system callback subsystems.
13. `FltStartFiltering`, periodic workers, process monitor, then `FullyOperational = 1`.

Failure of these aborts the load: memory utilities, lookasides, `FltRegisterFilter`, communication port,
process callbacks, file-system callback subsystem, `FltStartFiltering`. Everything else logs and continues
degraded, so a running driver does not prove that every subsystem is up.

## Things to know

- `InitFlags` and `g_SubsystemFlags` have used all 32 bits. A new subsystem needs its own BOOLEAN.
- Unload stops workers and the behavior engine first, then waits with a bound: 10 s for a mandatory unload,
  5 s for a voluntary one, which can be refused.
- Registered operations: CREATE (pre, post), WRITE (pre, post), SET_INFORMATION (pre, post), CLEANUP (pre),
  ACQUIRE_FOR_SECTION_SYNCHRONIZATION (pre), CREATE_NAMED_PIPE (pre, post).
- Contexts: stream, stream handle, volume, instance, transaction.
