---
license: cc-by-sa-4.0
language:
  - en
tags:
  - stem
  - reasoning
  - chain-of-thought
  - mathematics
  - physics
  - science
  - instruction-tuning
  - dpo
  - rlvr
  - sharegpt
  - alpaca
  - chatml
  - preference
  - youai
size_categories:
  - 1K<n<10K
task_categories:
  - text-generation
  - question-answering
pretty_name: "YouAI Data — stem-reasoning-ccbysa-008"
---

# YouAI Data — stem-reasoning-ccbysa-008

## Dataset Description
**YouAI Data — 1,000 STEM training examples** extracted from verified CC-BY-SA expert sources — real domain experts solving real problems, not synthetic LLM generation. Contains 73 step-by-step reasoning chains and 921 instruction/response pairs across 667 unique sources. Every example traces to a source URL, available source metadata, and verified license. Includes 361 DPO preference pairs as a free companion dataset. Includes 900 raw reasoning examples with explicit answer labels suitable for RLVR; the remaining rows are exported in chat/SFT formats only.

## Dataset Summary
- **Version:** v1.0.0
- **Size:** 1,000 examples
- **Domain:** STEM
- **Formats:** ShareGPT, Alpaca, ChatML, DPO Pairs, Raw Reasoning (RLVR-ready rows with explicit answer labels) — JSONL, with matching Parquet for non-empty shards
- **License:** CC-BY-SA-4.0
- **Created on:** 2026-04-30 03:32:56 UTC

## Quality Metrics
- **Mean quality score:** 4.31 / 5.0
- **Min quality score:** 4.3
- **Max quality score:** 4.34
- **Verification:** YouAI multi-stage verification on every example

## Diversity Metrics
- **Unique sources:** 667
- **Unique concepts tagged:** 3,890
- **Difficulty:** introductory: 664 (66%) · intermediate: 159 (16%) · advanced: 177 (18%)
- **No single source exceeds 15% of the dataset**

## What's Included
- **5 export variants:** ShareGPT · Alpaca · ChatML · DPO Pairs · Raw Reasoning
- **DPO preference pairs:** 361 pairs; best-scoring = chosen, lowest-scoring = rejected
- **Raw reasoning rows:** 900 rows with explicit answer labels suitable for RLVR
- **Curriculum splits:** `train-introductory`, `train-intermediate`, `train-advanced`
- **Source provenance:** Per-source public provenance in `provenance.json`
- **Per-example provenance sidecar:** Source metadata in `sidecar/dataclaw_meta.jsonl`

## Verification & Quality Assurance
Every example in this dataset passes a multi-stage review process developed by YouAI:

1. **Automated filtering** — Raw content is scored and filtered for information density, coherence, and domain relevance. Typically 30–40% of raw material is discarded at this stage.
2. **Multi-answer validation** — Multiple independent answers are generated per question. Examples are only retained when answers reach a minimum agreement threshold; conflicting answers are discarded.
3. **Computational verification** — Where applicable (mathematics, code), answers are verified programmatically against ground truth.
4. **YouAI expert review** — A structured human expert review pass is applied to sampled examples across every domain, checking for factual accuracy, logical soundness, and format correctness.
5. **4-signal quality scoring** — Each example carries a composite quality score derived from multiple independent signals. Only examples meeting the minimum threshold are included.

The specific methods, tooling, and thresholds used in our verification pipeline are proprietary to YouAI.

## Decontamination
Decontaminated against GSM8K, MATH, MMLU, HumanEval, MBPP, ARC-Challenge.

Method: 13-gram overlap detection. Zero benchmark test-set overlap.

## Source & Provenance
Every example traces to a specific source with per-example public provenance:
- Source URL, title, channel, and license — in `provenance.json` (per-source summary with timestamp range)
- Per-example provenance metadata — in `sidecar/dataclaw_meta.jsonl`
- Public release bundles exclude internal pipeline metadata, reviewer traces, and scoring internals

All source material is verified as commercially licensable prior to inclusion. No sources with NonCommercial (NC) or NoDerivatives (ND) restrictions are used.

## Data Collection
YouAI Data uses a proprietary autonomous pipeline for discovery, extraction, and quality assurance. The specific discovery methods, sources, and tooling are not disclosed. What we can share:

- All content originates from openly licensed or public domain sources
- Every example is traceable to its original source URL and license
- The pipeline is designed for domain-expert content — university lectures, technical documentation, professional proceedings — not synthetic generation

