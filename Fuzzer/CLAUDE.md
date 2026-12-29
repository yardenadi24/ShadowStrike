# Fuzzer

In-house mutation fuzzer, `ShadowStrikeFuzzer`, built from `Fuzzer.vcxproj` (Windows).

```
ShadowStrikeFuzzer --fuzz-<target> <workspace-dir> [--iterations N] [--duration N] [--max-size N]
ShadowStrikeFuzzer --list-targets
```

Targets include `pe`, `disasm`, `emu-decoder`, `emu-execution`, `emu-pe`, `scan-engine`, `ipc`, `service-proto`, `parsers`, `threatintel`,
`signature-pattern`, `script-scanner`. Run with no arguments for the full list.

- `src/*Harness.cpp` (26) turn bytes into calls on real code. `src/FuzzLoop.cpp` and `MutationEngine.cpp` drive them.
- `src/*DepsStub.cpp` replace dependencies so a harness links alone. A harness therefore tests its target against stubs,
  not the whole product. Check the stub before you trust a clean run.
- The `*Catalog`, `*Pipeline`, `CampaignPlanner` and `*Runtime` files describe and export campaign plans; they do not fuzz.
- Crashes and corpora go to the workspace. `fuzz_smoke_workspace/` is a committed sample.

New target: header in `include/ShadowStrike/Fuzzer/Harnesses/`, source, option in `main.cpp`, project entries. Put a
reproduced crash into a unit test.
