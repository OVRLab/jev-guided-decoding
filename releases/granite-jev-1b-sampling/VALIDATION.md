# Release validation

This standalone runner accompanies [arXiv:2612.48651](https://arxiv.org/abs/2612.48651).
Its Python runtime, client, requirements, original source manifest, IBM weight
revision and strict-0.05 selection policy are unchanged by the curated publication.

## Artifact integrity

`artifact_manifest.json` and `SHA256SUMS` cover the runtime and documentation.
Run `python run_sampling.py --verify` after download. The
[publication receipt](https://github.com/OVRLab/jev-guided-decoding/blob/main/releases/granite-jev-1b-sampling/publication.json)
identifies the exact published revision and verification scope. Checksums check
file integrity; they are not publisher authentication or scientific validation.

The paper's cited artifact revision,
`57ff50e231ab83c947aa0e94c73c1a94f990820d`, remains on Hugging Face. Its historical
GitHub commit links predate the curated publication repositories. The current
[artifact index](https://github.com/OVRLab/Granite-Jev---Improving-Small-Language-Models-with-Selective-Verification/blob/main/research/artifact_index_20261107.md)
provides source snapshots identified by their original commits and file hashes.

## Preserved runtime evidence

`validation/release-smoke.json` and `validation/release-e2e.json` record the original
October 2026 Azure CPU checks: frozen greedy/sample token parity on an authored
input, and one live Jev solve returning the selected branch's exact token sequence.
`validation/maintenance-20261102.json` and `validation/maintenance-20261106.json`
record subsequent offline package checks. These are dated historical receipts.

Documentation/packaging verification does not repeat those real-model/provider
checks, establish current service availability, validate model quality, or prove
GPU/cross-device parity. Research results and their replay scope are described in
[RESULTS.md](RESULTS.md). [SECURITY.md](SECURITY.md) records the unchanged dependency
and execution boundaries.
