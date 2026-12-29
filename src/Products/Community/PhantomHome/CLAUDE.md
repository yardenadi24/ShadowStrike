# PhantomHome: the consumer product

The only product wired into the service. Runs inside `ShadowStrikePhantomService.exe`; the UI and tray are
separate processes (`UI/CLAUDE.md`), as is the install helper (`Installer/DriverResume/CLAUDE.md`).

## How modules start

1. `HomeProductEntry.cpp` registers with `ProductExtensions` from a static initialiser.
2. Each `*Wiring.cpp` registers a `ModuleDescriptor` (name, config key, phase, callbacks) the same way.
3. `WiringAnchor.cpp` references every wiring file so the linker cannot drop it.
4. `HomeProductOrchestrator` runs `initialize` then `start` by phase: Foundation, CoreProtections, OnDemand,
   UserExperience, Background. Each `initialize` gets 15 s on a detached thread; a timeout marks the module
   Failed and start-up goes on.
5. After the engine is up, the post-core-start hook applies engine settings and registers Home feeds.

**To add a module:** class, wiring file with a `PhantomHome_KeepAlive_X` function, an entry in
`WiringAnchor.cpp`, an entry in `UI/Shared/ModuleCatalog.cpp` with the same name and mode mask, and both
project files (`ShadowStrikePhantomService.vcxproj`, `PhantomHomeModules.vcxproj`).

## Modules

| Folder | Registered modules | Gate key | Default |
|---|---|---|---|
| `Config/` | HomeConfig | always on | |
| `WebProtection/` | SafeBrowsingAPI, PhishingDetector, AdBlocker, TrackerBlocker, BrowserProtection, MaliciousDownloadBlocker, ChromeExtensionScanner, FirefoxAddonScanner | `Home/Web/Enabled` | on |
| `USB_Protection/` | DeviceControlManager, BadUSBDetector, USBAutorunBlocker, USBDeviceMonitor, USBScanner | `Home/USB/Enabled` | on |
| `Banking/` | BankingTrojanDetector, CertificatePinning, KeyloggerProtection, ScreenshotBlocker, SecureBrowser, TransactionMonitor | `Home/Banking/Enabled` | on |
| `Email/` | EmailProtection (owns the scanners in the folder) | `Home/Email/Enabled` | on |
| `CryptoMinersProtection/` | CryptoMinerDetector, BrowserMinerDetector, CPUUsageAnalyzer, GPUMiningDetector, PoolConnectionDetector | `Home/CryptoMiner/Enabled` | on |
| `NetworkAttackBlocker/` | NetworkAttackBlocker | `Home/NetworkAttackBlocker/Enabled` | on |
| `ZeroTrustGuard/` | ZeroTrustGuard | `Home/ZeroTrust/Enabled` | on |
| `AmsiProvider/` | AmsiProvider | `Home/AmsiProvider/Enabled` | on |
| `Privacy/` | cookies, DNS and IP leaks, DLP, location, microphone, webcam, cleaner | `Home/Privacy/Enabled` | on |
| `IoT/` | device, Wi-Fi and router checks, smart home, IP leak | `Home/IoT/Enabled` | off |
| `GameMode/` | GameProcessDetector, PerformanceOptimizer, OverlayProtection, GameModeManager | `Home/Gaming/Enabled` | on |
| `Backup/` | BackupManager (owns scheduler, incremental, restore) | `Home/Backup/Enabled` | off |
| `ThreatIntel/` | PgtiFeeds (feed status for the UI), Botvrij registration | `Home/Pgti/Enabled` | on |

- Modules in a folder share one gate key. Turning one module Off through `SetModuleMode` writes that shared
  key, so siblings stay off after a restart.
- `ProtectionMode` is Off, Passive, Balanced or Aggressive. Without its own `setMode`, a module gets
  threshold keys from `ModeThresholds.cpp`, which matter only if the module reads them.
- Not modules: `HeadlineState/` (main status), `Recommendations/` (rules every 30 s), `Reports/` (in-memory
  journal, lost on restart).
- `HashStore/`, `PatternStore/`, `SignatureStore/`, `Whitelist/`, `Utils/` hold only forwarding headers to
  PhantomCore. Do not put code there.

## Config keys: many do nothing yet

All keys are in `Config/HomeConfigRegistration.hpp` with defaults in the `.cpp`. A literal search found
consumers for: the gate keys above, `Home/Protection/*` (except `Level`, which is
only validated), `Home/Telemetry/OptIn` and `CrashReporting`,
`Home/Update/AutoUpdate` and `NotifyBeforeRestart`, `Home/Scan/QuickScanOnStartup`, `ScheduledScan*`,
`Archives`, `RemovableMedia`, and the popup, progress, tray and sound keys in `Home/UX/`.

The per-feature keys below a gate (for example `Home/Web/PhishingDetection`, `Home/USB/BlockUnknown`,
`Home/Privacy/WebcamProtection`, most of `Home/Gaming/*`) are registered with **no reader found**. Before
putting one in the UI, wire it and add a contract test like `test_pup_block_toggle.py`.

Settings held in `ScanEngine` go through `ApplyEngineConfigPolicies`; engine-independent ones through
`ApplyProtectionPolicies`. The first runs after the engine exists, the second before.

## What works less than its name suggests

- **BrowserProtection** needs `ShadowStrikeNativeHost.exe`, which is not in the repo. Without it, it logs that
  it inspects nothing, so its phishing, ad and tracker checks get no live browsing data.
  `MaliciousDownloadBlocker` is independent: it watches folders with `ReadDirectoryChangesW`.
- **AmsiProvider** must be a DLL for Windows to load it. It is linked into the service EXE, so COM
  registration fails closed and other processes' AMSI scans do not reach it.
- **ZeroTrustGuard**: UI, prompt queue and scoring exist, but no caller found for `Evaluate`.
- **EmailProtection**: the POP3/IMAP/SMTP proxy is off by default (`enableNetworkProxy`).
- The service runs in session 0, so anything relying on user-session hooks or windows (keyboard hooks,
  screenshot blocking, clipboard) needs checking on a real desktop before you call it effective.
