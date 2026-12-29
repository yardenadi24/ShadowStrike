# PhantomEDR: endpoint detection and response layer

**Not live.** `PhantomEDR.vcxproj` lists 30 source files that do not exist (`src\Drivers\*`, `MetamorphicDetector.cpp`,
`FileWatcher.cpp`...), and nothing registers EDR with `ProductExtensions`. The code is real and worth reading, but
it does not run in the current product.

`EDRProductOrchestrator` initialises the subsystems in dependency order:

| Folder | Role |
|---|---|
| `Telemetry/` | collector, filter, serializer, SQLite event store (`LocalTelemetryStore`) |
| `Forensics/` | evidence, memory dumps, packet capture, artifacts, timeline |
| `ThreatHunting/` | query engine, rules, scheduler, IOC scanner |
| `IncidentResponse/` | alert correlation, incidents, containment, remediation |
| `LiveResponse/` | process, file, registry inspectors |
| `Playbooks/` | response automation |
| `AssetInventory/`, `Vulnerability/` | software inventory, CVE matching, patch and risk scoring |
| `DeviceControl/`, `Compliance/`, `PolicyEngine/` | device policy, benchmarks, policy distribution |
| `Sandboxing/`, `Reporting/`, `Config/` | local sandbox, reports, `EDR` config keys |

`I*.hpp` interfaces (`IPolicyDistributor`, `ISandboxBackend`, `ITelemetryStore`) are the seams for server backends
that are not in this repo.

To revive it: fix the project file, add an entry file like `PhantomHome/HomeProductEntry.cpp`, and move
Home-specific code out of `Service/HomeIpcDispatcher.cpp`. `TelemetryCollector`, `ReportGenerator`, `PolicyManager` and
`SandboxAnalyzer` share names with PhantomCore classes, so watch the namespaces.
