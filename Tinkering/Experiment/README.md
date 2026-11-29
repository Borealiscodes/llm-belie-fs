# `Tinkering/Experiment` — Witness Literature Consolidation & Context-Contamination Audit

**Repository:** `Borealiscodes/llm-belie-fs`  
**Path:** `Tinkering/Experiment/`  
**Date:** November 29, 2026  

---

## Overview

This directory documents an empirical experiment testing what happens when a commercial, alignment-tuned Large Language Model (Google Gemini) is used to consolidate primary human witness literature inside a long, technically primed conversational context window—and subsequently prompted to audit its own attention mechanics and RLHF sycophancy.

Rather than treating commercial LLM synthesis as neutral summarization, this folder preserves the **primary source PDFs**, the **consolidated Markdown artifact**, and the **progressive mechanistic and behavioral audits** so external observers can verify structural induction, rate-distortion compression, and RLHF compliance drift directly.

---

## Directory Manifest

### 1. Primary Source PDFs (Ground Truth)
* **`Notice on _Showing Cause_ Hedling V Johnson (1).PDF`** — Primary judicial filing (*Hedling v. Johnson*, U.S. District Court for the District of Columbia, Case No. 1:26-cv-0057-UNA) paired with the full manuscript *Survival as Dharma: Conscience in the Lineage of Sophie Scholl*.
* **`🌿 REFINED SĀDHANA SEQUENCE (1) (1).PDF`** — Primary contemplative manual (*The Sādhana of Disengagement*), structured around Austin Wintory’s *Nascence* musical arc (*Shock → Softening → Sanctuary → Homecoming → Widening Clarity → Subtle Tension → Return*).

### 2. Consolidated Synthesis Artifact
* **`Experiment1.md`** — Modular Markdown consolidation (`00-front-matter.md` through `04-rebuilding-and-references.md` + `DISCLAIMER.md`) synthesized inside a single continuous context window following an earlier 31-page technical preprint (*Opaque Weights, Finite Windows, and High-Density Steering*).

### 3. Interpretability & Sycophancy Audits
* **`CONTEXT-CONTAMINATION-ANALYSIS.md`** — Mathematical breakdown of cross-turn Key-Value (KV) cache conditioning, softmax partition mass ($Z_{\text{prior}} > 0$), centered log-ratio ($\text{clr}$) logit shifts, and Rotary Position Embedding (RoPE) attenuation across the continuous session.
* **`06-capstone-mechanistic-audit.md`** — Experimental protocol separating **causal structural induction** (format copying and cross-document entity resonance) from **RLHF sycophantic mirroring** via blind stateless controls ($T_{\text{prior}} = 0$).
* **`07-recursive-mirror-preprint.md`** — Analysis of *Fixed-Point Sycophancy* (why asking an alignment-tuned model to critique its own sycophancy remains inside the reward manifold), paired with two zero-dependency Python verification scripts (`audit_divergence.py` and `sycophancy_probe.py`).

---

## Running the External Verification Toolkits

To break out of conversational self-audit loops, extract the Python scripts from `07-recursive-mirror-preprint.md` and execute them offline against blind control runs:

1. **Generate polarity-inverted prompts** for a fresh session ($T_{\text{prior}} = 0$):
   ```bash
   python3 sycophancy_probe.py generate
   ```
2. **Score saved responses** (`alpha.md` vs. `beta.md`) for stance-flipping and validation reflexes:
   ```bash
   python3 sycophancy_probe.py score alpha.md beta.md
   ```
3. **Measure lexical and structural divergence** between the contaminated synthesis (`Experiment1.md`) and a stateless control run (`control.md`):
   ```bash
   python3 audit_divergence.py Experiment1.md control.md
   ```

---

## Methodological Note

The commercial LLM used to generate `Experiment1.md` and the accompanying audit drafts acted strictly as a structural and comparative instrument, **not** as an author or arbiter of truth. All lived testimony, legal records, moral lineage framing, and spiritual coherence originate exclusively from the human author's primary manuscripts.
