# Poker44-gen18_3

Minimal release repository for Poker44 miner runtime scoring.

This repository is a standalone miner variant prepared for production rollout with the gen18_tens3_0_985212 TorchScript scorer and a 0.985212 decision threshold.

## Quick start

```bash
git clone https://github.com/tomkaba/poker44-miner-gen18_3.git
cd poker44-miner-gen18_3
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

## Run Miner

```bash
python neurons/miner.py
```

or legacy wrapper:

```bash
./start_miner.sh HOTKEY_ID[,HOTKEY_ID2,...]
```

## Implementation

- Launcher: start_miner.sh
- Scorer entrypoint: poker44/miner_heuristics.py
- Entry point: neurons/miner.py
- Runtime model: weights/gen18_tens3_0_985212.ts

Base release lineage: gen18_1 with TorchScript artifact replaced by gen18_tens3_0_985212 and decision threshold set to 0.985212.

Manifest implementation SHA256 is computed from:

- start_miner.sh
- weights/gen18_tens3_0_985212.ts
- neurons/miner.py
- poker44/__init__.py
- poker44/base/miner.py
- poker44/base/neuron.py
- poker44/miner_heuristics.py
- poker44/utils/config.py
- poker44/utils/misc.py
- poker44/utils/model_manifest.py
- poker44/validator/synapse.py
