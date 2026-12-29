# ThreatIntel: indicators and feeds

| File group | Role |
|---|---|
| `ThreatIntelStore` | facade; `Shared()` returns the process-wide store. Registers the built-in feeds |
| `ThreatIntelManager.hpp` | thin singleton bound to the store by the service, used by scanners |
| `ThreatIntelLookup`, `ReputationCache` | lookup tiers: thread cache, shared cache, index, database |
| `ThreatIntelIndex_*` | hash, IP, domain, URL indexes (B+tree, tries, Aho-Corasick, Bloom) |
| `ThreatIntelDatabase`, `ThreatIntelFormat`, `ThreatIntelStringStore` | memory-mapped file, layout, interned strings |
| `ThreatIntelFeedManager`, `*_parsers` | download schedule, rate limits, retries, parsing |
| `ThreatIntelImporter`, `Exporter`, `IOCManager` | STIX/CSV/JSON import and export, lifecycle |
| `FeedCredentials` | reads user keys from `feeds.credentials` |
| `NetworkWarninglist.hpp` | drops known-good infrastructure from incoming indicators |

## Rules

- **Never ship an API key.** Users supply abuse.ch, OTX, VirusTotal and AbuseIPDB keys. See
  `docs/ThreatIntel-Feeds.md`.
- Key-free feeds: Feodo Tracker and ET Open in every product, Botvrij only in the free Home product
  (`PhantomHome/ThreatIntel/HomeThreatFeeds.cpp`), because its licence forbids resale.
- Provider rate limits hold across restarts; feed state is persisted. Contract tests cover both.
- Indicators match in user mode only. They are not pushed to the driver yet.
