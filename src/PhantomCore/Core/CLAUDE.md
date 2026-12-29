# Core: analysis modules

`Engine/` has its own CLAUDE.md. In the tables, "unused" means no caller found outside the module's own
folder (or only in callers that are themselves unused).

## FileSystem/

`FileHasher`, `FileTypeAnalyzer` (magic numbers), `ExecutableAnalyzer` (PE), `DocumentScanner`
(OLE/OOXML/PDF/RTF), `ArchiveExtractor`, `FileReputation`, `FileLockManager` are used by the engine.
`MediaFileScanner`, `DirectoryMonitor`, `MountPointMonitor` are unused.
`FileLockManager` has no kernel channel, on purpose (contract test).

## Process/

`ProcessMonitor` tracks processes. `ProcessInjectionDetector` coordinates `DLLInjectionDetector`,
`ReflectiveDLLDetector`, `ProcessHollowingDetector`, `ThreadHijackDetector`, `AtomBombingDetector` and
`MemoryScanner`; `RealTimeProtection` starts it. `ProcessKiller` terminates processes from user mode only: the driver has no kill request (contract test).
`ProcessAnalyzer` is unused.

## Network/

Started by `RealTimeProtection` when network filtering is on: `NetworkMonitor`, `TrafficAnalyzer`,
`DNSMonitor`, `URLAnalyzer`, `BotnetDetector`, `WebProtection`, `TorDetector`, `VPNDetector`, `P2PMonitor`.
`NetworkMonitor` also uses `FirewallManager` and is what `NetworkAttackBlocker` in Home subscribes to.
`EmailScanner` and `DDosProtection` are unused.

## Registry/

`RegistryMonitor` is live, started by the service. `RegistryAnalyzer`, `StartupAnalyzer`,
`PersistenceDetector`, `SystemSettingsMonitor` are analysis libraries with few or no live callers.

## System/

`DriverAnalyzer` holds vulnerable-driver (BYOVD) knowledge; `VulnerableDriverData.generated.inc` is generated
by `tools/content/Build-VulnerableDriverDb.ps1`, so do not edit it. `EventLogger` and `PerformanceMonitor`
have few callers. `HardwareMonitor`, `ServiceManager`, `CrashHandler` are unused; real crash handling
is in `Service/ServiceMain.cpp`.
