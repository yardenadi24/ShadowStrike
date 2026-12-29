# AntiEvasion: detecting malware that hides from analysis

These detectors inspect **other processes and files** for evasion techniques. They do not hide the product.

| Detector | Looks for |
|---|---|
| `DebuggerEvasionDetector`, `VMEvasionDetector`, `SandboxEvasionDetector`, `EnvironmentEvasionDetector` | code that probes for debuggers, VMs, sandboxes, analysis hosts |
| `TimeBasedEvasionDetector`, `NetworkBasedEvasionDetector`, `ProcessEvasionDetector` | sleeps and timing checks, connectivity checks, process tricks |
| `PackerDetector` | packers and protectors |
| `metamorphic_polymorphicdetector` | self-modifying code. The class is `MetamorphicDetector`; EDR/XDR projects list an old filename |

- `*_x64.asm` files hold CPUID, RDTSC and similar primitives (MASM).
- Code scanning uses `PhantomDisassembler`, so results rest on decoded instructions, not raw bytes.
- `RealTimeProtection` owns their lifecycle and calls them from process notifications inside a time budget.
- Ordinary software also checks for VMs and debuggers. A single weak signal must not convict; see
  `test_vm_evasion_code_evidence.py` and `test_debugger_evasion_handle_holders.py`.