## How to Use
```python
from datasets import load_dataset

# Load default (ShareGPT, train split)
ds = load_dataset("YouAIData/stem-reasoning-ccbysa-008", split="train")

# Load specific format
ds_alpaca = load_dataset("YouAIData/stem-reasoning-ccbysa-008", data_files="data/formats/alpaca.parquet")

# Load DPO preference pairs (when present)
ds_dpo = load_dataset("YouAIData/stem-reasoning-ccbysa-008", data_files="data/dpo/train-preferences.parquet")

# Load curriculum split
ds_hard = load_dataset("YouAIData/stem-reasoning-ccbysa-008", data_files="data/curriculum/train-advanced.parquet")
```

## Limitations & Biases
English only (v1). Content skews toward university-level formal register. Speaker demographics reflect availability of open-license expert sources.

## Example
A real row sampled from this dataset (ShareGPT format):

```json
{
  "conversations": [
    {
      "from": "human",
      "value": "Prove that the formula (n(n+1))/2 gives the sum of the first n natural numbers."
    },
    {
      "from": "gpt",
      "value": "**Step 1:** The problem requires proving that the formula (n(n+1))/2 equals the sum of the first n natural numbers.\n\n**Step 2:** The base case is when n = 1. The sum of the first 1 natural number is 1, and the formula gives (1(1+1))/2 = 1, which matches.\n\n**Step 3:** Assume the formula holds for some arbitrary positive integer k, meaning the sum of the first k natural numbers is (k(k+1))/2.\n\n**Step 4:** To prove the formula for k+1, add (k+1) to both sides of the assumed equation: (k(k+1))/2 + (k+1) = ((k+1)(k+2))/2.\n\n**Step 5:** Simplify the left side: (k(k+1) + 2(k+1))/2 = ((k+1)(k+2))/2, which matches the formula for k+1.\n\n**Step 6:** By mathematical induction, the formula holds for all positive integers n.\n\n\n**Answer:** The formula (n(n+1))/2 gives the sum of the first n natural numbers for all n ≥ 1."
    }
  ]
}
```

## Citation
```bibtex
@misc{youaidata_stem_reasoning_ccbysa_008,
  title={{stem-reasoning-ccbysa-008}},
  author={{YouAI Data}},
  year={{2026}},
  url={{https://huggingface.co/datasets/YouAIData/stem-reasoning-ccbysa-008}}
}
```

## Training Results — Demonstrated Improvement

We fine-tuned **Qwen3.5-4B (Instruct)** using our STEM 001 10K dataset (~10K examples + ~4K DPO pairs) with LoRA to measure the impact on reasoning benchmarks. The results speak for themselves:

![Benchmark Results](benchmark_lora_qwen35-4b-instruct.png)

| Benchmark | Baseline | + SFT | + SFT + DPO | Improvement |
|-----------|----------|-------|-------------|-------------|
| **GSM8K** | 70.5% | 86.0% | **87.5%** | **+17.0%** |
| **MATH-500** | 28.0% | 50.0% | **54.0%** | **+26.0%** |
| **ARC-Challenge** | 88.5% | 87.5% | **89.5%** | **+1.0%** |

**Training configuration:**
- **Method:** LoRA (r=32, alpha=64) — base model weights frozen
- **SFT:** 1 epoch, lr=5e-5, batch=2, grad_accum=8, packing enabled
- **DPO:** 200 steps, lr=2e-5, beta=0.1, implicit PEFT reference model
- **Hardware:** Single RTX 4090 (24GB), ~2h SFT + ~2.5h DPO
- **Data:** ~10K SFT examples (ShareGPT format) + ~4K DPO preference pairs from our STEM Reasoning v1 dataset

Key takeaways:
- **MATH-500 nearly doubled** (+26%) — our multi-step reasoning chains directly transfer to competition-level math
- **GSM8K jumped +17%** — grade-school math improved dramatically with real expert reasoning examples
- **ARC held steady** — no catastrophic forgetting on science reasoning; DPO even recovered the slight SFT dip
- **DPO adds value on top of SFT** — every benchmark improved or held from SFT to SFT+DPO

These results demonstrate that a single, carefully curated 10K-example dataset from real expert reasoning outperforms what many achieve with 100K+ synthetic examples.

## Commercial Licensing & Exclusive Datasets

Interested in purchasing our full 10K+ CC-BY datasets with exclusive licensing rights? We offer:

- **Standard datasets** — Full verified datasets in 5 formats (ShareGPT, Alpaca, ChatML, DPO, Raw Reasoning rows with explicit answer labels)
- **Exclusive licensing** — 90-day exclusivity on specific domain datasets
- **Custom datasets** — Tailored to your domain, format, and volume requirements

**Contact us:**
- **HuggingFace:** [YouAIData](https://huggingface.co/YouAIData)
- **X / Twitter:** [@YouAIDATA](https://x.com/YouAIDATA)
