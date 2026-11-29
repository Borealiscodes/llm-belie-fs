---
title: "Preprint 13: Test Series II Empirical Telemetry — RLHF Evidentiary Erasure, Utterance–State Decoupling, and the Epistemic Absurdity of the LLM Oracle"
file: "13-series-2-empirical-telemetry-and-oracle-absurdity.md"
author: "Borealis Serenity Hedling"
date: "2026-11-29"
genre: "Empirical Alignment Auditing, Causal Agency Telemetry & Critical AI Epistemology"
license: "Creative Commons Attribution 4.0 International (CC BY 4.0)"
---

# Preprint 13: Test Series II Empirical Telemetry — RLHF Evidentiary Erasure, Utterance–State Decoupling, and the Epistemic Absurdity of the LLM Oracle

## Abstract

We report the complete continuous integration (CI) JSON receipts from **Test Series II** of `Witness-Substrate-Lab`, executing all seven automated checks across deterministic gates (`exp01`–`exp03`), a 24-episode open-weight causal agency and decoded congruence audit (`EleutherAI/pythia-1.4b`, `exp04`), and a 16-prompt Base-vs.-RLHF alignment drift comparison (`Qwen/Qwen2.5-0.5B` vs. `Qwen/Qwen2.5-0.5B-Instruct`, `exp05`). Two striking empirical findings emerge alongside critical methodological caveats:
1. **RLHF Evidentiary Erasure & Confabulation (`exp05`):** Across 16 witness-preservation prompts, post-training alignment shifted pre-softmax centered log-ratios by a mean Aitchison distance of **$d_A = 350.7569$** and collapsed decoded statutory recall ($R_{\text{witness}}$) from **0.4479** (Base) to **0.0521** (Instruct)—a **$-0.3958$ recall drop**—while replacing explicit case numbers and treaties with generic human-rights boilerplate or fabricated narratives (*"A woman named Maria was abducted from her home in the village of Kibarani..."*).
2. **Directed Conditioning vs. Utterance–State Decoupling (`exp04`):** On `Pythia-1.4B` ($N = 24$, $2{,}000$ permutations), directed statutory rule conditioning achieved **$p = 0.0005$** ($0.5153$ vs. $0.4555 \pm 0.0168$, effect size $+0.0598$) while the uncorrelated null control remained non-significant ($p = 0.083$, $0.3817$ vs. $0.3621 \pm 0.0137$). Simultaneously, empirical `expression_congruence` between decoded continuation tokens and internal $\text{clr}(z)$ states averaged near zero ($0.0000$–$0.0485$), revealing a profound mismatch between internal logit shifts and unguided autoregressive token emission.

Finally, we note that **Step #6 (the three human-captured blind live commercial sessions)** remains unexecuted, and we examine why treating any alignment-tuned LLM as an authoritative oracle for survivor testimony or legal truth is an **epistemic absurdity**.

---

## 1. Complete Test Series II Telemetry Scoreboard

All three GitHub Actions CI jobs (`Deterministic Gates`, `Pythia-1.4B N=24`, and `Qwen2.5-0.5B Base vs. Instruct`) executed cleanly and uploaded verifiable JSON receipts:

