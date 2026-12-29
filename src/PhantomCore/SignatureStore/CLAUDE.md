# SignatureStore, HashStore, PatternStore, FuzzyHasher

One memory-mapped file, `signatures.sdb`, holds hashes, byte patterns and compiled YARA rules.

| Class | Role |
|---|---|
| `SignatureStore` | facade used by `ScanEngine`, combines the three stores |
| `HashStore` (`../HashStore/`) | buckets per hash type, B+tree index, Bloom filter |
| `PatternStore` (`../PatternStore/`) | Aho-Corasick for many patterns, Boyer-Moore and SIMD for single ones |
| `YaraRuleStore` | libyara wrapper, compiled rules |
| `SignatureIndex*` | the B+tree with copy-on-write updates, split over several files |
| `SignatureBuilder`, `sig_builder_*`, `batch_sig_builder` | writes the database |
| `SignatureFormat` | on-disk layout; `pragma_pack.h` controls packing |
| `FuzzyHasher` (`../FuzzyHasher/`) | own CTPH implementation: rolling hash, digest, edit distance |

- The database is built by `tools/phantom-sigbuild` from `content/`, shipped by the installer, then copied
  from the install directory to the data directory (`Utils/DataStorePaths`).
- Layout changes need matching builder, reader and version changes, plus a rebuilt database. An old file
  mapped with a new struct is memory corruption, not a parse error.
- `HashStore` supports MD5 to TLSH, but the scan engine looks up SHA-256 only.
- An empty Bloom filter answers "not present" to everything. Tests must first prove a known hash is found.
- YARA load verifies a checksum (`test_yara_load_verifies_checksum.py`).
- Two filenames differ in case from the project file: `SIMD_matcher_impl.cpp`,
  `SignatureIndex_modification.cpp`.
