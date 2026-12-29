# Memory: in-memory attack detection

`MemoryMonitor.c` owns this folder and starts the other detectors. `MemoryScanner.c` is started
separately by `DriverEntry.c`.

| File | Detects |
|---|---|
| `InjectionDetector.c` | code injection sequences |
| `HollowingDetector.c` | process hollowing and ghosting |
| `ShellcodeDetector.c`, `HeapSpray.c`, `ROPDetector.c` | shellcode, sprays, ROP chains |
| `SectionTracker.c`, `VadTracker.c` | section objects, address-space changes |
| `MemoryScanner.c` | pattern scan of process memory |

**Limit:** Windows gives drivers no callback for `NtAllocateVirtualMemory` or `NtWriteVirtualMemory`.
`MemoryMonitor`'s allocation and cross-process-write inputs come only from `SyscallMonitor`, whose entry
point has no caller. Those two feeds are dormant. Process, thread and image callbacks still feed the
rest. User mode covers injection separately in `src/PhantomCore/Core/Process/`.

Reading another process's memory needs PASSIVE_LEVEL, attach/detach and SEH around every access.
