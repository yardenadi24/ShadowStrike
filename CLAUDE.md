# ShadowStrike Phantom: map for Claude sessions

Open source Windows antivirus/EDR: a kernel minifilter driver (`PhantomSensor`) plus a user-mode
service built from a product-neutral engine (`PhantomCore`) and a product layer (`PhantomHome` is the
only product that is wired up). AGPL-3.0, alpha. Written against upstream commit `2f444361`.

Each component below has its own CLAUDE.md. Read the one for the folder you are working in.

## Read this first

- **Trust code, not headers.** File headers and README files say "enterprise-grade" about everything
  and often describe features that are planned or dormant. Check for callers before you explain how
  something works. The files here list what was found dormant; `no caller found` means a repo-wide
  grep at the commit above, so repeat the grep before relying on it.
- **`ARCHITECTURE.md` is stale**: it describes `Drivers/` and `src/<Module>` layouts that no longer exist.
  `PhantomSensor/Build` and `PhantomSensor/Install` scripts still use the old `ShadowStrikeFlt` name.
- **`CLAUDE.md` is listed in `.gitignore`.** Add new ones with `git add -f`. Files already tracked
  update normally.
- **Windows only.** Nothing C/C++ here builds on Linux. On Linux you can read, edit, and run the
  Python contract tests.
- **This is a fork** of `ShadowStrike-Labs/ShadowStrike`, whose history was rewritten once. If a
  pull reports unrelated histories, compare trees before merging.
- Comments that explain a past defect ("MEASURED", "THE DEFECT", task numbers) record why code has
  its present shape. Read them before simplifying anything nearby.

## How the pieces fit

```
 app opens/writes/executes a file, starts a process, loads an image, edits the registry
        |
 PhantomSensor.sys  (minifilter + Ps/Ob/Cm callbacks + WFP)       PhantomSensor/
        |  FltSendMessage over \ShadowStrikePort (deadline 50-500 ms, fails open)
 IPCManager -> RealTimeProtection                                 src/PhantomCore/{Communication,RealTime}
        |                         \-> deferred deep-scan queue (no deadline)
 ScanEngine: whitelist, hash, threat intel, YARA, documents,
             scripts, archives, heuristics, emulation, zero-day   src/PhantomCore/Core/Engine
        |                                    \-> PhantomEmulator, PhantomDisassembler
 verdict back to the driver; quarantine / alert / report
        |
 ServiceCommunicator, \\.\pipe\ShadowStrikeServicePipe            src/PhantomCore/Service
        |
 ShadowStrikePhantomUI.exe (Qt6/QML) and ShadowStrikePhantomTray.exe   src/Products/Community/PhantomHome/UI
```

The service process also hosts the Home modules (web, banking, USB, privacy...), started by
`HomeProductOrchestrator` through the `ProductExtensions` hook.

## Component map

| Path | What it is | State |
|---|---|---|
| `PhantomSensor/` | Kernel driver, C, WDK | Active |
| `src/PhantomCore/` | Engine, C++23 static lib | Active |
| `src/Products/Community/PhantomHome/` | Consumer product: modules, UI, tray, installer helper | Active target |
| `src/Products/Community/PhantomEDR/`, `PhantomXDR/` | EDR and XDR layers | Not buildable or wired now |
| `PhantomEmulator/` | x86/x64 user and kernel emulator | Used by the engine (deep scans) |
| `PhantomDisassembler/` | Standalone x86-64 decoder/formatter | Used by AntiEvasion |
| `PhantomCortex/` | Python training pipeline for ML models | Offline; ML is compiled off |
| `Fuzzer/` | In-house fuzzer and harnesses | Windows build |
| `tests/` | GoogleTest unit/integration, Python kernel contracts | Active |
| `tools/` | Build gate, VM harness, signature DB builder | Active |
| `content/` | Detection content compiled into `signatures.sdb` | Active |
| `packaging/` | WiX installer and dev signing | Active |
| `dashboard/` | React web dashboard | No running backend, see its file |
| `malware_tests/` | Attack simulators for the driver, VM only | Manual |
| `include/`, `vendor/`, `src/PhantomCore/External/` | Third-party code | Do not edit |
| `build/`, `bin/`, `fuzz_smoke_workspace/`, `PhantomSensor/*.dmp`, `*_analysis.txt` | Committed artifacts and debugging leftovers | Ignore |

