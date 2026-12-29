# Communication: driver to service

| File | Role |
|---|---|
| `CommPort.c` | filter port `\ShadowStrikePort`, client admission, key exchange, send path |
| `ScanBridge.c` | builds scan requests, waits for verdicts, circuit breaker |
| `MessageHandler.c` | dispatches messages from user mode to registered handlers |
| `MessageQueue.c` | async event queue |
| `Encryption.c` | AES-256-GCM, HKDF, session keys |
| `TelemetryBuffer.c`, `Compression.c` | telemetry buffering; compression has no outside caller |

User-mode peer: `src/PhantomCore/Communication/` (`IPCManager`, `FilterConnection`).

## Protocol (`PhantomSensor/Shared/MessageProtocol.h`, `MessageTypes.h`)

- Magic `0x53534653`, version 2, 64 KB maximum message, at most 8 clients.
- Message type values are sequential. **Append only**, just before `Max`, and add the type to the
  classification macros. Contract tests check this. Counts quoted in comments are out of date.
- Verdicts: Unknown, Clean, Malicious, Suspicious, Error, Timeout.

## Client admission and keys

1. The connecting process must run the expected service image name and hold the LocalSystem SID.
2. Connection type 1 is the primary scanner, the only one that receives scan requests.
3. A session key is derived with HKDF from the image hash and a per-boot secret, then wrapped with
   AES-256-GCM. A primary is not "ready" until the key exchange ends.
4. Lifetimes are subtle: slots carry generations, and `FltCloseClientPort` has one owner that runs at
   PASSIVE. `test_phantom_sensor_scanner_identity.py` specifies this. Read it before touching connect,
   disconnect or finalisation.

## Scan requests and the circuit breaker

- Callers pass a deadline (PreCreate: execute 500 ms, write 150 ms, read 50 ms).
- 5 failures, or 6 reply timeouts in 2 s, open the breaker for 30 s. While open, files pass **unscanned**
  and a `DeferredScanRequest` is queued so the service examines them later.
- Defaults: `ScanOnWrite` off, `BlockOnTimeout` and `BlockOnError` off, `ScanTimeoutMs` 30000 as the cap.
- Slow user-mode scans therefore reduce coverage. Watch timeouts before adding work to the reply path.

## Push messages

The driver has handlers for pushed hashes, IOCs, whitelist entries and behaviour rules, but the service
does not send any. `RealTimeProtection::SyncThreatIntelToKernel` and `BehaviorBlocker::PushRulesToKernel`
log and return, and the `ThreatIntelPusher` push methods have no caller. What the service does send:
status queries, protected processes and protected paths (`SelfDefense.cpp`).
