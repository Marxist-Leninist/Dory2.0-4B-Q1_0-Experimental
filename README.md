---
license: other
license_name: openmdw-1.1
license_link: https://openmdw.ai/license/1-1/
library_name: llama.cpp
pipeline_tag: text-generation
base_model: nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
base_model_relation: quantized
language:
  - en
tags:
  - gguf
  - dory
  - q1_0
  - experimental
  - failed-sanity-checks
---

# Dory2.0 4B Q1_0 — experimental candidate

Prepared 27 December 2026 for the exact artifact identified below. This is an experimental quantization result with failed basic generation checks.

**This candidate passes the reported structural and CPU loading checks but failed all three small behaviour checks. It produced repetitive nonsensical output on basic arithmetic, conversation memory and an exact-word instruction. It is not validated for general chat or as a replacement for the original model.**

This is a quantization experiment derived from NVIDIA's official BF16 GGUF of NVIDIA-Nemotron-Labs-Dory2.0-4B. The experiment uses Q1_0 for 468 tensors and preserves 306 FP32 tensors. No retraining or quality recovery is claimed. The original NVIDIA model's benchmark scores, context-length validation and capabilities have not been established for this candidate.

## Downloads

The exact experimental file is published on both requested hosts:

- [Hugging Face GGUF at its immutable verified commit](https://huggingface.co/ScAGI/Dory2.0-4B-Q1_0-Experimental/resolve/dd641a1c8f415895187211b10af21b3e2b5ebe69/NVIDIA-Nemotron-Labs-Dory2.0-4B-Q1_0.gguf)
- [GitHub prerelease, with GGUF, full license and SHA256SUMS](https://github.com/Marxist-Leninist/Dory2.0-4B-Q1_0-Experimental/releases/tag/q1-0-experimental-20261227)

Both hosts report 593,149,664 bytes and SHA-256 `b03c508286efd5320f759b9445bffe39c381ac46f994d4285940a17cd83effc2`. Publication does not change the failed behavior result described above.

## Candidate identity

| Property | Observed value |
|---|---|
| Distribution filename | `NVIDIA-Nemotron-Labs-Dory2.0-4B-Q1_0.gguf` |
| Validated local candidate filename | `NVIDIA-Nemotron-Labs-Dory2.0-4B-Q1_0.gguf.part` |
| Bytes | 593,149,664 |
| SHA-256 | `b03c508286efd5320f759b9445bffe39c381ac46f994d4285940a17cd83effc2` |
| Parameter count | 4,116,202,816 |
| Q1_0 tensors | 468 |
| FP32 tensors retained unchanged | 306 |
| Whole-file effective bits per parameter | 1.1528094033 |
| Quantization scale values | 32,144,896, reported finite and nonnegative |

The effective bits-per-parameter figure is `file bytes × 8 ÷ parameter count`. It includes the whole GGUF file, including metadata, scales and retained FP32 values. This is not a claim that every parameter occupies one bit.

The `.part` filename records the local file that was validated. The distribution filename may omit that suffix; the byte length and SHA-256 above identify the required content. No change of contents is implied by a destination filename.

## Validation status

The Windows validation owner's completed receipt is retained as `validation_receipt.json`, observed at `2026-12-27T02:16:31Z`. Both variants used two CPU threads, zero GPU layers, two recurrent loops, context 2,048, seed 42, temperature zero and a 16-token response ceiling.

| Check | Result |
|---|---|
| GGUF structure and tensor inventory | Pass |
| Quantization scales finite and nonnegative | Pass |
| 306 FP32 tensors unchanged | Pass |
| CPU `llama-server` loading and `/health` | Pass |
| Basic arithmetic, expected `42` | Fail |
| Conversation memory, expected `apricot` | Fail |
| Exact word instruction, expected `amber` | Fail |
| Combined basic-behaviour score | **0/3** |
| Matched Q4_K_M control | 3/3 exact-answer passes |
| Broader quality evaluation | Not performed |
| GPU inference and long-context evaluation | Not established |

Each of the three behaviour probes allowed 16 generated tokens and ended at the length limit. The tiny probe set is a sanity check, not a benchmark suite or an estimate of broad model accuracy. It is enough to reject a claim that the candidate has demonstrated usable chat behaviour in this setup.

The single combined smoke correctness index is `100 × exact-answer passes ÷ 3`:

| Rank | Variant | Index | Exact-answer passes |
|---|---|---:|---:|
| 1 | Q4_K_M control | 100 | 3/3 |
| 2 | This Q1_0 candidate | 0 | 0/3 |

This is an ordering on three synthetic sanity checks only, not a general intelligence, model-quality or performance ranking. Timing and token-cache differences in the raw receipt are not used to claim speed improvement. No BF16 results are presented as Q1_0 results.

## Source and conversion provenance

The direct input was:

- Repository: [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF/tree/a08b6fd522cfca5b2a5d63cb075073da944125c9)
- Revision: `a08b6fd522cfca5b2a5d63cb075073da944125c9`
- File: `NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16.gguf`
- Bytes: 8,243,634,912
- SHA-256: `9cbc59e3100d768affe4372fb0cc5cbc2ed28c3e19529171aadd254f344ccd17`

The upstream BF16 model-card reference is [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16/tree/d6a003a0790b0bf3b9b03a3b3f9e452b4b50d5be). It identifies NVIDIA as the model developer. The retained `UPSTREAM_MODEL_CARD.md` is an exact copy of the direct GGUF source card, supplied for origin and license documentation. Its upstream benchmark claims describe NVIDIA's source checkpoint, not this quantization.

The existing native build of [shan18/llama.cpp](https://github.com/shan18/llama.cpp/tree/c7a2009584dce855eb7dece379010e89f1ceb521), branch `nemotron-academia`, was reused at revision `c7a2009584dce855eb7dece379010e89f1ceb521`. The quantizer executable SHA-256 was `c02b53f95c9c54ba1f755e7739404cf51c8ad2f67cc0f5568d38cd014bb11f16`.

The conversion used the quantizer options `--pure --max-buffer-size 128`, output type `Q1_0`, and two CPU threads. Exact input/output identities and validation provenance are recorded in `source_manifest.json`.

Loading requires a runtime that actually implements this Dory architecture and quantization path. The check used the pinned native fork above. Compatibility with stock llama.cpp, the ordinary LM Studio engine or other interfaces is not implied. No runtime binary is bundled.

## Intended use and limitations

The appropriate current use is inspecting or reproducing this failed quantization experiment. It should not be represented as a useful general chat model, a validated small-footprint replacement, or a quality-preserving compression result. File validity and successful loading do not establish sensible generation.

Any later quality recovery, different quantization recipe or runtime correction must receive a new artifact hash and its own results. Do not silently replace the candidate while retaining this receipt.

## License and attribution

NVIDIA's pinned GGUF and BF16 source cards identify the [OpenMDW License Agreement, version 1.1](https://openmdw.ai/license/1-1/) as the governing model license. The agreement permits redistribution subject to its terms, including retaining the agreement and applicable copyright and origin notices. A complete copy is included as `LICENSE.OpenMDW-1.1`; the exact upstream model card is included as `UPSTREAM_MODEL_CARD.md`.

Original model and source GGUF: NVIDIA. Q1_0 conversion experiment: ScAGI workflow using the pinned llama.cpp fork. This publication does not imply NVIDIA endorsement of the conversion or its results. See `ATTRIBUTION.md` and `source_manifest.json` for exact source links and hashes.
