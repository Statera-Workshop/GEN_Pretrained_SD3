# GEN_Pretrained_SD3

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `content_generation.image_generation` |
| Learning paradigm (method) | multi-stage (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | 8 text prompts |
| Verdict | **pass** - stable, prompts matched |
| Metric | CLIP margin (own prompt - other prompts) = **0.1613** (reference: chance / trivial baseline = 0.0) |
| Compute | 0.045 GPU-h on one RTX 4090, seed 777 |


## Notes

Stable Diffusion 3 Medium, no T5 encoder, 28 steps; top-1 prompt retrieval 8/8; peak VRAM 8.0 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/pub4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/pub4.py --model sd3
python - <<'EOF'
import json; print(json.load(open("runs/pub4_sd3/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
