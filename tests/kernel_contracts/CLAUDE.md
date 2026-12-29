# Contract tests

96 Python files, standard library only. They read the C/C++/QML/WiX sources and assert properties, without building or
loading anything. Covers the driver **and** user mode, installer, UI and tools, despite the folder name.

```bash
python3 -m unittest discover -s tests/kernel_contracts -p "test_*.py"          # all: 1,528 tests, about 1 minute
python3 -m unittest discover -s tests/kernel_contracts -p "test_scan_archives_toggle.py"   # one file
```

- On Linux one test fails on an unmodified tree:
  `ProductProjectBuildabilityContractTests.test_no_user_mode_project_lists_a_source_that_does_not_exist`. The project files name
  13 sources with different letter case. Windows does not care.
- The docstring says which defect a test guards. Read it before changing the code or the test.
- When a refactor breaks a pattern but keeps the property, update the pattern. Do not delete the assertion.
- `test_phantom_sensor_scanner_identity.py` is the largest: port lifecycle, scanner recursion, message protocol, project files.
- Text checks cannot prove runtime behaviour. Back driver changes with a VM run.
