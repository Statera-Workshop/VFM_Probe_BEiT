# VFM_Probe_BEiT

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | Crop36 (frozen pretrained features, linear probe) |
| Verdict | **pass** - pretrained features beat random init |
| Metric | probe top1 = **0.8165** (reference: chance / trivial baseline = 0.4317) |
| Compute | 0.013 GPU-h on one RTX 4090, seed 777 |


## Notes

hf:microsoft/beit-base-patch16-224-pt22k; frozen features, mean-pooled; 10000 train crops

## Method and Workshop deviations

See the docstring at the top of `code/probe.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/probe.py --model beit
python - <<'EOF'
import json; print(json.load(open("runs/probe_beit/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
