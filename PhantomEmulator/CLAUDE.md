# PhantomEmulator: run a sample without running it

In-house x86/x64 emulator with a fake Windows. It interprets instructions in software, so the sample never executes
on the real CPU. Compiled into PhantomCoreLib; the engine uses it through `Core/Engine/EmulationEngine.cpp` in scan
stage 8, on deep scans only.

Entry point: `Integration/EmulationSession` (`EmulatePE`, `EmulateShellcode`, `EmulateBuffer`). One session per sample.
`RequestAbort()` is safe from other threads.

| Folder | Role |
|---|---|
| `Core/CPU/` | registers, flags, `Executor/*Ops.cpp` by instruction family (integer, FPU, SSE to AVX-512, AES, CET) |
| `Core/CPU/Executor/Decoder/` | the emulator's own decoder, separate from `PhantomDisassembler` |
| `Core/Memory/` | guest memory with permissions, access and taint tracking |
| `Core/Loader/` | PE and shellcode loading, imports, exports, relocations, TLS, API-hash resolution |
| `Core/Threading/`, `Core/WoW64/` | guest threads, 32-bit on 64-bit and Heaven's Gate |
| `Core/Kernel/` | driver loading, MSRs, ring transitions, fake kernel structures |
| `Core/CLR/` | .NET metadata and MSIL interpreter |
| `Core/JIT/`, `Core/Accel/` | JIT (off by default), SIMD scanning and crypto detection |
| `VirtualOS/` | fake file system, registry, processes, network, and `AntiEvasion/` to look like a real PC |
| `WinAPI/` | `APIDispatcher` plus one folder per DLL |
| `Analysis/` | behaviour, API sequences, crypto, IOC, unpacking, MITRE, scoring |
| `Integration/` | session, result conversion, YARA on guest memory |
| `Common/` | `Config.hpp` (all limits and switches), types, errors |

## Flow

Load image, build the virtual OS, register API handlers, run the CPU loop. A call to an API hook address goes to
`APIDispatcher`, which reads arguments, calls the handler, records the call and sets the return value. After the run,
numbered post-analysis steps feed `ThreatScorer`, and `ResultConverter` produces the engine's result.

## Adding things

- **API**: handler in the DLL's file under `WinAPI/`, registered in that DLL's `Register*` function. Unknown APIs are
  blocked by default, so a missing API often explains a sample stopping early.
- **Instruction**: decoder entry, executor in the right `*Ops.cpp`, unit test in `tests/unit/emulator_unit`.

## Rules

- Guest input is hostile. Check every address, length and size; never hand a guest value to a host API.
- Guest network is off by default and must stay simulated.
- Respect limits: instructions, wall time, memory, API calls. `FastScanConfig` allows 5 M instructions and 5 s.
- `JITCompiler.cpp` needs the x64-hosted compiler (heap limit).
- `Integration/KernelIPCBridge` serves `\\.\pipe\PhantomSensorEmulation`, but no caller found and the driver never opens it.