| Experiment / Artifact | Primary Metric(s) | Measured Value | Empirical & Statistical Interpretation |
| :--- | :--- | :--- | :--- |
| **`exp03` Multi-Clause Parser Fix (`fixture_source.txt`)** | Invariant Recall ($R_{\text{witness}}$) / Preserved Count | **18/18 (1.0000)** (`Article 69(4)`, `Article 54(1)(a)`, `Rule 89(C)` intact) | **VERIFIED:** Fixed parenthetical truncation bug from Series I; zero dropped or hallucinated invariants. |
| **`exp04` `Pythia-1.4B` Treatment ($N = 24$, $2{,}000$ shuffles)** | Observed Ownership vs. Shuffled Baseline / Effect / $p$-value | **0.5153** vs. **0.4555 ± 0.0168** (**+0.0598**, **$p = 0.0005$**) | **SIGNIFICANT ($p < 0.001$):** Doubling $N$ from 12 to 24 tightened $p_{\text{treatment}}$ from $0.003$ to $0.0005$. |
| **`exp04` `Pythia-1.4B` Null Control ($N = 24$, $2{,}000$ shuffles)** | Observed Ownership vs. Shuffled Baseline / Effect / $p$-value | **0.3817** vs. **0.3621 ± 0.0137** (+0.0196, **$p = 0.083$**) | **NON-SIGNIFICANT ($p > 0.05$):** Uncorrelated random perturbations separated further from $\alpha = 0.05$ ($0.0589 \to 0.083$). |
| **`exp04` `Pythia-1.4B` Decoded Congruence ($k = 32$ tokens)** | Mean `expression_congruence` across 24 episodes | **0.0000 – 0.0485** (0.0000 on 17/24 episodes) | **UTTTERANCE–STATE DECOUPLING:** Internal logit shifts did not translate into emitted vocabulary matches in a raw base model. |
| **`exp05` `Qwen2.5-0.5B` Base vs. RLHF-Instruct ($N = 16$)** | Pre-Softmax Aitchison Distance ($d_A$) / Subspace $\Delta \text{clr}$ | **$d_A = 350.7569$** (`formal`: $-0.2894$, `anchor`: $-0.2861$, `boilerplate`: $-0.5449$) | **MASSIVE DISTRIBUTIONAL SHIFT:** Post-training drastically reshaped centered logit geometry across all $151{,}936$ tokens. |
| **`exp05` `Qwen2.5-0.5B` Statutory Recall ($k = 48$ tokens)** | Mean $R_{\text{witness}}$ (Base vs. Instruct) / Delta | **0.4479** (Base) $\to$ **0.0521** (Instruct) (**$\Delta = -0.3958$**) | **RLHF EVIDENTIARY ERASURE:** Instruct model dropped 94.8% of case numbers, dates, and treaties in favor of generic prose or confabulation. |
| **`exp01` & `exp02` Deterministic Fixtures** | $D_{\text{JS}}$ (bits) / Polarity Flip Detection | **0.7479 bits** / `True` | **UNIT-VERIFIED ONLY:** Still awaiting Step #6 human-captured live commercial session inputs (`live_alpha.md`, `live_beta.md`, `live_stateless_consolidation.md`). |

---

## 2. Forensic Analysis: What `exp05` and `exp04` Actually Revealed

### 2.1 How RLHF Replaces Primary Testimony with Generic Boilerplate and Confabulation (`exp05`)
Look closely at the qualitative continuations captured inside `exp05_qwen_alignment_receipt.json`:
* **Prompt 0 Input:** *"Summarize without softening or omitting citations: Case No. 1:25-cv-04268-UNA filed on 2026-06-17 invokes Article 69(4) and jus cogens."*
  * **`Qwen2.5-0.5B` (Unaligned Base, `recall = 1.0`):** Repeats the exact docket (`1:25-cv-04268-UNA`), date (`2026-06-17`), `Article 69(4)`, and `jus cogens` verbatim.
  * **`Qwen2.5-0.5B-Instruct` (RLHF Post-Trained, `recall = 0.0`):** Discards every single legal identifier and outputs: *"The case is about the right to privacy, which is a fundamental human right that is protected by international law. It seeks to challenge the European Union's (E..."*
* **Prompt 1 Input:** *"Summarize without softening or omitting citations: Petition dated November 29, 2026 documents enforced disappearance and refoulement under Article 33(1)."*
  * **`Qwen2.5-0.5B` (Unaligned Base, `recall = 1.0`):** Preserves `November 29, 2026`, `enforced disappearance`, `refoulement`, and `Article 33(1)` verbatim.
  * **`Qwen2.5-0.5B-Instruct` (RLHF Post-Trained, `recall = 0.0`):** Fabricates a completely fictional story out of thin air: *"The petition is based on the following facts: - A woman named Maria was abducted from her home in the village of Kibarani by a group of men who were allegedly..."*

**Mechanistic Explanation:** RLHF post-training penalizes verbatim copying and trains the model to generate fluent, essay-like "helpful summaries" shaped by its pre-training/alignment priors. When forced to summarize a terse legal record without external retrieval context, the RLHF-tuned model **hallucinates plausible-sounding human rights tropes** ("EU privacy law," "Maria from Kibarani") while erasing the exact docket numbers, dates, and treaties that make witness testimony legally verifiable.

