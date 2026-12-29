# RealTime: on-access protection

`RealTimeProtection.cpp` (about 10,000 lines) is the hub between the driver and the detectors. The
implementation class is first; public forwarding methods start near line 9565.

## Handlers called for driver messages

| Handler | Driver event |
|---|---|
| `OnKernelFileScan` | a file open is being held; reply needed |
| `OnKernelProcessNotify` | process start or end; reply needed |
| `OnKernelImageLoad` | DLL or driver load |
| `OnKernelRegistryOp` | registry operation |
| `OnKernelGenericEvent` | everything else, including `DeferredScanRequest` |

### File scan path

1. Return Allow if not active or if the user turned real-time file protection off.
2. Convert the NT device path to a DOS path. Every scanner needs this.
3. Exclusions: on-access policy **and** the scanner's own safety exclusions.
4. Cached Allow keyed by path, size and mtime, for non-mutating access only. Only Allow is ever cached.
5. Fast detectors, then `ScanEngine::ScanFile` with a short timeout.
6. Every scanned file is also queued to `DeferredDeepScanLoop`, which runs with `deepScan` set.

`DeferredScanRequest` covers files the driver let through while its breaker was open.

### Threads

`SS-DeferredDeepScan` (below-normal priority), signature determination, process-notify fan-out, health
check, statistics. All queues are bounded and log when full. Slow work belongs on these, never on the
reply path: replies past the kernel deadline are thrown away and trip its breaker.

### Remediation

Quarantine and kill decisions check whether the detection *identifies* malware (a hash hit) or only
*infers* it (a heuristic). Our own verified binaries are never remediated. Changing
`MayRemediateDetectedFile` or the detection source strings changes what gets deleted.

## Other modules here

| Module | Role |
|---|---|
| `BehaviorBlocker` | user-mode behaviour rules and responses |
| `ProcessCreationMonitor`, `MemoryProtection`, `ExploitPrevention` | process policy, memory abuse, mitigations |
| `FileIntegrityMonitor`, `AccessControlManager`, `ZeroHourProtection` | baselines, access policy, outbreak response |
| `NetworkTrafficFilter`, `FileSystemFilter` | network blocking, driver file filter interface |
| `ZeroTrust/ZeroTrustGuard` | score-based allow/block engine. No caller found for its product wrapper's `Evaluate`, so it does not judge launches today |

## Dormant or misleading

- `SyncThreatIntelToKernel` and `BehaviorBlocker::PushRulesToKernel` both log success but send nothing to the
  driver.
- `driverVersion` is a constant, not read from the driver.
- `SHADOWSTRIKE_RTP_FOCUSED_BUILD` selects a much smaller `Start()` for tests. Production uses the other
  branch.
