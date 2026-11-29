---
title: "Preprint 11: Transport-Induced Tensor Indexing Failures, `torch.Size` Slicing Traps, and `float32` vs. `.size(1)` Semantics in Edge-Sovereign ML Pipelines"
file: "11-tensor-slicing-and-dtype-preprint.md"
author: "Borealis Serenity Hedling"
date: "2026-11-29"
genre: "Systems Engineering, Tensor Semantics & Reproducible CI Telemetry"
license: "Creative Commons Attribution 4.0 International (CC BY 4.0)"
---

# Preprint 11: Transport-Induced Tensor Indexing Failures, `torch.Size` Slicing Traps, and `float32` vs. `.size(1)` Semantics in Edge-Sovereign ML Pipelines

## Abstract

During the execution of Test Series II in `Witness-Substrate-Lab`, the 24-episode `EleutherAI/pythia-1.4b` causal agency and decoded congruence pipeline (`exp04`) executed green, whereas the paired `Qwen/Qwen2.5-0.5B` Base-vs.-Instruct alignment drift pipeline (`exp05`) failed at decoding time with `TypeError: slice indices must be integers or None or have an __index__ method`. Forensics of the build trace isolates two distinct lessons: **(1) Transport-Layer Bracket Stripping**, where copy-pasting code across rich-text browser/mobile interfaces silently stripped scalar index brackets from `.shape`, converting an integer sequence length into a `torch.Size` tuple; and **(2) Orthogonal Tensor API Semantics**, clarifying why replacing `.shape` with `.size(1)` eliminates bracket-stripping fragility, whereas `dtype=torch.float32` governs numerical precision and memory bandwidth rather than tensor shape indexing. This preprint documents the failure trace, compares `.shape` vs. `.size(1)` and `float32` vs. `bfloat16`/`float16` on CPU runners, and establishes copy-paste-invariant coding rules for remote repository workflows.

---

## 1. Failure Forensics: Why `exp04` (`Pythia-1.4B`) Turned Green While `exp05` (`Qwen2.5-0.5B`) Turned Red

In Series II CI, both open-weight inference jobs loaded weights cleanly from Hugging Face without authentication tokens (`290/290` shards loaded in under 1 second for `Qwen2.5-0.5B`). However, `exp05` aborted immediately upon decoding the first continuation sequence:

```text
  File ".../experiments/exp05_base_vs_instruct_rlhf/run_qwen_alignment_audit.py", line 147, in run_comparison
    base_gen[0, prompt_len:], skip_special_tokens=True
    ~~~~~~~~^^^^^^^^^^^^^^^^
TypeError: slice indices must be integers or None or have an __index__ method
```

### Root Cause: Rich-Text Bracket Stripping (`inputs["input_ids"].shape` $\to$ `torch.Size`)
In PyTorch, `inputs["input_ids"]` has rank 2 with shape `(batch_size, sequence_length)`.
* **Intended Code:** `prompt_len = inputs["input_ids"].shape` (evaluates to `int`, e.g., `24`).
* **Corrupted Code After Copy-Paste:** `prompt_len = inputs["input_ids"].shape` (evaluates to `torch.Size([1, 24])`, a `tuple` subclass).
* **Why `exp04` Succeeded While `exp05` Failed:** `exp04` (`run_pythia_causa_audit.py`) had already been patched with `int(cond_inputs["input_ids"].size(1))` (or retained its scalar index), allowing `gen_out[0, prompt_len:]` to slice along the sequence axis cleanly. `exp05` (`run_qwen_alignment_audit.py`) had not yet received the `.size(1)` patch, so Python attempted to slice a 2D tensor with a `tuple` (`base_gen[0, torch.Size([1, 24]):]`), triggering `TypeError`.

---

## 2. Architectural Comparison: `.shape` vs. `.size(1)` and `float32` Precision Trade-Offs

Because `.size(1)` and `dtype=torch.float32` solve completely orthogonal problems in PyTorch—**axis indexing** versus **floating-point representation**—conflating them leads to subtle bugs. Below is the exact engineering trade-off matrix for CPU CI runners and ARM64 edge devices:

### 2.1 Sequence Length Extraction: `.shape` vs. `int(tensor.size(1))`

