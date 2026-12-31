# Selective Answer Replacement in Frozen Language Models

**Jubba Smail and Massa Baali** · [arXiv:2612.48651](https://arxiv.org/abs/2612.48651)

SAR compares a frozen language model's greedy answer with one sampled alternative.
An external verifier scores the pair; the sample replaces greedy only when its
score exceeds greedy by the chosen margin. The downloadable demonstration uses
Granite 4.0–1B, Jev and a strict margin greater than 0.05.

## Start here

| Goal | Open |
| --- | --- |
| Read the paper | [Latest arXiv paper](https://arxiv.org/pdf/2612.48651) |
| Try SAR on your own prompt | [Standalone runner](releases/granite-jev-1b-sampling/README.md) · [Hugging Face](https://huggingface.co/OVRLab/granite-jev-1b-sampling) |
| Check the reported results | [Paper and reproduction package](https://github.com/OVRLab/Granite-Jev---Improving-Small-Language-Models-with-Selective-Verification) |
| Find the exact study code | Source snapshots below |
| Cite the work | [CITATION.cff](CITATION.cff) |

## Study source snapshots

Each download contains the relevant scientific implementation, its required
source dependencies, original study protocol and a per-file SHA-256 manifest.
The included original files are unchanged. These are curated exports from the
listed source commits; their Git history is not part of the archive.

| Study | Download | Original source |
| --- | --- | --- |
| Primary choice tasks, broader tasks and deployment | [Source ZIP](experiments/primary-and-breadth.zip) | `5eeaacd` |
| Qwen and Phi choice-task comparisons | [Source ZIP](experiments/family-transfer.zip) | `4db8b59` |
| Common GSM8K comparison | [Source ZIP](experiments/mathematics.zip) | `f581539` |
| Candidate construction | [Source ZIP](experiments/candidate-construction.zip) | `aefa44d` |
| Open-verifier construction comparison | [Source ZIP](experiments/open-verifier.zip) | `11a1ac9` |
| Jev, Clef and OpenAI decision-verifier comparison | [Source ZIP](experiments/decision-verifiers.zip) | `c366e7d` |

[Archive checksums](experiments/SHA256SUMS) · [Complete source provenance](experiments/manifest.json)

Numerical reproduction uses saved, answer-free outcomes and needs no GPU or
provider account. Fresh model/API evaluation requires the original datasets,
study-specific configurations and your own credentials and compute. The standalone
runner demonstrates the policy; it is not the full benchmark harness.

## Versions and scope

This repository contains the reproducibility artifacts for arXiv v1 (December
2026). The paper link above opens the current arXiv version; these study artifacts
remain tied to v1 until a separately identified release is provided.
Its fresh publication history contains the paper artifacts. Older Git commit URLs
from historical release documentation refer to the original working repository;
use the source-snapshot mapping above to retrieve the corresponding scientific
files. Original commit IDs are provenance identifiers, not commits in this new
publication repository. The Hugging Face revision cited by arXiv remains available.

The method can correct errors and can also replace a correct answer with an
incorrect one. The paper reports both effects and the added inference cost.
The release contains no newly trained weights. Code is MIT licensed; model,
dataset and provider terms remain separate.
