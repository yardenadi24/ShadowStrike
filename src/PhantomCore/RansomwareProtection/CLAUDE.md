# RansomwareProtection

`RansomwareWiring` is the only entry point: it starts the modules, stops them, and routes driver events
(`DispatchFileWrite`, `DispatchFileRename`, `DispatchFileDelete`, `DispatchProcessNotify`,
`DispatchImageLoad`).

| Module | Role |
|---|---|
| `FileBackupManager` | copies files before suspicious changes |
| `HoneypotManager` | decoy files; touching one is a strong signal. The source file is `HoneyPotManager.cpp` |
| `ShadowCopyProtector`, `BackupProtector`, `VolumeSnapshotService` | stop deletion of shadow copies and backups |
| `RansomwareDetector` | write, rename and entropy behaviour per process |
| `LockyDetector`, `WannaCryDetector` | family-specific |
| `RansomwareDecryptor` | recovery with known keys |

Protectors start before detectors. `Home/Protection/RansomwareShield` gates only the event feed, so modules
keep their state while off. The driver has a separate copy-on-write backup (`FileBackupEngine.c`).
