# Detection content

`phantom-sigbuild` compiles this folder into one `signatures.sdb`:

```powershell
bin\Release\phantom-sigbuild.exe --out signatures.sdb --content content --overwrite
```

| Path | Content |
|---|---|
| `hashes/*.txt` | `TYPE:HASH:NAME:LEVEL`. `loldrivers.txt` is generated; `eicar.txt` is by hand |
| `patterns/*.patterns` | byte patterns |
| `yara/` | not committed. Put a YARA-Forge package here; rules without a licence are filtered out at build time |
| `psl/public_suffix_list.dat` | public suffix list for `Utils/DomainUtils`, shipped as is |

- Use SHA-256: the scan engine looks up no other hash type.
- Add only content with a licence that allows redistribution, and record the source.
- Test new patterns against clean Windows files. A bad signature can quarantine system files.
