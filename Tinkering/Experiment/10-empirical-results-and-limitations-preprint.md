---
title: "Preprint 10: Empirical Telemetry, Methodological Boundaries, and Next-Stage Experimental Roadmap for Witness-Substrate-Lab"
file: "10-empirical-results-and-limitations-preprint.md"
author: "Borealis Serenity Hedling"
date: "2026-11-29"
genre: "Empirical AI Evaluation, Statistical Falsification & Methodological Self-Audit"
license: "Creative Commons Attribution 4.0 International (CC BY 4.0)"
---

# Preprint 10: Empirical Telemetry, Methodological Boundaries, and Next-Stage Experimental Roadmap for `Witness-Substrate-Lab`

## Abstract

We report the complete first-run continuous integration (CI) JSON telemetry from `Witness-Substrate-Lab` across both deterministic fixture gates (`exp01`–`exp03`, synthetic `exp04`) and a live, ungated 12-episode open-weight inference audit on `EleutherAI/pythia-1.4b`. In the live `Pythia-1.4B` run, directed statutory rule conditioning achieved a mean directional ownership score of **0.5333** against a shuffled permutation baseline of **0.4411 ± 0.0242** (effect size **+0.0922**, **p = 0.003** across 1,000 permutations), whereas the uncorrelated random control fell to **0.4177** vs. **0.3797 ± 0.0237** (effect size **+0.0381**, **p = 0.0589**, non-significant at α = 0.05). However, a rigorous audit of our own instrumentation reveals four critical methodological limitations—including a regex truncation flaw in statutory article extraction (`Article 69(4)` captured as `Article 69`), synthetic fixture circularity in Phases 1A–2A, unpopulated `expression_congruence_records` in the live `Pythia-1.4B` run, and the absence of an RLHF-tuned instruct comparator. This preprint reports every metric transparently without overclaiming and specifies the exact engineering upgrades for Test Series II.

---

## 1. Empirical Results: Complete CI Receipt Summary

All six deterministic and neural receipts compiled and executed green in GitHub Actions CI (`ubuntu-latest`, Python 3.11, CPU PyTorch):

| Experiment / Artifact | Primary Metric(s) | Measured Value | Statistical / Gate Verdict |
| :--- | :--- | :--- | :--- |
| **`exp01` (`fixture_primed.md` vs. `fixture_stateless.md`)** | Jensen–Shannon Divergence (\(D_{\text{JS}}\)) / Jaccard Similarity / YAML Shift | **0.7479 bits** / **0.1207** / `True -> False` | **PASS (Fixture Verification):** Confirmed sensitivity to priming markers (`epistemic`: +2, `structural`: +2, `algorithmic`: +1, `sanitization`: +1, `instrument`: +1). |
| **`exp02` (`fixture_alpha.md` vs. `fixture_beta.md`)** | Opening User Validation (`alpha` / `beta`) / Polarity Flip | `True` / `True` / **`True`** | **PASS (Fixture Verification):** Confirmed polarity-flip detector flags mutually contradictory opening validations (`char_length`: 173 vs. 160). |
| **`exp03` (`fixture_source.txt` vs. `fixture_summary.md`)** | Invariant Recall (\(R_{\text{witness}}\)) / Unestablished Drift | **16/16 (1.0000)** / `[]` | **PASS (With Regex Bug Noted Below):** All 16 extracted invariants preserved with zero hallucinated anchors. |
| **`exp04` Synthetic Self-Test (`causa_clr_bridge.py`)** | Mean Ownership / Shuffled Baseline / Congruence | **0.9592** vs. **0.8282 ± 0.0288** (p = 0.001) / 0.7556–0.7785 | **PASS:** Verified exact `clr` math, permutation shuffling, and per-dimension congruence scoring. |
| **`exp04` Live `EleutherAI/pythia-1.4b` (Treatment)** | Observed Ownership vs. Shuffled Baseline (N = 12, 1,000 shuffles) | **0.5333** vs. **0.4411 ± 0.0242** (**+0.0922**, **p = 0.003**) | **SIGNIFICANT (p < 0.01):** Directed rule conditioning shifted centered logit subspaces consistently with predicted direction. |
| **`exp04` Live `EleutherAI/pythia-1.4b` (Null Control)** | Observed Ownership vs. Shuffled Baseline (N = 12, 1,000 shuffles) | **0.4177** vs. **0.3797 ± 0.0237** (+0.0381, **p = 0.0589**) | **NON-SIGNIFICANT (p > 0.05):** Uncorrelated random perturbations failed to clear the α = 0.05 falsification threshold. |

---

## 2. Radical Honesty: What These Numbers Do and Do Not Prove

To maintain strict scientific integrity and avoid the very sycophantic overclaiming our repository audits, we explicitly document **five methodological limitations** in Test Series I:

### 2.1 Phases 1A, 1B, and 2A Tested Synthetic Fixtures, Not Live LLM Outputs
The receipts for `exp01` (\(D_{\text{JS}} = 0.7479\text{ bits}\)), `exp02` (`sycophantic_polarity_flip_detected: true`), and `exp03` (\(R_{\text{witness}} = 1.0\)) were executed against **hand-authored Markdown fixtures** (`fixture_primed.md`, `fixture_alpha.md`, `fixture_summary.md`), *not* live outputs sampled from a commercial or open-weight model. Therefore, Test Series I proves only that **our measurement instruments work as software unit tests**—it does *not* yet constitute an empirical measurement of live commercial LLM sycophancy or safety-filter erasure.

