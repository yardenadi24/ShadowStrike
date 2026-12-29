# Scripts

`PowerShellScanner`, `JavaScriptScanner`, `VBScriptScanner`, `PythonScriptScanner`, `MacroDetector` (Office)
and `AMSIIntegration` (uses and monitors Windows AMSI).

- `ScriptsWiring` starts them and offers the dispatch functions; each has a `*Wire.cpp` shim.
- Two routes in: scan engine stage 4.6 for script files, and the process-notify fan-out for command lines.
  The fan-out runs off the kernel reply path, so it can alert and respond but not veto a launch.
- `ScriptThreatResponse.hpp` gates the response on confidence. `KernelBlockTarget.hpp` decides whether a PID
  may be blocked: a result's PID names where the content came from, which can be an innocent host process.
- The Home product's AMSI *provider* is separate: `PhantomHome/AmsiProvider/`.
