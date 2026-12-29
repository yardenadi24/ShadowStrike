# Service: process host and UI pipe

| File | Role |
|---|---|
| `ServiceMain.cpp` | entry point, crash handling, boot trace |
| `AntivirusService.cpp` | initialise, start and stop order for everything |
| `ProductExtensions.*` | hook where a product registers itself |
| `ServiceCommunicator.*` | named-pipe server `\\.\pipe\ShadowStrikeServicePipe`, `CommandType` enum |
| `HomeIpcDispatcher.cpp` | implements the UI commands |
| `IpcClientIdentity.*`, `IpcAuthToken.*` | who may connect, per-session token |
| `EventPush.*` | builds push events for the UI |
| `ScanDetections.hpp`, `ScanScheduleDecision.hpp` | on-demand scan results, weekly schedule logic |
| `ServiceMonitor.*` | own memory and CPU limits (1 GB, 50 %) |
| `ServiceInstaller.*`, `ServiceController.*` | SCM operations |

## Order in `AntivirusService`

Initialise: Logger, ConfigManager, ServiceMonitor, ThreatIntelStore, self-protection group and signature
validators, AMSI, IPCManager, alerts/telemetry/notifications/reports, UpdateManager,
then `ProductExtensions.InitializeProduct` (Home modules start here).

Start: TamperProtection, `RealTimeProtection.Start` (creates the scan engine), IPCManager, "ready to
service scans" flag, `ProductExtensions.StartProduct`, pipe server and dispatcher, AMSI provider, monitor.

Stop is roughly the reverse. Consequence: **product `Initialize` runs before the scan engine exists.**
Settings that live in `ScanEngine` must be applied from the post-core-start hook.

## Crash behaviour

If the service hangs while it owns the driver port, file opens stall. So on a crash a watchdog kills
the process after 4 s, the port closes and the driver fails open. `SEM_NOGPFAULTERRORBOX` must stay set:
WerFault deadlocks against self-protection.

## Pipe protocol

- 24-byte little-endian header: magic `0x53534156` ("SSAV"), version, type, request id, payload size;
  then UTF-8 JSON, 1 MiB maximum. UI side: `PhantomHome/UI/IPC/Messages.hpp`.
- The client must be the product's own UI or tray, then present a token (`AuthHandshake` = 199).
- Command numbers are fixed. Requests are 10-50 and 199-291, server pushes 100-107.
- To add a command: `CommandType`, a handler in `HomeIpcDispatcher::Install`, the UI view model, a test in
  `tests/unit/service_unit` or a contract test.

`HomeIpcDispatcher` lives in PhantomCore but includes Home headers. That is an existing exception to the
"core never names a product" rule, not a pattern to copy.
