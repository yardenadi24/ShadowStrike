# Engine: the scan pipeline

"budget" means the stage is skipped once a shallow scan has used its time.

`ScanEngine.cpp`, function `ScanFileInternal`, runs these stages in order and stops at the first conviction:

| Stage | What | When |
|---|---|---|
| 1 | Whitelist by hash, path | always |
| 2 | Hash signatures (SHA-256 only) | always |
| 2.5 | ThreatIntelStore | budget |
| 3 | File reputation, local and cloud | budget |
| 4 | YARA and byte patterns | deep scan |
| 4.5 / 4.6 | Documents / scripts | budget, by file type |
| 4.7 | Archives | not on real-time scans |
| 5 / 5.5 | Heuristics / executable analysis | budget |
| 6 | Polymorphic and fuzzy matching | deep scan |
| 7 | Sandbox | deep scan |
| 8 | Emulation (PhantomEmulator) | deep scan |
| 9 | Zero-day heuristics | deep scan |
| 10 | ML | compiled off, see `AI/CLAUDE.md` |

## Two modes

- **Shallow**: the kernel is holding the caller's I/O. `context.timeout` is checked between stages, and
  the scan ends early once it is spent.
- **Deep** (`context.deepScan`): deferred worker or on-demand scan. No budget, all stages.

Stages 1 and 2 are never gated by the budget. A hash match is how known malware, including EICAR, is
caught. Code uses `goto finalize_scan`, so declare new variables before the first jump.

## False-positive control

`EvaluatePublisherTrust` can suppress a heuristic conviction for a validly signed file. It fails closed: no
validator means no trust. It never overrides a hash match. Do not move publisher checks to stage 1.
`AllowRestoredContent` keeps files the user restored from being convicted again.

## Other files

| File | Role |
|---|---|
| `EmulationEngine` | adapter to `Phantom::EmulationSession` |
| `QuarantineManager` | encrypted vault, restore, `quarantine.db`. Locked, held-open and link cases are covered by many contract tests |
| `ThreatDetector`, `BehaviorAnalyzer` | event correlation for `RealTimeProtection` |
| `HeuristicAnalyzer`, `PolymorphicDetector`, `PackerUnpacker`, `ZeroDayDetector`, `SandboxAnalyzer` | the stages above |
| `MachineLearningDetector` | ML front end |

After a signature update, `ScanEngine::ReloadDatabases` swaps the stores while scans run.
