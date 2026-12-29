# DriverResume: elevated install helper

`ShadowStrikeDriverResume.exe`, run by the MSI and after reboot. MSI cannot install a test-signed file-system
driver on its own, because test signing must be on first and that takes a reboot.

| Mode | Use |
|---|---|
| `--stage1`, `--stage1-msi` | from the MSI: check Secure Boot, enable test signing, schedule stage 2 or install now |
| `--stage2` | SYSTEM task after reboot: install and start the driver |
| `--install-now`, `--uninstall` | direct install or removal |
| `--install-root-cert [path]` | import the signing certificate |
| `--start-service`, `--service-watchdog` | start the service if SCM gave up at boot |

- `DriverInstaller` copies the `.sys` with write-then-move and creates the service and altitude keys.
- `Stage1Diagnostics` writes `%ProgramData%\ShadowStrike\State\driver-stage1.json`. The bootstrapper reads it, so
  do not rename the file or its fields.
- Stage 1 refuses to continue when Secure Boot is on.
- `DefenderExclusions` is best effort and must never fail an install.
- This program changes boot configuration and root certificates. Test in a VM snapshot only.
- C++20, warnings as errors. Tests: `tests/unit/installer_unit`.
