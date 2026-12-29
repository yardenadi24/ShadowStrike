# Communication

## Driver link

| File | Role |
|---|---|
| `IPCManager.*` | owns the filter port, reader/reply workers, handler registration, reconnect |
| `FilterConnection.*` | one connection: key exchange, encrypted send and receive |
| `FilterPortGate.*` | allows one connect at a time process-wide, spaced out |
| `ThreatIntelPusher.*` | batches of indicators to the driver, on a separate push connection. Its push methods have no caller |
| `MessageDispatcher.*` | deprecated and unused. Do not wire anything to it |
| `Communication.hpp` | shared request structs |

- Use `FilterPortGate` for every connect. Concurrent connects held a driver lock and froze whole machines.
- Handlers run on worker threads with the kernel waiting, so keep them within the deadline.
- Bound variable-length strings by the declared length **and** the bytes received
  (`Detail::ExtractBoundedWidePath`).
- Driver side: `PhantomSensor/PhantomSensor/Communication/CLAUDE.md`.

## User-facing and reporting

`AlertSystem` (alerts and escalation), `NotificationManager` (toasts, quiet hours), `ReportGenerator`,
`TelemetryCollector` (off unless the user opts in), `ServiceCommunication` (an older pipe layer; the UI
talks to `Service/ServiceCommunicator`, not this).
