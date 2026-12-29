# Packaging

WiX v5 (v4 schema). `tools/vm-harness/Invoke-PhantomDeploy.ps1` is the authority for the build command; it takes the
version from `src/VersionInfo.h`. Version numbers in comments and wixproj defaults are old.

| File in `installer/` | Role |
|---|---|
| `Product.wxs` | MSI, custom actions that call `ShadowStrikeDriverResume.exe` |
| `Components.wxs` | service, UI, tray, runtimes, shortcuts, ProgramData folders with ACLs |
| `ContentComponent.wxs` | `signatures.sdb`, public suffix list, data and model folders |
| `DriverComponent.wxs` | stages the driver files; does not register the driver |
| `DriverInstallCA.wxs` | empty, kept for old scripts |
| `Bundle.wxs` | bootstrapper: VC++ runtime, then the MSI |
| `QtHarvest.wxs` | generated into `build/installer/`, not here |

- Leaving out one of the six sources still builds an MSI, but without the driver or the signatures.
- Upgrade codes and component GUIDs are permanent.
- `signing/ShadowStrike-Dev.pfx` and its password are public on purpose, for local tests only. A machine that trusts this
  certificate trusts anyone who has the repo, so install only in test VMs.
- VM checklist: `docs/testing/PhantomHome-VM-Smoke.md`.
