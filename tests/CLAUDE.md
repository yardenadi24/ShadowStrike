# Tests

| Folder | What | Runs on |
|---|---|---|
| `unit/` | GoogleTest per module | Windows |
| `integration/` | GoogleTest across modules | Windows |
| `kernel_contracts/` | Python checks over source text, see its CLAUDE.md | any OS |
| `test_main.cpp` | runner; redirects TEMP to a per-run sandbox and removes it | |
| `link_seams.cpp` | stubs for symbols PhantomCoreLib expects from its host binary | |

All C++ tests build into one binary, `bin\Release\phantom-tests.exe` (`PhantomTests.vcxproj`).

```powershell
.\tools\Invoke-HostGate.ps1 -Filter 'ScanEngine*'          # build and run a subset
.\tools\Invoke-HostGate.ps1 -NoBuild -Filter 'ScanEngine*'  # run only
```

The gate exists because unbounded builds once locked up the host. It needs 12 GB free and no running VMware VM.

- Add new files to `PhantomTests.vcxproj`. Fixture names must be unique across the binary; a build target checks.
- A module named in a `*_stubs.cpp` file is **replaced**, not tested. `COVERAGE_GAP_REPORT.md` (2026-08-14) lists modules
  without tests.
- Make tests able to fail. Prove a positive case first (a known hash is found) before asserting an absence.
  `tools/Invoke-UnitMutations.ps1` applies deliberate breakages to check this.
- Never put real malware or an unbroken EICAR string in a test; the product or Defender will quarantine it.
