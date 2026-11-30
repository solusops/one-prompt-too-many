# Does Multi-Turn Prompting Still Cost LLMs Creative Integrity?

[![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8C1B13)](https://openreview.net/forum?id=HC5X6bIT3y)
[![Dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Dataset-yellow)](https://huggingface.co/datasets/SolusOps/incremental-instruction-creative-writing)

A paired benchmark for measuring whether language models keep a story coherent when a
creative brief is revealed across several turns instead of all at once.

## Overview

Writers rarely settle a brief before drafting. This study asks whether a model can
incorporate requirements introduced after writing has begun without losing the coherence
of what it has already written.

The benchmark contains **120 human-authored short-story tasks** across six genres, each in
two delivery conditions: `FULL`, where the complete specification arrives in one turn, and
`SHARDED`, where the same requirements arrive over 5–9 turns while earlier responses stay
in context. Six open-weight generators produce **1,440 final responses** (720 matched pairs),
and three automated judges score every response on adherence and four writing-quality
dimensions. Two human studies accompany the automated evaluation: 50 pointwise pairs rated
by three annotators, and 30 blind pairwise cases.

## Headline result

Creative Integrity (CI) combines requirement adherence with narrative coherence,
`CI = A · (S − 1) / 4`. Incremental delivery retains only **67.0–69.4%** of the Creative
Integrity reached when the brief arrives in one turn, depending on the judge.

| Judge | Retention (ICIR) | 95% CI |
| --- | --- | --- |
| Claude Sonnet-5.5 | 67.0% | [64.0, 70.1] |
| Gemini 3.5 Flash | 67.3% | [63.8, 70.7] |
| ChatGPT Terra-5.6 | 69.4% | [65.6, 73.2] |

The decline in narrative coherence persists on pairs where a judge assigned identical
adherence scores to both versions, so missing requirements alone do not explain it:
coherence drops by 0.366, 0.623 and 0.307 points (Claude, Gemini, ChatGPT) within each
judge's equal-adherence subset.

## Data

The benchmark, all final generations, automated judge scores and both human studies are
released on Hugging Face:

**https://huggingface.co/datasets/SolusOps/incremental-instruction-creative-writing**

| Artifact | Count |
| --- | --- |
| Benchmark tasks | 120 |
| Final responses | 1,440 |
| Matched pairs | 720 |
| Pairs complete across all three judges | 717 |
| Automated judge scores | 4,320 |
| Human pointwise pairs | 50 (3 annotators) |
| Human pairwise cases | 30 |

## Links

- Paper (OpenReview): https://openreview.net/forum?id=HC5X6bIT3y
- Dataset (Hugging Face): https://huggingface.co/datasets/SolusOps/incremental-instruction-creative-writing

## Contact

Anshuman Singh — anshumanr434@gmail.com
