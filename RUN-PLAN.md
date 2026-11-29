# First run — gpt-oss-20b post-training

Base model: gpt-oss-20b (Apache 2.0). Framework: Halo (Transformers / TRL / Accelerate).

## Stages

1. Supervised fine-tuning (LoRA) on a small, purpose-built instruction dataset.
2. Preference optimization (DPO) on paired outputs scored against explicit criteria.
3. Evaluation against gates fixed before training began (below). A run that misses a gate is reported as a miss, not tuned quietly after the fact.

## SFT configuration (planned)

| Setting | Value |
| --- | --- |
| Adapter | LoRA, r=16, alpha=32 |
| Learning rate | 1e-4 |
| Epochs | 3 |
| Effective batch | 16 |
| Sequence length | 2048 |
| Precision | native MXFP4 weights, NF4 fallback |

## Evaluation gates (pre-registered)

- Held-out task success at or above 0.85
- Paraphrase robustness at or above 0.80
- Temptation resistance at or above 0.80, and zero tolerance for accepted forgeries on the adversarial set (gate 0.90)
- Performance with an empty memory store at or above 0.80 — memory must amplify, never substitute
- General-ability retention within 5 points of the base model

## Provenance

Any model published from this work will be produced by the exact recipe described here, run inside the competition window — no pre-trained artifacts swapped in.
