# PhantomDisassembler

Standalone x86-64 decoder, namespace `Phantom::Disasm`. Include `PhantomDisasm.hpp`.

| File | Role |
|---|---|
| `Types.hpp` | mnemonics, registers, categories, status codes |
| `Instruction.hpp` | `DecodedInstruction`, `DecodedOperand` |
| `Decoder.*` | prefixes, VEX/EVEX, opcode, ModRM/SIB, operands |
| `Formatter.*` | Intel-syntax text into a caller's buffer |

`Decoder::Init(mode)`, then `DecodeFull(buffer, length, instruction, operands)` in a loop. The `Disassemble()` helper builds a
new decoder on each call, so use it for one-off work only.

Users: the detectors in `src/PhantomCore/AntiEvasion/`. The emulator has its own decoder in
`PhantomEmulator/Core/CPU/Executor/Decoder/`, so a decoding bug may need fixing in both.

Input is untrusted: respect `length`, never read past it. Tests: `tests/unit/disassembler_unit`; fuzzing: `--fuzz-disasm`.