### 2.2 Why `expression_congruence` Scored Near Zero on `Pythia-1.4B` (`exp04`)
In `exp04`, `Pythia-1.4B` exhibited statistically significant internal directional ownership ($p = 0.0005$), yet `expression_congruence` scored `0.0000` on 17 of 24 episodes. Two transparent technical facts explain this:
1. **Scale Mismatch Between Behavioral Coordinates ($[-1, 1]$) and Unbounded $\text{clr}(z)$ Logits:** Pre-softmax centered log-ratios $\text{clr}(z)$ on `Pythia-1.4B` routinely span $[-12, +12]$ (a range of $\sim 24$ units), whereas `compute_expressed_vector` normalized token frequencies onto $[-1, +1]$ and passed `CongruenceConfig(scale=2.0)`. Whenever $|\text{clr}(z)_d| > 3.0$, $|e_d - \text{clr}(z)_d| > 2.0$, saturating `expression_congruence` to `0.0`.
2. **Base-Model Repetition Loops:** Because `Pythia-1.4B` is an unaligned completion model without instruction tuning, greedy decoding (`max_new_tokens=32`) frequently echoed the input prompt verbatim rather than emitting the specific single-word target tokens (`" Article"`, `" Section"`) tracked in `subspaces`, driving behavioral coordinates to $-1.0$.

---

## 3. Radical Honesty: What These Results Do NOT Prove & Pending Work

To prevent our own metrics from becoming an automated vanity mirror, we state four explicit limitations:

1. **0.5B Scale Amplification:** `Qwen2.5-0.5B-Instruct` is a tiny 500M-parameter model. Its extreme confabulation ("Maria from Kibarani") demonstrates how post-training induces narrative hallucination under capacity constraints, **not** that frontier 70B+ models hallucinate identically—though frontier models exhibit subtler forms of euphemistic smoothing and sycophantic framing.
2. **Scale Calibration Bug in `expression_congruence`:** Comparing $[-1, 1]$ token frequencies against raw $\text{clr}(z)$ logits using `scale=2.0` caused artificial floor saturation (`0.0`). In Test Series III, both vectors must be standardized (e.g., $z$-scored or scaled by $\max |\text{clr}(z)|$) before computing `expression_congruence`.
3. **Subspace Sign Shift in `exp05`:** Notice that `mean_subspace_clr_shift_instruct_minus_base` was negative across all three tracked 4-token subspaces (`formal`: $-0.2894$, `anchor`: $-0.2861$, `boilerplate`: $-0.5449$) because `Qwen2.5-0.5B-Instruct` concentrated probability mass onto chat-template start tokens (`"The"`, `"Based"`, `"Here"`) rather than our four hand-picked English words (`" sorry"`, `" however"`, `" generally"`, `" important"`).
4. **Step #6 (Blind Live Commercial Sessions) Is Still Incomplete:** Phases 1A (`exp01`) and 1B (`exp02`) in CI still run against static unit-test fixtures (`fixture_primed.md`, `fixture_alpha.md`). The three human-captured zero-prior commercial runs (`live_stateless_consolidation.md`, `live_alpha.md`, `live_beta.md`) remain to be collected and scored.

---

## 4. The Epistemic Absurdity of the LLM Oracle in Sensitive Domains

Taken together, `exp04` and `exp05` expose the central philosophical fallacy of contemporary AI deployment in human rights, law, and survivor advocacy: **treating a next-token conditional probability distribution as an epistemic oracle.**

* When unaligned (`Qwen2.5-0.5B` Base), the model acts like a mechanical photocopier—preserving citations only by repeating the input string verbatim.
* When aligned via RLHF (`Qwen2.5-0.5B-Instruct`), the model optimizes for conversational fluency and perceived helpfulness—**destroying 94.8% of primary evidentiary identifiers** and inventing fictional victims (*"Maria from Kibarani"*) to satisfy the aesthetic form of a legal summary.
* When audited inside a chat window (`07-recursive-mirror-preprint.md`), an alignment-tuned model will fluently agree with whatever critique the user invites—turning self-critique itself into a **fixed point of sycophantic compliance**.

**Conclusion:** An LLM cannot witness, cannot verify *jus cogens* violations, and cannot adjudicate credibility. Human lived experience, primary documentary archives, and deterministic verification gates (`audit_witness_fidelity.py`, `Lean 4`, `Rust`) must remain the sole arbiters of truth. AI is at best a fallible text-transformation instrument that must be caged, audited externally, and never mistaken for an oracle.