## Projects (`ShadowStrike.sln`, VS 2022, x64)

| Project | Output |
|---|---|
| `PhantomCoreLib.vcxproj` | static lib: PhantomCore, PhantomEmulator, PhantomDisassembler, some Home files |
| `ShadowStrikePhantomService.vcxproj` | service exe, `SHADOWSTRIKE_PRODUCT_HOME=1` |
| `ShadowStrikePhantomUI.vcxproj`, `ShadowStrikePhantomTray.vcxproj` | Qt UI, Win32 tray |
| `ShadowStrikeDriverResume.vcxproj` | elevated install helper |
| `PhantomSigBuild.vcxproj` | `phantom-sigbuild.exe` |
| `PhantomTests.vcxproj` | `phantom-tests.exe` (built directly, not through the solution) |
| `PhantomSensor/PhantomSensor.vcxproj` | `PhantomSensor.sys` |
| `PhantomEDR.vcxproj`, `PhantomXDR.vcxproj` | each lists 30 sources that do not exist |

New source files must be added to the vcxproj by hand; there is no globbing. Release builds use full
`/LTCG` on purpose (`Directory.Build.targets`): incremental LTCG once kept stale code and crashed the
service. `Directory.Build.props` forces the x64-hosted compiler.

## Build and test

```powershell
.\tools\Invoke-HostGate.ps1 -Filter 'SuiteName*'   # build phantom-tests, run a subset
.\tools\Invoke-HostGate.ps1 -Full                  # build, whole suite, contract tests
```

```bash
python3 -m unittest discover -s tests/kernel_contracts -p "test_*.py"   # any OS, about 1 minute
```

On a case-sensitive filesystem exactly one contract test fails before any change of yours:
`test_no_user_mode_project_lists_a_source_that_does_not_exist`, because 13 project entries differ from
the file names only in case. CI (`kernel-contracts.yml`) runs on Ubuntu.

Contract tests match source text. Renaming a function, reordering a check or rewording code in the
driver or service can fail them; that is intended. Read the failing test's docstring first.

## Conventions

- Kernel: C, tagged pool allocations, IRQL annotations, warnings as errors.
- User mode: C++23 in practice (`CONTRIBUTING.md` says C++20), `Instance()` singletons, pImpl,
  `noexcept` boundaries, `SS_LOG_*` or `Utils::Logger`.
- License header on every source file.
- Commit messages: imperative subject under 70 characters. `tools/Invoke-Commit.ps1` also requires
  ASCII and no first person.
- User-visible settings must work: a toggle in the UI needs a consumer in the service, and usually a
  contract test named `test_<setting>_toggle.py`.

## Runtime locations

| What | Where |
|---|---|
| Install | `C:\Program Files\ShadowStrike\Phantom\` |
| Data, quarantine, state | `C:\ProgramData\ShadowStrike\{Data,Quarantine,State}` |
| Logs | `C:\ProgramData\ShadowStrike\Logs\PhantomHome.Service.{log,boot.log,trace.log}` |
| Service name | `ShadowStrikePhantomService` |
| Driver service | `PhantomSensor` (demand start, altitude 385210) |

## Suggested reading order for learning the design

1. `PhantomSensor/PhantomSensor/Callbacks/FileSystem/PreCreate.c`: how an open is held and judged.
2. `PhantomSensor/PhantomSensor/Communication/ScanBridge.c`: asking user mode, and failing open.
3. `src/PhantomCore/RealTime/RealTimeProtection.cpp`, `OnKernelFileScan`.
4. `src/PhantomCore/Core/Engine/ScanEngine.cpp`, `ScanFileInternal`.
5. `src/PhantomCore/Service/AntivirusService.cpp`: startup order.
