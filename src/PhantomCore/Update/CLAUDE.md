# Update

`UpdateManager` coordinates `SignatureUpdater`, `ProgramUpdater`, `UpdateScheduler`, `UpdateVerifier`,
`DeltaUpdater` and `RollbackManager`.

- `AntivirusService` registers a callback that calls `ScanEngine::ReloadDatabases` after a signature update.
- **No delivery channel yet.** `IUpdateTransport` has one implementation, `LocalFolderTransport`, and no
  caller found that constructs it. The CDN host named in the header is a placeholder.
- Transports deliver bytes only. `UpdateVerifier` must check signature, hash and version (anti-downgrade)
  before anything is applied.
- Settings: `Home/Update/AutoUpdate` and `Home/Update/NotifyBeforeRestart` have consumers and contract tests.
