# AI: PhantomCortex inference

**Off at compile time.** `CortexSwitch.hpp` sets `SHADOWSTRIKE_ENABLE_CORTEX` to 0 because no models ship.
Every ML flag defaults from `kCortexEnabled`, so flip the switch there and nowhere else.

| File | Role |
|---|---|
| `PhantomCortex` | public API and ensemble |
| `FeatureExtractor` | feature vectors from PE files, behaviour, memory, network, emulation |
| `ModelInference` | ONNX Runtime C API |
| `ModelCache`, `CortexConfig`, `CortexTypes` | model files, settings, types |

Feature order and size must match training exactly (`PhantomCortex/training/features/` and
`PhantomCortex/training/config/features.yaml`).
A mismatch gives wrong scores without an error. Change both sides together.
