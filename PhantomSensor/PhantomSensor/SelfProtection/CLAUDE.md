# SelfProtection: keeping the product alive

| File | Role |
|---|---|
| `SelfProtect.c` | protected process and path lists |
| `HandleProtection.c` | handle rights to protected processes |
| `FileProtection.c` | protected files, consulted by PreCreate and PreSetInfo |
| `CallbackProtection.c` | detects removal of our kernel callbacks |
| `IntegrityMonitor.c` | hashes our own image |
| `AntiUnload.c` | clears `DriverUnload` at full level |
| `AntiDebug.c`, `FirmwareIntegrity.c` | kernel debugger detection, Secure Boot and ESP checks |

- `SelfProtect.c` uses `EX_SPIN_LOCK`s only. Do not call anything that needs PASSIVE while holding one.
- Protected processes and the install tree are registered by the service after it connects.
- Protection by file name alone is not allowed (`test_self_protection_no_name_whitelist.py`).
- The installer, Windows servicing and uninstall need exemptions. Several contract tests guard them
  (`test_self_protect_installer_exemption.py`, `test_windows_servicing_roots_present.py`,
  `test_uninstall_removes_install_tree.py`). Breaking one can leave a machine that cannot uninstall.
- WerFault can deadlock against this layer, which is why the service disables Windows Error Reporting UI.
