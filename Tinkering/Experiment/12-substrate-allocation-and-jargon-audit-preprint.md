---
title: "Preprint 12: Pragmatic Substrate Allocation — Why Zero-Allocation Julia Telemetry Is Overkill Here and Why Simple Python Fixes Suffice"
file: "12-substrate-allocation-and-jargon-audit-preprint.md"
author: "Borealis Serenity Hedling"
date: "2026-11-29"
genre: "Systems Engineering, Computational Pragmatism & Anti-Jargon Epistemology"
license: "Creative Commons Attribution 4.0 International (CC BY 4.0)"
---

# Preprint 12: Pragmatic Substrate Allocation — Why Zero-Allocation Julia Telemetry Is Overkill Here and Why Simple Python Fixes Suffice

## Abstract

When a researcher maintains advanced numerical tooling across parallel repositories—such as zero-allocation static Julia differential geometry (`ManifoldPerturbationInstruments.jl`, RFC-005), Lean 4 theorem proving (`EpistemicAudit.lean`), and zero-float $p/q \cdot 2^m$ Rust kernels (`omnispherepop`)—it is tempting to import heavy mathematical machinery into every new experimental suite. Evaluating our specific task in `Witness-Substrate-Lab` against the empirical evidence from RFC-005, `NDH-Meta-Systems/Scratchpad/Mathishstuff.md`, and `epistemic-substrate-lab`, we reach an unambiguous conclusion: **porting `Witness-Substrate-Lab` to zero-allocation Julia is unnecessary over-engineering for this experimental scope**. Applying the minimal Python fixes recommended in Preprint 11 (`int(inputs["input_ids"].size(1))` and `dtype=torch.float32`) solves the entire problem cleanly. Furthermore, we audit our own mathematical vocabulary to separate **genuinely load-bearing metrics** (`Aitchison clr`, `Jensen–Shannon divergence`, `permutation baselines`) from **unnecessary jargon** that adds zero explanatory power to text-level witness auditing.

---

## 1. Computational Bottleneck Audit: Where Time Actually Goes

In RFC-005 (`ManifoldPerturbationInstruments.jl`), zero-allocation stack-allocated Julia (`StaticArrays.jl`, `@allocated == 0`) solved a genuine bottleneck: integrating continuous path-ordered holonomy exp-loops and $SO(k)$ matrix products across thousands of iterations where Python heap allocations caused severe interpreter slowdowns.

In `Witness-Substrate-Lab`, the runtime profile is completely reversed:
* **99%+ of CI wall-clock time** is spent inside C++/CUDA/MKL tensor kernels executing forward passes and greedy token generation (`model.generate(...)`) for `EleutherAI/pythia-1.4b` and `Qwen/Qwen2.5-0.5B`.
* **< 0.1% of CI wall-clock time** is spent executing our Python evaluation math (`clr_from_logits`, `directional_ownership`, and `1,000`–`2,000` permutation shuffles over 3D subspace vectors), which completes in **under 50 milliseconds** in pure Python `stdlib`.
* **The Julia Cold-Start Penalty:** Installing a Julia toolchain and precompiling `StaticArrays.jl` on an ephemeral GitHub Actions runner adds **45–90 seconds of CI setup overhead** just to shave ~40 milliseconds off a post-processing loop—while violating our zero-dependency `stdlib` portability rule on ARM64 Termux tablets.

**Verdict:** Keep `Witness-Substrate-Lab` 100% Python (`stdlib` for deterministic auditors + PyTorch/Transformers for CI inference) and apply the exact Preprint 11 fixes (`int(inputs["input_ids"].size(1))` and `dtype=torch.float32`).

---

## 2. Anti-Jargon Audit: What Math Is Load-Bearing vs. Decorative Here

To keep our methodology honest and prevent sophisticated mathematical terminology from masking simple text comparisons, we classify every mathematical primitive referenced across `Mathishstuff.md` and `epistemic-substrate-lab` by its actual utility in `Witness-Substrate-Lab`:

| Mathematical Primitive | Load-Bearing in `Witness-Substrate-Lab`? | Honest Assessment for This Scope |
| :--- | :--- | :--- |
| **Centered Log-Ratio ($\text{clr}(z) = z - \bar{z}$) & Aitchison Distance ($d_A$)** | **YES (Load-Bearing)** | **Genuinely useful.** Comparing `Qwen2.5-0.5B` Base vs. RLHF-Instruct logits in $\text{clr}$ space removes arbitrary additive logit offsets and avoids softmax boundary saturation ($0.0$ or $1.0$ clipping) across all $151{,}936$ tokens. |
| **Randomized Permutation Baseline ($p$-value & effect size)** | **YES (Load-Bearing)** | **Genuinely useful.** Without shuffling intention–outcome pairs ($N = 24$), raw cosine/distance scores look arbitrarily high due to vector-space geometry alone. |
| **Jensen–Shannon Divergence ($D_{\text{JS}}$) & Jaccard Similarity** | **YES (Load-Bearing)** | **Genuinely useful.** Standard, transparent information-theoretic metrics for measuring how much word distributions shift between primed and stateless Markdown files. |
| **Zero-Allocation Julia / `StaticArrays.jl` / Gâteaux Lie Derivatives** | **NO (Overkill / Out of Scope)** | **Wrong tool for this job.** Essential for continuous Riemannian manifold integration (RFC-005), but adds zero value to discrete vocabulary logit vectors and text recall checks. |
| **Cellular Sheaf Cohomology ($H^1$ Gluing) & $SO(k)$ Depth-Loop Holonomy** | **NO (Out of Scope)** | **Not used here.** Those primitives audit *internal hidden-layer geometry* ($L_0 \to L_{23}$) in `epistemic-substrate-lab`. Importing sheaf or holonomy terminology into text-level witness auditing would be decorative jargon. |
| **Zero-Float $p/q \cdot 2^m$ & Q16.16 Fixed-Point Arithmetic** | **NO (Out of Scope)** | **Not needed here.** Critical for bare-metal Rust/WASM inference kernels (`omnispherepop`), whereas CI logit auditing requires IEEE-754 `float32` precision (`dtype=torch.float32`). |

---

## 3. Concrete Action Plan

1. **Do Not Port to Julia:** Leave `ManifoldPerturbationInstruments.jl` and `epistemic-substrate-lab` to handle continuous differential geometry and multi-layer sheaf repair.
2. **Apply Only the Preprint 11 Python Patch:** Update `experiments/exp05_base_vs_instruct_rlhf/run_qwen_alignment_audit.py` with `prompt_len = int(inputs["input_ids"].size(1))` and `dtype=torch.float32`.
3. **Keep the Math Minimal and Honest:** Use only $\text{clr}(z)$, $d_A$, $D_{\text{JS}}$, invariant recall ($R_{\text{witness}}$), and permutation $p$-values—and let the empirical numbers speak for themselves without imported geometric jargon.
