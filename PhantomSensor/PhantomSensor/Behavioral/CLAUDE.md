# Behavioral: correlation and scoring in the kernel

`BehaviorEngine.c` receives events from the callbacks and drives the rest:

| File | Role |
|---|---|
| `BehaviorEngine.c` | event intake, per-process state, response; can call `FbeRollbackProcess` |
| `RuleEngine.c` | behaviour rules. Loaded only by a push message |
| `PatternMatcher.c` | sequences of events |
| `AttackChainTracker.c` | groups detections into stages |
| `AnomalyDetector.c` | statistical baselines |
| `IOCMatcher.c` | hash, IP, domain matches. Loaded only by push messages |
| `MITREMapper.c` | maps behaviour to ATT&CK techniques |
| `ThreatScoring.c` | combined score, also read by PreCreate |

**Three of these run empty today.** `ReLoadRule` and `IomLoadIOC` are called only from push-message handlers,
and the service sends no such messages (see `../Communication/CLAUDE.md`). `PmLoadPattern` and
`BeEngineLoadRules` have no caller. So the rule engine, IOC matcher and pattern matcher have nothing to match
unless something loads data; the hard-coded checks in the callbacks and scoring do the work.

`BehaviorEngine` is stopped first at unload because its workers touch almost every other subsystem.
Shared types: `PhantomSensor/Shared/BehaviorTypes.h`, `AttackPatterns.h`.
