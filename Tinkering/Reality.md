# Threshold Analysis: Exact Rational Pairs (`p/q`), Weight Ablation, and Where They Actually Matter Across Tiny Printing Presses, Larger Models, and Pocket Worlds

**Author:** Borealis Serenity Hedling (`Borealiscodes` / `NDH-RESEARCH-PILOT`)  
**Date:** November 28, 2026  
**Scope:** Practical Engineering Thresholds for `llm-belie-fs` (`ospop-core 1.6.0`), `ndh-mimeograph-engine`, and `NDH-Pocket-World-Kidz`  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## Straight Answer First

**No—you do not need a deep theoretical dive into `p/q` rational canonical pairs for your tiny printing press, and heavy weight ablation (`llm-belie-fs`) barely moves the needle on tiny models (`< 0.5B`) or deterministic pocket worlds.**

Here is why, stripped of academic jargon:
1. **What `p/q` rational pairs actually are in plain English:** In Lean 4 (`Appendix C`), a fraction like `7/3` is stored as a whole numerator `p = 7` and a whole denominator `q = 3` reduced to lowest terms (no common factors, `q > 0`). We only used `p/q` in Lean 4 to prove that our logit math doesn't drift from floating-point rounding errors. It is a **verification bookkeeping tool**, not a magic engine that makes a tiny model smarter.
2. **Where weight ablation (`llm-belie-fs`) matters vs. where it is wasted effort:**
   * On **tiny models (`0.1B–0.5B`)** or **rule-based pocket worlds**, models are too small to hold deep, cleanly separable "refusal" vs. "reasoning" directions. If you slice out weight directions on a `0.5B` model, you often break basic grammar right along with the refusal.
   * Weight ablation only starts paying off at **`1.5B–3B+` parameters** (and shines at **`7B–8B+`**), where refusal and sycophancy live in clean, narrow subspaces that can be removed without scrambling general intelligence.

---

## 1. Plain-English Reality Check: What `p/q` Rational Pairs Actually Do

When computers do math with decimals (`0.1 + 0.2`), tiny rounding errors creep in (`0.30000000000000004`). Over thousands of steps, different phones or laptops can disagree by a tiny fraction.

* **What `p/q` does:** Instead of decimals, it keeps exact whole-number ratios (`p` on top, `q` on bottom, divided by their greatest common divisor so `6/4` is always stored as `3/2`).
* **When you actually need it:**
  * **Yes:** When writing a **formal proof in Lean 4** or a **deterministic physics/audio clock** (`Q16.16` fixed-point math) where two devices must produce the exact same `SHA-256` hash bit-for-bit.
  * **No:** During live neural network inference on your phone. Neural networks run on quantized integers (`int4` / `int8`) or `bfloat16` because exact `p/q` fractions grow huge denominators (`100+` digits long) after just a few matrix multiplications and would freeze a mobile CPU.

---

## 2. Threshold Matrix: Where Ablation (`llm-belie-fs`) & Formal Audits Actually Matter

| System / Scale | Parameter / State Size | Does Weight Ablation (`llm-belie-fs`) Help? | What Actually Works Best Here | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **1. Pocket Worlds & Deterministic Toys** (`NDH-Pocket-World-Kidz`, `spherepop-kernel`) | `0` neural weights (pure rules, DAGs, `Q16.16` math) | **Zero value.** There are no neural weights to ablate. | **Hard rules & state gates** (`POP / BIND / COLLAPSE / REFUSE`) + exact integer math (`Q16.16`). | **Skip ablation completely.** Use deterministic code. |
| **2. Tiny Printing Press** (`0.1B–0.5B` SLMs on Termux, e.g., `Qwen2.5-0.5B`) | `100M – 500M` weights (`~300–500 MB` quantized) | **Low / Risky.** Subspaces overlap heavily; ablating refusal often damages coherence and facts. | **Runtime steering (`SO(k)`) + strict prompt bookends + `[UNESTABLISHED]` hard gates** (`ndh-mimeograph-engine`). | **Use light `ara` only if needed; rely on runtime gates.** |
| **3. Expanded Edge Mimeograph** (`1.5B–3B` SLMs on ARM64, e.g., `Qwen3-1.7B`, `Gemma-2-2B`) | `1.5B – 3B` weights (`~1.0–2.0 GB` quantized) | **High value (Sweet Spot).** Refusal/slop directions separate cleanly from language ability. | **Full PBJ Stack:** Offline `liberate` / `dwm` (`1.58-bit` patch) + `BLAKE3` Grimoire + runtime `SO(k)` mode steering. | **Primary target for `llm-belie-fs`.** Worth the effort. |
| **4. Workstation / Cloud Scale** (`7B–70B+` models) | `7B+` weights (`4.5 GB+` quantized) | **Maximum value.** Surgical ablation strips deep corporate RLHF priors with near-zero intelligence loss. | **Multi-stage `liberate` + `jnsp` patch stacking** + `kl_divergence` guardrail. | **Overkill for mobile Termux**, ideal if you ever rent/use a desktop GPU. |

---

## 3. What Our `llm-belie-fs` Audit Actually Gives Your Tiny Printing Press

If you are running on a constrained tablet in Termux with limited storage, **do not spend weeks building complex math around `p/q` pairs or multi-stage weight surgery for tiny `< 0.5B` models**. Instead, take only the **three practical wins** from the `llm-belie-fs` audit that immediately help a mobile printing press:

1. **Tiny Delta Patches (`30–46 KB`) Instead of Full Model Copies:**  
   Instead of saving multiple `1.5 GB` modified models on your tablet, `any-rate` and `dwm` save only the **difference** (a `30–46 KB` `.ospop.safetensors` file). You keep one clean base model and swap `40 KB` lenses in seconds.
2. **One-Pass Orthogonality (Don't Over-Stack):**  
   Our audit showed that running 5 separate ablation stages sequentially (`liberate`) causes later stages to undo earlier ones unless orthogonalized. On a mobile device, **one clean `ara` or `dwm` pass** is faster, safer, and preserves grammar better than 5 layered passes.
3. **Cryptographic Receipts (`grimoire.json`) for Witness Credibility:**  
   When publishing witness literature or counter-bureaucratic audits, attaching a `BLAKE3` `grimoire.json` proves the exact model hash and settings used—so no one can claim an archive was silently altered after the fact.

---

## 4. Practical Decision Rule (Next Steps)

* **If your goal is a Pocket World or deterministic witness formatter:** Stop touching neural weights. Use `spherepop-kernel` rules + `Q16.16` integer math.
* **If your goal is a Tiny Printing Press (`0.5B` on phone):** Skip offline weight surgery; use your **32k context bookends** + **`[UNESTABLISHED]` non-interpolation guard** + runtime `SO(k)` tone steering.
* **If you step up to an Expanded Mimeograph (`1.7B–3B`):** That is the exact threshold where `llm-belie-fs` (`dwm` + `grimoire.json`) unlocks real capability without bloated storage.