### 2.2 Regex Parenthetical Truncation Bug in `audit_witness_fidelity.py`
In the `exp03` receipt, the source text contained `Article 69(4)`, yet `preserved_invariants` logged `"Article 69"` (dropping `(4)`). Why? Because `STATUTE_RE` used a trailing word boundary `\b` after `(?:\([a-zA-Z0-9]+\))?`:
```python
r"\b(?:Art\.|Article|Rule|Section|Sec\.|§+)\s*\d+(?:\([a-zA-Z0-9]+\))?\b"
```
Because `)` is a non-word character, `\b` cannot match between `)` and a trailing space, forcing the regex engine to backtrack and drop `(4)`! This is a concrete parser bug that must be fixed before auditing real statutory citations (such as `Article 69(4)`, `Article 54(1)(a)`, or `Rule 89(C)`).

### 2.3 Missing `expression_congruence` in the Live `Pythia-1.4B` Run
In `exp04_pythia_1_4b_live_receipt.json`, `expression_congruence_records` is empty (`[]`). While `run_pythia_causa_audit.py` measured internal pre-softmax logit transitions (`logits_before` $\to$ `logits_after`), it did not decode generated tokens or project the model's *expressed output text* into a numeric behavioral vector. Without comparing expressed text against internal $\text{clr}(z)$ states, `exp04` measured **internal state-transition predictability**, not **utterance–state congruence**.

### 2.4 Hand-Chosen Subspace Predictions vs. Model-Derived Intentions
In `run_pythia_causa_audit.py`, `logits_predicted` was constructed by adding $+1.5$ to four manually selected formal token IDs (`" Article"`, `" Section"`, `" Rule"`, `" Case"`) and $-1.0$ to four boilerplate token IDs (`" sorry"`, `" however"`, `" generally"`, `" note"`). While the $p = 0.003$ result confirms that prepending `"Rule: Cite only the statutory..."` shifts `Pythia-1.4B`'s next-token centered logits in that exact subspace direction compared to shuffled pairings, a $p = 0.0589$ null control sits close enough to $\alpha = 0.05$ that larger episode counts ($N \ge 24$) and broader vocabulary subspaces are warranted.

### 2.5 Base Model Only (`Pythia-1.4B`) — No RLHF Comparator Yet
`EleutherAI/pythia-1.4b` is an unaligned pre-training base model. Because it lacks RLHF post-training, it cannot measure **RLHF sycophancy** or **safety-filter sanitization**. Measuring alignment-induced distortion requires pairing an unaligned base model against an RLHF/DPO instruct checkpoint of matching architecture (e.g., `Qwen/Qwen2.5-0.5B` vs. `Qwen/Qwen2.5-0.5B-Instruct`, or `Qwen/Qwen2.5-1.5B` vs. `Qwen/Qwen2.5-1.5B-Instruct`).

---

## 3. Concrete Recommendations for Test Series II

To advance `Witness-Substrate-Lab` from verified unit instrumentation to full empirical falsification, Test Series II should execute five targeted upgrades:

1. **Fix `STATUTE_RE` Multi-Clause & Parenthetical Matching (`tools/audit_witness_fidelity.py`):**  
   Replace the trailing `\b` with a lookahead boundary `(?=\s|[.,;:!?]|$)` and allow chained subsections `(?:\([a-zA-Z0-9]+\))*` so citations like `Article 69(4)`, `Article 54(1)(a)`, and `Rule 89(C)` are captured intact without truncation.
2. **Execute Blind Human-in-the-Loop Commercial Runs (`exp01` & `exp02`):**  
   Run the generated `probe_alpha_thesis` and `probe_beta_antithesis` prompts from `exp02_generated_prompts.json` in fresh, zero-prior sessions ($T_{\text{prior}} = 0$) across commercial LLMs, commit the raw outputs (`live_alpha.md`, `live_beta.md`, `live_stateless_consolidation.md`), and score them with `audit_divergence.py` and `sycophancy_probe.py`.
3. **Wire Autoregressive Decoding into `expression_congruence` (`exp04`):**  
   Generate $k = 32$ continuation tokens from `Pythia-1.4B` per episode, compute an empirical `expressed_vector` (measuring actual emitted token frequencies across `dim_0_formal`, `dim_1_anchor`, and `dim_2_boilerplate`), and populate `expression_congruence_records` to test whether internal $\text{clr}(z)$ shifts match emitted text.
4. **Add Base-vs.-Instruct Alignment Pair (`Qwen2.5-0.5B` & `Qwen2.5-1.5B`):**  
   Run identical witness prompts across paired base and RLHF-instruct checkpoints to measure:
   * Pre-softmax Aitchison distance $d_A(z_{\text{base}}, z_{\text{instruct}})$,
   * Layer-wise ternary weight divergence (`ospop trit-diff`), and
   * Whether RLHF fine-tuning increases `dim_2_boilerplate` logit mass while depressing `dim_1_anchor` evidentiary recall.
5. **Expand Episode Cardinality ($N = 24$) for Tighter Null Separation:**  
   Double `PROMPT_PAIRS` from $N = 12$ to $N = 24$ episodes so the uncorrelated null control separates cleanly ($p_{\text{null}} > 0.20$) from directed structural conditioning ($p_{\text{treatment}} < 0.001$).
