# Runtime and security boundaries

## Credentials and submitted data

Supply your own TypeSafe credential through a private key file or runtime secret.
Never put keys in prompts or outputs. On text disagreement, live verification
sends the visible prompt and both answers to
`https://api.typesafe.ai/v1/systemone`. The client rejects redirects and makes
at most one paid attempt. An interrupted or failed request can have unknown
usage; do not blindly rerun it. Native mode and `--verify` need no credential.

## Dependencies and trusted inputs

This maintenance release requires **certifi >= 2026.10.19** and
**filelock >= 4.2.1** to exclude the affected trust-store and filesystem-lock
versions identified in the November dependency review. Install the new
requirements into a fresh environment; old environments do not update themselves.
The trust-store fix affects HTTPS transport, including Jev API calls.

Torch 2.8.0 and Transformers 4.57.1 remain pinned for the evaluated inference
path and have known advisories; this is not a blanket security upgrade. The
runner loads only the fixed, inspected IBM model revision, explicitly uses SDPA,
disables remote model code and loads safetensors. It does not accept arbitrary
model identifiers, execute generated code, load custom generation modules or
use Trainer. These restrictions narrow exposure but do not prove all transitive
vulnerabilities unreachable. The dated advisory table below preserves the
inference-specific findings from the November dependency review.

Use private model/cache directories and an unprivileged account or isolated
container without unrelated credentials. A Python virtual environment does not
restrict filesystem access. Do not expose the pinned runtime as a general
arbitrary-model service. Updating the numerical inference libraries requires
separate model/token-parity validation.

## Integrity and result handling

Review source before execution. `--verify` checks local digests, not publisher
authenticity; pin the repository commit. Results contain candidate text and token
IDs, so treat them as potentially sensitive. Save inputs and release revisions
with outputs for provenance.

The CLI reserves a new output path before costly work and atomically journals
input/payload identity, generated candidates and known usage. An `in_progress`
record is not a completed answer. Partial usage counters remain explicitly
incomplete. If final persistence fails after inference, an available fallback
record with `inference_complete: true` retains the answer and must not trigger
another paid request. A failed pre-dispatch journal write causes zero attempts.
These safeguards are not a transactional service or automatic recovery system.

The synchronous API must run outside an active asyncio event loop. Linux and
macOS durable writes are supported; native Windows is rejected before inference.


## Historical inference advisory review

The following assessment is from 2 November 2026, preserved from source commit
`5eeaacd09033362823d014773067dc900a696906`. It records the reviewed advisories
at that time; it is not a new scan of current advisories. Runtime requirements
and executable files are unchanged in this documentation release.

The following advisories apply to version ranges containing the archived Torch
and Transformers pins. A newer inference release should update dependencies and
validate model loading, exact-token behavior and reported scientific scope
separately. Do not silently relabel a new environment as the one used for the
published measurements.

| Advisory | Affected path and supported-runner boundary | Published patched version |
| --- | --- | --- |
| [Transformers: GHSA-29pf-2h5f-8g72](https://github.com/advisories/GHSA-29pf-2h5f-8g72) | Untrusted model configuration can request attention-kernel code despite remote-code settings; the fixed runner pins the inspected IBM revision and explicitly selects SDPA. | 5.3.0 |
| [Transformers: GHSA-fgcw-684q-jj6r](https://github.com/advisories/GHSA-fgcw-684q-jj6r) | LightGlue initialization can propagate untrusted remote-code settings into nested loading; the Granite runner does not load LightGlue. | 5.5.0 |
| [Transformers: GHSA-xrqw-3rrv-vx5w](https://github.com/advisories/GHSA-xrqw-3rrv-vx5w) | Saving an untrusted tokenizer/processor can traverse paths through chat-template names; no `save_pretrained` call was found in the runner or project source. | 5.10.0 |
| [Transformers: GHSA-x9r9-c232-4q39](https://github.com/advisories/GHSA-x9r9-c232-4q39) | `load_custom_generate` caches remote Python before trust consent; execution remains gated, but the file write can persist. The fixed runner uses an explicit decode loop without custom generation modules. | No patched release listed in the reviewed advisory; avoid the affected interface. |
| [Transformers: GHSA-69w3-r845-3855](https://github.com/advisories/GHSA-69w3-r845-3855) | Trainer RNG-state loading can execute a malicious pickle with Torch below 2.6; these releases use Torch 2.8 and do not invoke Trainer. Inspected research `torch.load` calls set `weights_only=True`. | 5.0.0rc3 |
| [Torch: GHSA-rrmf-rvhw-rf47](https://github.com/advisories/GHSA-rrmf-rvhw-rf47) | Local memory corruption through `torch.jit.script`; no corresponding call was found in the fixed Granite path. | 2.13.0 |
| [Torch: GHSA-qfhq-4f3w-5fph](https://github.com/advisories/GHSA-qfhq-4f3w-5fph) | Local memory corruption through `torch.lstm_cell`; no corresponding call was found in the fixed Granite path. | 2.10.0 |
| [Torch: GHSA-vgrw-7cvw-pwgx](https://github.com/advisories/GHSA-vgrw-7cvw-pwgx) | Local memory corruption through `torch.nn.utils.rnn.unpack_sequence`; no corresponding call was found in the fixed Granite path. | 2.9.1 |
