# Syscall: analysis code without an event source

`SyscallMonitor.c` owns the folder: `DirectSyscallDetector`, `HeavensGateDetector`, `NtdllIntegrity`,
`CallstackAnalyzer`, `SyscallTable`, `SyscallHooks`.

**The pipeline is dormant.** `ScMonitorInitialize` runs, but `ScMonitorAnalyzeSyscall`, the entry point
for a syscall event, has no caller outside `SyscallMonitor.c`. PatchGuard forbids hooking the SSDT, so a
real source would have to be something else, such as ETW Threat Intelligence. Consequences:

- Direct-syscall and Heaven's Gate detection do not run on live syscalls.
- `MemoryMonitor` gets no allocation or cross-process-write events.

`malware_tests/direct_syscall.c` and `heavens_gate.c` name this folder as the module under test. Keep the
above in mind when you read their results.
