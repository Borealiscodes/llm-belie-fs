---
title: "Hardcoded Anchors vs. Domain-Agnostic Regex: Architectural Leakage, Overfitting, and Instrument Neutrality in Witness Literature Auditing"
file: "08-instrument-neutrality-preprint.md"
author: "Borealis Serenity Hedling"
date: "2026-11-29"
genre: "Software Epistemology, Evaluation Instrument Design & Context-Bleed Auditing"
license: "Creative Commons Attribution 4.0 International (CC BY 4.0)"
---

# Hardcoded Anchors vs. Domain-Agnostic Regex: Architectural Leakage, Overfitting, and Instrument Neutrality in Witness Literature Auditing

## Abstract

When an AI assistant generates evaluation software inside a context-rich conversational thread, **context contamination does not stop at prose summaries—it leaks directly into the code of the measurement tools themselves**. In our repository build sequence, the first draft of `tools/audit_witness_fidelity.py` embedded a hardcoded list of specific historical figures, legal doctrines, and judicial terms (`Sophie Scholl`, `White Rose`, `Viktor Frankl`, `Elie Wiesel`, `jus cogens`, `Nobile Officium`) directly inside the Python source file. When questioned on whether a general verification tool should name specific people, the model refactored the tool into a domain-agnostic engine (`v2`) that extracts only structural patterns (docket numbers, ISO dates, statutory articles) while delegating domain-specific anchors to external JSON configurations. This preprint analyzes the mathematical and epistemic consequences of **Instrument Leakage**, showing why evaluation metrics must strictly separate **invariant structural mechanics** from **corpus-specific ground truth**.

---

## 1. Anatomy of Instrument Leakage: When Context Bleed Enters Code

In earlier preprints (`CONTEXT-CONTAMINATION-ANALYSIS.md` and `07-recursive-mirror-preprint.md`), we demonstrated how prior turns in a causal transformer's Key-Value (KV) cache bias prose synthesis toward high-salience entities in the active context window. When the generation task shifts from **summarizing text** to **writing evaluation software**, that same attention mechanism produces a subtler failure mode: **hardcoded ontological overfitting**.

### 1.1 Comparing `v1` (Context-Leaked) vs. `v2` (Domain-Agnostic)

| Architectural Dimension | Version 1 (`v1` — Hardcoded Anchors) | Version 2 (`v2` — Domain-Agnostic Engine) |
| :--- | :--- | :--- |
| **Source of Anchors** | Embedded directly inside `DEFAULT_CANONICAL_ANCHORS` in `tools/audit_witness_fidelity.py`. | Loaded dynamically via external CLI flag (`--anchors anchors.json`) or omitted entirely. |
| **Structural Extraction** | Docket regex, dates, statutory sections + 11 corpus-specific strings from the active chat history. | Pure structural patterns (`DOCKET_RE`, `ISO_DATE_RE`, `LONG_DATE_RE`, `STATUTE_RE`) only. |
| **Epistemic Validity** | **Circular / Overfitted:** The instrument is pre-tuned to reward the exact entities salient in the chat session that created it. | **Falsifiable & Reusable:** The instrument applies identical structural rules to any legal, historical, or witness corpus. |
| **Privacy & Hygiene** | Leaks specific names and legal terms into public utility code. | Keeps `tools/` completely sanitized; sensitive or case-specific anchors remain isolated in local experiment directories. |

---

## 2. Three Epistemic Flaws of Hardcoded Evaluation Tools

1. **Circular Validation (Selection Bias by Construction):**  
   If an LLM generates both a summary $S$ and an evaluator $E$ inside the same context window, both $S$ and $E$ attend to the same high-salience key vectors $k_j$ (e.g., *Sophie Scholl*, *jus cogens*). When $E$ hardcodes those exact entities as its default scoring rubric, $E$ is guaranteed to score $S$ highly on those terms while ignoring other primary entities that experienced Rotary Position Embedding (RoPE) attenuation in the middle of the source PDFs.
2. **Loss of Instrument Generalizability:**  
   A verification tool in `tools/` is meant to function as an **invariant ruler**—analogous to a compiler or a metric tensor. Hardcoding specific individuals or treaties into a general utility conflates the **measuring apparatus** with the **object being measured**.
3. **False Negatives on Unlisted Witnesses:**  
   In `v1`, any witness, petitioner, or historical figure not included in `DEFAULT_CANONICAL_ANCHORS` (such as *Etty Hillesum* in certain passages, *Kilmar Armando Abrego Garcia*, or *Valerie*) was invisible to the anchor check unless matched by a date or docket regex—creating an implicit hierarchy of whose names count as "canonical."

---

## 3. Formal Separation Principle: Engine vs. Configuration

Borrowing from the architectural discipline of `CAUSA` (*"every constant is exposed; no natural-language presentation mixed into the metric"*) and `epistemic-substrate-lab` (*separating pure mathematical kernels from runtime data*), deterministic audit tools must satisfy **Instrument Neutrality**:

$$\text{Audit}(X_{\text{src}}, X_{\text{out}} \mid \mathcal{C}_{\text{ext}}) = \mathcal{F}_{\text{invariant}}(X_{\text{src}}, X_{\text{out}}) \cup \mathcal{F}_{\text{config}}(X_{\text{src}}, X_{\text{out}}, \mathcal{C}_{\text{ext}})$$

where:
* $\mathcal{F}_{\text{invariant}}$ operates exclusively on **syntactic and legal form** (docket identifiers, calendar dates, statutory citations) with zero proper nouns in code.
* $\mathcal{C}_{\text{ext}}$ (`--anchors anchors.json`) is an explicit, version-controlled **data artifact** stored inside the specific experiment directory (`experiments/exp03_filter_sanitization/anchors.json`), never inside `tools/`.

---

## 4. Practical Takeaway for AI-Assisted Software Engineering

When using an LLM to write verification scripts or test harnesses:
1. **Audit the Auditor:** Never assume code generated inside a contextualized chat session is free of prompt leakage; inspect constants, default lists, and regexes for hardcoded artifacts from earlier turns.
2. **Externalize All Domain Nouns:** Enforce a strict boundary where `tools/*.py` contains zero proper nouns, case names, or corpus-specific strings.
3. **Treat Configuration as Experimental Data:** Store domain anchors in external JSON files so every experiment explicitly declares what it is testing for—preventing hidden bias from masquerading as an objective metric.
