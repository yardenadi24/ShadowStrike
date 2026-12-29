# Callbacks: where the driver sees the system

## FileSystem/

| File | Role |
|---|---|
| `PreCreate.c` | main on-access decision, below |
| `PostCreate.c` | attaches the live stream context and records file identity |
| `PreWrite.c`, `PostWrite.c` | write policy; ransomware write patterns |
| `PreSetInfo.c` | rename, delete, hardlink, truncate; mass-rename detection, protected files |
| `PreAcquireSection.c` | mapping a file for execution, catches execution that skipped an execute open |
| `FileBackupEngine.c` | copy on first write. `FbeRollbackProcess` is called from `BehaviorEngine.c` |
| `NamedPipeMonitor.c`, `USBDeviceControl.c` | pipe abuse, removable media policy |
| `FileSystemCallbacks.c` | shared state, volume and instance setup |

### PreCreate phases (`ShadowStrikePreCreate`)

1. Validate, then fast exits: not ready, paging I/O, kernel mode, volume type.
2. Requestor PID, captured once. System and protected processes skip; the scanner's own I/O skips the
   user-mode round trip, which prevents recursion.
3. Name lookup, directories, exclusions.
4. Self-protection and protected files.
5. In-kernel threat analysis, then the verdict cache.
6. Synchronous scan through `ScanBridge`.
7. Block with `STATUS_ACCESS_DENIED`, or allow.

- Plain read opens are scanned only for code-bearing types (executables, scripts, documents, archives).
- On timeout the open is allowed, that allow is cached for 15 s, and a deferred scan is queued.
- A path-keyed cache entry is trusted only with an identity witness from PostCreate.

## Process/

`ProcessNotify.c` is the hub. On process start it calls `ProcessAnalyzer.c`, which owns
`CommandLineParser`, `EnvironmentMonitor`, `ParentChainTracker`, `ProcessRelationship`, `TokenAnalyzer`,
`PrivilegeMonitor` and `HandleTracker`. Also here: `ThreadNotify.c` (remote threads), `ImageNotify.c` (DLL and driver loads),
`AmsiBypassDetector.c`, `AppControl.c` (starts in audit mode, so it logs and does not block),
`ClipboardMonitor.c`, `WSLMonitor.c`.

Lock order: `ProcessListLock` first, then `HashTable[n].Lock`. Never the reverse.

## Object/

`ObRegisterCallbacks` for processes and threads. Strips dangerous access rights from handles opened to
protected processes (and LSASS) instead of failing the open.

## Registry/

`RegistryCallback.c`: `CmRegisterCallbackEx`. Protects the product's keys and reports persistence locations.
