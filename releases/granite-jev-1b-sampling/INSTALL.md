# Install the arXiv companion runner

Download the exact documentation release accompanying
[Selective Answer Replacement in Frozen Language Models](https://arxiv.org/abs/2612.48651)
by Jubba Smail and Massa Baali. This 31 December 2026 update links the curated
paper artifacts and preserves the relevant runtime documentation. Executable
sources, dependencies, selection policy and base weights are unchanged.

```bash
hf download OVRLab/granite-jev-1b-sampling \
  --revision d232f82a53756e1fcec6558d2a9517c39cb511df \
  --local-dir granite-jev-sampling
```

The `hf` command is provided by `huggingface-hub`. This public download needs no
Hugging Face token. Then follow the downloaded `README.md`: create a Python 3.12
environment, install `requirements.txt`, and run `python run_sampling.py --verify`.
Native mode needs no Jev key; guided mode requires your own TypeSafe credential.
The release runs on Linux/macOS and retains the evaluated Torch/Transformers pins.
Read the bundle's `SECURITY.md` for the inference-library advisory boundaries.

The paper's cited revision, `57ff50e231ab83c947aa0e94c73c1a94f990820d`, remains
available. Use that revision for the exact artifact cited by arXiv v1; the revision
above adds the current publication documentation while preserving runtime bytes.

Verification covers documentation, existing offline tests, unchanged runtime
hashes and an anonymous download with manifest/runner integrity checks. Real-model
and live Jev receipts remain historical evidence; inference was not repeated for
this documentation update. See `VALIDATION.md` and the
[publication receipt](https://github.com/OVRLab/jev-guided-decoding/blob/main/releases/granite-jev-1b-sampling/publication.json).

This installation file is maintained separately from the hashed artifact so it
can pin that artifact's full commit without changing it. The installation guide
on the Hugging Face main branch is current; installation guides included in
older snapshots may point to their preceding release. The pinned bundle above
contains the updated model card, results, runtime and integrity files.
