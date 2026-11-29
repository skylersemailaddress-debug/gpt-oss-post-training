# gpt-oss-post-training

Hands-on post-training experiments with the gpt-oss model family, run with the Halo framework (White Circle).

## What is here

- `RUN-PLAN.md` — the plan for our first full run on gpt-oss-20b: stages, hyperparameters, and the evaluation gates fixed before the run starts.
- `NOTES.md` — working notes: measured results from our own environment, and pitfalls worth knowing from the Halo gpt-oss cookbook.

## Measured so far

- gpt-oss-20b inference load test on an NVIDIA L4 (GCP, October 2026): ~59.6 tok/s generation in our environment. A baseline familiarity run, before any training.

## Status

First training run in preparation. Receipts will be published here as they land; nothing in this repo reports a result that has not been measured.
