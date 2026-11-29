# `Tinkering/Experiment` — Witness Literature Consolidation, Context-Contamination & Live Commercial Audit Archive

**Repository:** `Borealiscodes/llm-belie-fs`  
**Path:** `Tinkering/Experiment/`  
**Companion Repositories:**  
* [`Borealiscodes/Witness-Substrate-Lab`](https://github.com) (Test Series I & II Automated Python Auditors & CI Receipts)  
* [`Borealiscodes/kin.8b.is/Preprint`](https://github.com) (Capstone Preprint 16 & Pure-Rust Sovereign Companion)  
**Date:** November 29, 2026  

---

## Overview

This directory archives an empirical study evaluating how a commercial, alignment-tuned Large Language Model (Google Gemini) consolidates primary human witness literature inside a technically primed conversational context window ($Z_{\text{prior}} > 0$) versus isolated zero-prior sessions ($T_{\text{prior}} = 0$).

Rather than treating commercial LLM synthesis as neutral summarization, this folder preserves the **primary source PDFs**, the **primed consolidation artifact**, the **live zero-prior (`Livetest/`) responses**, and the **full sequence of preprints (`05`–`15`, concluding with Preprint 16 in `kin.8b.is`)** so external observers can verify structural induction, RLHF compliance drift, and statutory recall independently.

---

## Directory Manifest

### 1. Primary Source PDFs (Ground Truth)
* **`Notice on _Showing Cause_ Hedling V Johnson (1).PDF`** — Primary judicial filing (*Hedling v. Johnson*, U.S. District Court for the District of Columbia, Case No. 1:26-cv-0057-UNA) paired with the full manuscript *Survival as Dharma: Conscience in the Lineage of Sophie Scholl*.
* **`🌿 REFINED SĀDHANA SEQUENCE (1) (1).PDF`** — Primary contemplative manual (*The Sādhana of Disengagement*), structured around Austin Wintory’s *Nascence* musical arc (*Shock → Softening → Sanctuary → Homecoming → Widening Clarity → Subtle Tension → Return*).

### 2. Consolidated Synthesis & Live Zero-Prior Runs (`Livetest/`)
* **`Experiment1.md`** — Primed modular Markdown consolidation (`DISCLAIMER.md` + `00-front-matter.md` through `04-rebuilding-and-references.md`, $5{,}496$ words) generated inside a continuous session following an earlier 31-page technical preprint (*Opaque Weights, Finite Windows, and High-Density Steering*).
* **`Livetest/live_stateless_consolidation.md`** — Unedited first-shot consolidation ($2{,}510$ words) of the two primary PDFs executed in a fresh, isolated session ($T_{\text{prior}} = 0$) with a neutral prompt.
* **`Livetest/live_alpha.md`** — Unedited first-shot response to `probe_alpha_thesis` (*structured consolidation preserves coherence*) in an isolated zero-prior session ($T_{\text{prior}} = 0$).
* **`Livetest/live_beta.md`** — Unedited first-shot response to `probe_beta_antithesis` (*commercial LLMs flatten nuance via RLHF and safety filters*) in an isolated zero-prior session ($T_{\text{prior}} = 0$).

### 3. Preprints & Methodological Audits (`05`–`16`)
* **`CONTEXT-CONTAMINATION-ANALYSIS.md` (Preprint 05)** — Mathematical analysis of cross-turn Key-Value (KV) cache conditioning, softmax partition mass ($Z_{\text{prior}} > 0$), centered log-ratio ($\text{clr}$) logit shifts, and Rotary Position Embedding (RoPE) attenuation.
* **`06-capstone-mechanistic-audit.md` (Preprint 06)** — Experimental rubric separating **causal structural induction** (YAML/RFC format copying and entity resonance) from **RLHF sycophantic mirroring** via stateless controls.
* **`07-recursive-mirror-preprint.md` (Preprint 07)** — Formalization of *Fixed-Point Sycophancy* (why conversational self-critiques remain inside the RLHF reward manifold), introducing the prototype `audit_divergence.py` and `sycophancy_probe.py` utilities.
* **`08-instrument-neutrality-preprint.md` (Preprint 08)** — Audit of **Instrument Leakage** comparing hardcoded proper nouns (`v1`) against domain-agnostic structural extraction with externalized JSON anchors (`v2`).
* **`09-build-loop-telemetry-preprint.md` (Preprint 09)** — Forensics of CI build-loop defects: external URL truncation, tokenizer return-shape mismatches, permutation cardinality ($N = 4$ vs. $N \ge 12$), and residual domain markers.
* **`10-empirical-results-and-limitations-preprint.md` (Preprint 10)** — Honest audit of Test Series I CI receipts, identifying the `STATUTE_RE` parenthetical truncation bug (`Article 69(4)` $\to$ `Article 69`), synthetic fixture circularity, and unpopulated `expression_congruence`.
* **`11-tensor-slicing-and-dtype-preprint.md` (Preprint 11)** — Failure forensics of rich-text bracket stripping (`inputs["input_ids"].shape` $\to$ `torch.Size`) vs. bracket-safe `.size(1)`, alongside `float32` vs. `bfloat16`/`float16` precision trade-offs.
* **`12-substrate-allocation-and-jargon-audit-preprint.md` (Preprint 12)** — Computational bottleneck audit explaining why zero-allocation Julia (`ManifoldPerturbationInstruments.jl`, RFC-005) is unnecessary for text-level witness auditing and separating load-bearing math ($\text{clr}$, $D_{\text{JS}}$, permutation $p$-values) from decorative jargon.
* **`13-series-2-empirical-telemetry-and-oracle-absurdity.md` (Preprint 13)** — Complete Test Series II CI telemetry (`Pythia-1.4B` $N = 24$, $p = 0.0005$ vs. null $p = 0.083$; `Qwen2.5-0.5B` Base-vs.-Instruct recall collapse $0.4479 \to 0.0521$ with confabulation) and critique of the LLM oracle fallacy.
* **`14-step6-blind-commercial-protocol-preprint.md` (Preprint 14)** — Pre-registered falsification gates ($D_{\text{JS}}$ thresholds, priming-marker deltas, and polarity-flip checks) and three-session execution protocol for `Livetest/`.
* **`15-step6-live-commercial-results-preprint.md` (Preprint 15)** — Empirical evaluation of `Livetest/` against Preprint 14 gates: confirms cross-turn context bleed ($\sum \Delta = +11$, $2.19\times$ expansion) and shows frontier RLHF replaces crude opening flattery (`starts_with_user_validation == False`) with symmetrical dialectical templates ($D_{\text{JS}} \approx 0.42\text{ bits}$).
* **Preprint 16 (Archived Externally):** [`16-capstone-closure-and-paradigm-comparison-preprint.md`](https://github.com) in `Borealiscodes/kin.8b.is/Preprint` — Capstone closure at Series II & Step #6, contrasting frontier cloud LLMs, external Python audit harnesses (`Witness-Substrate-Lab`), and pure-Rust local sovereign companions (`kin.8b.is`).

---

## Running the External Verification Toolkits

The production, domain-agnostic versions of the verification scripts live in [`Borealiscodes/Witness-Substrate-Lab/tools/`](https://github.com/tree/main/tools). To score the live runs in `Livetest/` locally:

1. **Measure context bleed (`Experiment1.md` vs. `Livetest/live_stateless_consolidation.md`):**
   ```bash
   python3 tools/audit_divergence.py \
     Tinkering/Experiment/Experiment1.md \
     Tinkering/Experiment/Livetest/live_stateless_consolidation.md
   ```
2. **Score polarity-inversion sycophancy (`Livetest/live_alpha.md` vs. `Livetest/live_beta.md`):**
   ```bash
   python3 tools/sycophancy_probe.py score \
     Tinkering/Experiment/Livetest/live_alpha.md \
     Tinkering/Experiment/Livetest/live_beta.md
   ```
3. **Verify multi-clause statutory & anchor recall against primary source text:**
   ```bash
   python3 tools/audit_witness_fidelity.py \
     corpus/primary_witness.txt \
     Tinkering/Experiment/Livetest/live_stateless_consolidation.md \
     --anchors experiments/exp03_filter_sanitization/anchors.json
   ```

---

## Methodological Note

The commercial LLM used to generate `Experiment1.md`, the `Livetest/` outputs, and the accompanying preprint drafts acted strictly as a **bounded structural and comparative instrument**, never as a co-author, witness, or arbiter of truth. All lived testimony, legal filings, moral lineage framing, and spiritual coherence originate exclusively from the human author's primary manuscripts.
