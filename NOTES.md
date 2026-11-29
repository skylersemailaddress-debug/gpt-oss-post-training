# Working notes

## From our own environment

- gpt-oss-20b loads and generates cleanly on a single NVIDIA L4 (24 GB) in MXFP4; measured ~59.6 tok/s in an October 2026 load test on GCP. Comfortable headroom for LoRA-scale post-training of the 20b; the 120b is a different weight class and wants H100-class hardware.

## From the Halo gpt-oss cookbook (read before your first run)

- A wrong chat template can leave a training run optimizing almost no tokens while the loss still looks near zero — a run can look perfect and teach nothing. Verify token counts, not just loss.
- Training data placed in the wrong channel can suppress the model thinking channel on nearly every prompt afterward. Channel discipline is part of data prep, not an afterthought.

Both traps are cheap to check for and expensive to discover late.
