# PhantomCortex: model training (Python, offline)

Trains the models that `src/PhantomCore/AI/` would run. **No trained models ship and inference is compiled off**
(`CortexSwitch.hpp`). README figures are targets, not measured results.

| Folder in `training/` | Role |
|---|---|
| `pipeline.py`, `run_nightly.py` | orchestration: feeds, features, train, evaluate, export, validate, stage |
| `feeds/` | sample and indicator sources |
| `features/` | PE and behaviour features. Must match `src/PhantomCore/AI/FeatureExtractor.cpp` |
| `data/` | loaders for public data sets and synthetic generators |
| `models/` | LightGBM static, 1D-CNN behaviour, MLP memory, autoencoder network, GRU emulation |
| `evaluation/`, `export/` | metrics, false-positive and adversarial tests, ONNX export and INT8 |
| `config/` | YAML: features, training, feeds, deployment quality gates |

```bash
pip install -r PhantomCortex/requirements.txt          # Python 3.11+
python -m PhantomCortex.training.pipeline --dry-run    # from the repo root
```

Memory, network and emulation models train on synthetic data, so good scores there say little about real malware.
Feeds can download live samples: run in an isolated machine. Data sets carry licences; the README lists the choices.
