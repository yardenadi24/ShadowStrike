# PhantomCore: the engine

Product-neutral C++23 static library (`PhantomCoreLib.vcxproj`). It must never name a product: products
register through `Service/ProductExtensions`.

| Folder | Role | Own CLAUDE.md |
|---|---|---|
| `Service/` | Windows service, startup order, UI pipe server | yes |
| `RealTime/` | on-access orchestration and blocking modules | yes |
| `Communication/` | driver port, alerts, notifications, reports, telemetry | yes |
| `Core/` | scan engine, file/process/network/registry/system analysis | yes, plus `Core/Engine/` |
| `SignatureStore/`, `HashStore/`, `PatternStore/`, `FuzzyHasher/` | signature database and matchers | in `SignatureStore/` |
| `ThreatIntel/` | IOC store and feeds | yes |
| `Whitelist/` | allow list by hash, path, publisher | below |
| `AntiEvasion/` | sandbox, VM, debugger, packer evasion detection | yes |
| `Exploits/`, `Scripts/`, `RansomwareProtection/` | technique-specific detectors | yes, each |
| `SelfProtection/` | protects the product; signature validation | yes |
| `Config/`, `Database/` | configuration layers, SQLite stores | in `Config/` |
| `Update/` | signature and program updates | yes |
| `AI/` | ONNX inference, compiled off | yes |
| `PEParser/` | bounds-checked PE parser (`SafeReader`, `PEValidation`). Use this, do not write a new one | below |
| `API/` | REST server for the dashboard, never started | below |
| `Performance/` | CPU, disk, network counters for telemetry and status | |
| `Diagnostics/` | `DiagTrace` memory-mapped trace ring | below |
| `Security/` | placeholder `CryptoManager`; the real one is in `SelfProtection/` | |
| `Utils/` | shared helpers | below |
| `External/` | SQLiteCpp, pugixml, tlsh. Do not edit | |

## Patterns

- Singletons (`X::Instance()`), often with `HasInstance()`. In shutdown paths check `HasInstance()` so a
  destroyed or never-created singleton is not built just to be stopped.
- pImpl everywhere; the `.cpp` holds the logic, so grep the `Impl` class.
- `*Wire.cpp` files are ODR shims. Several modules define clashing type names, so each is included in its
  own translation unit behind primitive-typed functions. Do not include two such headers together.
- Several class names exist twice: `TelemetryCollector`, `ReportGenerator`, `SandboxAnalyzer` and
  `PolicyManager` in PhantomCore and PhantomEDR; `ProcessAnalyzer` in driver and engine;
  `MemoryProtection` in `RealTime/` (other processes) and `SelfProtection/` (ours). Check the namespace.

## Small modules

- **Whitelist**: Bloom filter, hash index, path trie, pattern index. Stage 1 of the scan engine consults
  hash and path only. Publisher entries are deliberately not checked there, because vulnerable drivers are
  validly signed.
- **API**: `RESTServer` and its IOCP `HttpServer` bind port 9443 on localhost, but no caller found that
  starts them. The live UI uses the named pipe instead.
- **Diagnostics**: `SS_DIAG` and `SS_DIAG_SCOPE` write to a memory-mapped ring so the last moments before
  a hang survive. `SHADOWSTRIKE_DIAG_TRACE` is currently 1; the header says shipping builds should use 0.
- **Utils**: `Logger` (async), `ThreadPool` (call `Initialize()`; the constructor alone creates no
  workers, and `Submit` would then never complete), `DataStorePaths` (single source for data file
  locations and ACLs), `ProcessSnapshotCache` (share snapshots instead of taking new ones), `FileUtils`
  (`DevicePathToDosPath`), `HashUtils`, `CryptoUtils*`, `StringUtils`, `DomainUtils` (public suffix list),
  `FileExtensionRisk` (the one list of executable extensions).
