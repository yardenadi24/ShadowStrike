# PhantomXDR: cross-domain layer on top of EDR

**Not live**, for the same reasons as PhantomEDR: the project lists 30 missing files and nothing registers it.
`XDRProductEntry.cpp` defines `BootXDRProduct()`, which starts EDR and then XDR; no caller found.

| Folder | Role |
|---|---|
| `XDRCorrelation/` | correlation engine and rules, incident scoring, storylines |
| `NetworkDetection/` | `NetworkSensor` feeds beacon, DNS, lateral movement and TLS analysers |
| `IdentityProtection/` | Active Directory monitoring, credential theft, identity analytics |
| `EmailThreat/` | email analysis, phishing correlation |
| `SOARLocal/` | local playbook engine |
| `AIAssistant/` | `SOCAssistant`, summaries, query translation |
| `Config/` | XDR config keys |

Data flows sensors, `CorrelationEngine`, `IncidentScorer`, `StorylineBuilder`, `SOCAssistant`. Read `XDRTypes.hpp` first.
