# Results and reproduction

**Selective Answer Replacement in Frozen Language Models** — Jubba Smail and
Massa Baali. [arXiv:2612.48651](https://arxiv.org/abs/2612.48651).

Read the [paper](https://arxiv.org/pdf/2612.48651v1) and
[extended results](https://arxiv.org/src/2612.48651v1/anc/extended_results.pdf)
for the complete tables, grading contracts, intervals and limitations.
The [artifact index](https://github.com/OVRLab/Granite-Jev---Improving-Small-Language-Models-with-Selective-Verification/blob/main/research/artifact_index_20261107.md)
provides the public numerical reproduction package and the study-source snapshots.

## Primary choice-task results

Accuracy uses the prespecified strict final-choice parser. Gains are absolute
percentage points with paired 95% confidence intervals.

| Task / generator | Greedy | SAR–Jev | Gain [95% CI] |
| --- | ---: | ---: | ---: |
| ARC-Challenge / Granite 4.0–1B | 66.23% | 71.25% | +5.02 [4.02, 6.05] |
| ARC-Challenge / Granite 4.2–3B | 83.91% | 86.81% | +2.90 [2.12, 3.74] |
| CommonsenseQA / Granite 4.0–1B | 48.89% | 52.99% | +4.10 [3.22, 5.02] |
| CommonsenseQA / Granite 4.2–3B | 73.05% | 75.10% | +2.05 [1.28, 2.84] |

The 1,069 ARC-Challenge and 1,221 CommonsenseQA questions each have three
separate sample-and-verification draws sharing the greedy answer. All four
contrasts have Holm-adjusted p < .001. The deployed policy uses one alternative.

## Common mathematics comparison

GSM8K uses 1,319 test questions per generator with a common BF16, zero-shot,
1,024-new-token contract. These are numeric-answer scores, not validation of the
generated derivations or compliance with the requested answer format.

| Generator | Greedy | SAR–Jev | Gain |
| --- | ---: | ---: | ---: |
| Granite 4.0–1B | 70.89% | 77.79% | +6.90 pp |
| Phi-4-mini-instruct | 89.92% | 92.22% | +2.30 pp |
| Qwen3.5–4B | 91.81% | 93.56% | +1.74 pp |

All three accuracy contrasts pass the study's nine-test Holm adjustment. Its
six development-selected-margin loss comparisons establish no held-out advantage.
This download runs Granite 1B only; the other generators use the study sources.

## Interpretation and controls

Verification can correct an initially wrong answer and can spoil an initially
correct answer. The paper separates those transitions and the availability of a
correct candidate. Jev, Clef and OpenAI's decision model also score identical
saved answers; the tested development-selected margins do not establish a better
correction–regression balance than zero margin under the registered loss.

Results depend on the comparison and grading rule. For example, Vote-3 exceeds
SAR–Jev on strict 1B CommonsenseQA accuracy (62.90% versus 52.99%). The measured
serial deployment cohort has roughly threefold median latency versus greedy.
These findings do not establish universal improvement or an equal-cost advantage.
The paper includes broader tasks, candidate-construction controls, open-verifier
comparisons, adverse outcomes and grading limitations; the complete evidence
remains in the public paper and reproduction package.

## Reproduction scope

The numerical package replays saved, answer-free outcomes, regenerates tables and
checks their agreement with the published manuscript. It needs no model weights,
GPU or provider credentials. It does not rerun inference or independently validate
all original grading. Fresh model/API evaluation requires the original datasets,
protocols, model versions and the researcher's own credentials and compute.

Use the source-snapshot mapping in the artifact index for historical experiment
code. The snapshots preserve original included file bytes and record the original
source commit separately from the clean publication repository's Git history.