| Criterion | Bracket Indexing (`tensor.shape`) | Method Call (`int(tensor.size(1))`) |
| :--- | :--- | :--- |
| **Return Type** | `int` (when bracketed) or `torch.Size` tuple (if `` is stripped). | Guaranteed `int` (`size(dim)` returns a Python `int` directly). |
| **Copy-Paste Transport Safety** | **Fragile:** Single-element numeric brackets like `` are frequently parsed and stripped as empty footnote/reference links by web/mobile Markdown renderers. | **Invariant:** Uses standard parentheses `(1)`, which Markdown and HTML renderers never strip. |
| **Readability & Static Typing** | Concise, idiomatic NumPy/PyTorch style, but prone to silent tuple decay if brackets vanish. | Explicit axis query (`dim=1`) wrapped in `int()` for strict static type safety. |
| **Verdict** | Avoid in code intended for browser/mobile copy-paste workflows. | **Mandatory standard** for all repository scripts authored via chat interfaces. |

### 2.2 Numerical Precision on CPU CI Runners: `dtype=torch.float32` vs. Reduced Precision (`float16` / `bfloat16`)

In `run_qwen_alignment_audit.py` and `run_pythia_causa_audit.py`, models are loaded with `dtype=torch.float32` (replacing the deprecated `torch_dtype=torch.float32` keyword in `transformers >= 4.45`):

| Dimension | `dtype=torch.float32` (Current Series II Standard) | `dtype=torch.bfloat16` / `torch.float16` |
| :--- | :--- | :--- |
| **Benefits** | • **Exact IEEE-754 Single Precision:** 23-bit mantissa prevents rounding drift when computing pre-softmax centered log-ratios ($\text{clr}(z) = z - \bar{z}$) across $151{,}936$ vocabulary tokens (`Qwen2.5`).<br>• **Universal CPU Instruction Support:** Runs natively on all x86_64 CI runners and ARM64 CPUs without slow software emulation fallbacks. | • **50% Lower RAM Footprint:** Reduces `Pythia-1.4B` weights from ~5.6 GB (`FP32`) to ~2.8 GB (`BF16`), and `Qwen2.5-0.5B` from ~2.0 GB to ~1.0 GB.<br>• **Higher Memory Bandwidth Throughput** on hardware with native AVX-512 BF16 or ARMv8.6-A extensions. |
| **Detriments** | • **2× Memory Footprint:** Consumes ~5.6 GB RAM for `Pythia-1.4B` and ~4.0 GB combined when loading `Qwen2.5-0.5B` Base + Instruct simultaneously (fitting comfortably inside GitHub's 16 GB runner, though tight on 6–8 GB edge tablets).<br>• **Slower CPU MatMul** compared to quantized 1.58-bit (`ospop`) or BF16 kernels. | • **Quantization Noise in $\text{clr}(z)$:** `bfloat16` has only a 7-bit mantissa (~2–3 decimal digits of precision), introducing step-function rounding noise into small logit shifts ($\Delta z \approx 0.1$) and Aitchison distance $d_A(z_{\text{base}}, z_{\text{instruct}})$.<br>• **CPU `float16` Instability:** Many PyTorch CPU operators lack native `FP16` kernels and raise `RuntimeError: "addmm_impl_cpu_" not implemented for 'Half'`. |
| **Verdict** | **Optimal for CI ground-truth $\text{clr}(z)$ telemetry**, where numerical exactness outweighs 2× RAM cost. | Use only for large-model inference or pair with `8b-is/omnispherepop` 1.58-bit ternary PTQ (`ospop quantize --hadamard`) on RAM-constrained ARM64 edge devices. |

---

## 3. Additional Hygiene Fix: Silencing `torch_dtype` Deprecation Warnings

Alongside replacing `inputs["input_ids"].shape` with `int(inputs["input_ids"].size(1))` in `experiments/exp05_base_vs_instruct_rlhf/run_qwen_alignment_audit.py`, updating `torch_dtype=torch.float32` to `dtype=torch.float32` eliminates the `transformers` deprecation warning in CI logs while maintaining full IEEE-754 single-precision accuracy for Aitchison $\text{clr}$ calculations.

---

## 4. Summary of Copy-Paste-Safe Engineering Invariants

1. **Ban Single-Digit Numeric Brackets in Shared Code:** Never write `.shape` or `encoded` in scripts transmitted through Markdown/HTML chat interfaces; always use `.size(1)` and `next(iter(encoded))`.
2. **Preserve `dtype=torch.float32` for Logit Geometry:** Keep `FP32` for pre-softmax $\text{clr}(z)$ and Aitchison distance benchmarks on CI runners so `BF16` mantissa truncation does not contaminate small alignment shifts.
3. **Commit Receipts Immediately Upon Green CI:** Once `exp05` finishes with `.size(1)`, archive both `series2-pythia-1_4b-receipt` and `series2-qwen-alignment-receipt` to lock in the empirical baseline before executing the three human-in-the-loop blind commercial sessions.
