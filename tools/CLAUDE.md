# Tools (PowerShell, Windows)

| Tool | Use |
|---|---|
| `Invoke-HostGate.ps1` | build `phantom-tests` and run tests with time and memory limits |
| `Invoke-Commit.ps1` | commit an exact file list after message checks |
| `Invoke-UnitMutations.ps1` | break code on purpose and confirm that tests notice |
| `Watch-HostMemory.ps1` | host memory watchdog |
| `phantom-sigbuild/` | builds `signatures.sdb` from `content/`; filters rules without a licence |
| `content/Build-MalwareHashSeed.ps1` | regenerates `content/hashes/loldrivers.txt` |
| `content/Build-VulnerableDriverDb.ps1` | regenerates `Core/System/VulnerableDriverData.generated.inc` |

## `vm-harness/`

Drives a VMware guest named `PRODUCT_TESTS`. `COMMANDS.txt` is a quick reference for use inside the guest.

| Script | Use |
|---|---|
| `Invoke-PhantomDeploy.ps1` | build, package, sign, stage and submit a VM job. The authority on how the MSI is built |
| `Invoke-VmTestRun.ps1`, `Invoke-VmBatchRun.ps1` | install, reboot, soak, collect logs |
| `Invoke-VmVerifierRun.ps1` | run the driver under Driver Verifier. Use for every kernel change |
| `Invoke-VmMemoryProbe.ps1`, `Measure-PhantomStall.ps1` | memory and stall measurements |
| `Watch-VmMemory.ps1` | stops the VM if the host runs low |
| `PhantomVm.psm1` | shared functions. Go through it, never raw `vmrun` |

Never run the driver, `Disable-DefenderForTest.ps1` or `malware_tests` on a real machine.
