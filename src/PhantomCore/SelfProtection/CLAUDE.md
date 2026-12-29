# SelfProtection

User-mode half of self-protection, plus the signature validators the whole engine uses.

| File | Role |
|---|---|
| `DigitalSignatureValidator`, `CertificateValidator` | Authenticode, catalogs, chains, revocation. Used by publisher trust |
| `ProductExecutables.hpp` | the one list of our images, and the test that tells one from an impostor |
| `TamperProtection` | orchestrates the rest |
| `SelfDefense`, `ProcessProtection`, `MemoryProtection`, `RegistryProtection`, `FileProtection` | guard our process, memory, keys, files |
| `AntiDebug` | debugger detection on ourselves |
| `CryptoManager` | encryption and key handling |

- Real enforcement is in the driver. These modules register what to protect and watch for damage.
- Signature checks can deadlock with on-access scanning: verification opens catalog files, which triggers a
  scan, which verifies. That is why `catroot2` is excluded and why verdict work happens on a separate thread.
- Current builds are signed with a development certificate whose private key is public in the repo.
  `ScanEngine::IsFirstPartySigner` matches that name only. A release needs a real certificate and a pin.
