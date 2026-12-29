# PhantomSensor: kernel driver

WDM minifilter in C. About 360k lines including headers. It observes and can block; the expensive
analysis happens in user mode. Source is one level down, in `PhantomSensor/PhantomSensor/`.

| Folder | Role |
|---|---|
| `PhantomSensor/Core/` | `DriverEntry.c`, `FilterRegistration.c`, global state. Has CLAUDE.md |
| `PhantomSensor/Communication/` | filter port, scan requests, encryption. Has CLAUDE.md |
| `PhantomSensor/Callbacks/` | file, process, object, registry callbacks. Has CLAUDE.md |
| `PhantomSensor/Behavioral/` | event correlation and scoring. Has CLAUDE.md |
| `PhantomSensor/Memory/` | injection, hollowing, shellcode, ROP. Has CLAUDE.md |
| `PhantomSensor/Network/` | WFP callouts. Has CLAUDE.md |
| `PhantomSensor/Syscall/` | syscall analysis, dormant. Has CLAUDE.md |
| `PhantomSensor/SelfProtection/` | protects the product itself. Has CLAUDE.md |
| `PhantomSensor/Cache/` | `ScanCache`: verdicts keyed by file identity, TTL 300 s by default |
| `PhantomSensor/Exclusions/` | path and process exclusions, checked early in PreCreate |
| `PhantomSensor/Context/` | `InstanceContext` is used. `StreamContext.c` helpers have no outside caller; `PostCreate.c` owns the live stream context |
| `PhantomSensor/ETW/` | provider, consumer, schema, telemetry events |
| `PhantomSensor/Sync/` | locks, DPC, timers, work queues, thread pool |
| `PhantomSensor/Performance/` | lookasides, batching, throttling, counters |
| `PhantomSensor/ALPC/`, `Objects/`, `Transactions/`, `Power/` | ALPC ports, private object namespace, KTM, sleep/resume |
| `PhantomSensor/Utilities/` | file, hash, memory, process, string helpers |
| `Shared/` | headers compiled by both kernel and user mode |
| `PhantomSensorELAM/` | early-launch code, compiled into the same `.sys` |

## Rules when editing

- `Shared/` is a wire contract. Changing a struct or enum changes both sides. See Communication.
- Respect IRQL: network callouts and DPCs run at up to DISPATCH_LEVEL; anything touching paged memory,
  files or `FltSendMessage` must be at PASSIVE/APC as the function requires.
- Filter callbacks hold up the caller's I/O. Never add an unbounded wait. Design rule: **fail open**.
- `STATUS_TIMEOUT` is an NT success code; `NT_SUCCESS(STATUS_TIMEOUT)` is true. Test it explicitly.
- Every new subsystem needs shutdown code in both the normal unload and the failed-init path.
- Add new `.c` files to `PhantomSensor.vcxproj`. Warnings are errors.
- Run `tests/kernel_contracts` after any change here.

## Installing and debugging

- `PhantomSensor.inf`: altitude 385210, demand start. The product installs through
  `ShadowStrikeDriverResume.exe`, not the INF scripts.
- Test-signed: needs `bcdedit testsigning on` and Secure Boot off.
- Test only in a VM: `tools/vm-harness/` (`Invoke-PhantomDeploy.ps1`, `Invoke-VmVerifierRun.ps1`).
- `*.dmp`, `*_analysis.txt`, `disasm_tp.txt`, `review_diff.txt` are leftovers from old crashes.

## Code that exists but has no outside caller

`TpSetWorkExecutor`, `ShadowStrikeQueueWorkItem`, `AwqSubmit`, `TbRegisterConsumer`, `CompCompress`,
`ImageNotifyAddVulnerableDriver`, `ShadowStrikeGetPrimaryScannerPort`, `ScMonitorAnalyzeSyscall`,
`PmLoadPattern`, `BeEngineLoadRules`.
The subsystems around them still initialise, so logs may suggest they are active.
