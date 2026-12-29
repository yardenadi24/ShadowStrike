# Network: Windows Filtering Platform

`NetworkFilter.c` registers the WFP callouts and drives everything else:

| File | Role |
|---|---|
| `ConnectionTracker.c` | connection table and process attribution |
| `ProtocolParser.c`, `DnsMonitor.c`, `SSLInspection.c` | HTTP/1.x and DNS parsing, TLS metadata (no decryption) |
| `C2Detection.c`, `DataExfiltration.c`, `PortScanner.c` | beaconing, bulk outbound data, scans |
| `NetworkReputation.c` | cached IP and domain reputation |

Classify callbacks can run at DISPATCH_LEVEL: no paged data, no waiting, no file access. Packet fields
are attacker-controlled, so bound every read. User-mode counterpart: `src/PhantomCore/Core/Network/`
and `RealTime/NetworkTrafficFilter`.
