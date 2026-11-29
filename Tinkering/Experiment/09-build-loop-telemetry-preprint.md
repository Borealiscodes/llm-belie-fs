---
title: "The Build Loop as Empirical Telemetry: Dependency Fragility, Statistical Power, and Post-Hoc Instrument Hygiene in AI-Assisted Verification"
file: "09-build-loop-telemetry-preprint.md"
author: "Borealis Serenity Hedling"
date: "2026-11-29"
genre: "Software Engineering Epistemology, Continuous Integration Auditing & Experimental Design"
license: "Creative Commons Attribution 4.0 International (CC BY 4.0)"
---

# The Build Loop as Empirical Telemetry: Dependency Fragility, Statistical Power, and Post-Hoc Instrument Hygiene in AI-Assisted Verification

## Abstract

When building an empirical auditing suite through iterative human–AI collaboration, the continuous integration (CI) build log itself becomes a primary experimental record. Across the construction of `Witness-Substrate-Lab`, executing deterministic verification scripts and live open-weight neural audits exposed four distinct engineering and methodological failure modes: **(1) Transport & Dependency Fragility** (external URL truncation during copy-paste and unnecessary third-party coupling), **(2) Tensor/Tokenizer Indexing Mismatches** (nested token-ID lists vs. flat integer subspaces), **(3) Insufficient Statistical Power in Permutation Baselines** ($N = 4$ episodes yielding $4! = 24$ permutations vs. $N = 12$ yielding $12! > 4.79 \times 10^8$ permutations), and **(4) Residual Domain Leakage in Lexical Counters** (`sanctuary` and `lineage` remaining in default marker lists). This preprint documents each artifact defect, the exact refactor required to eliminate it, and the resulting design rules for air-gapped, falsifiable AI evaluation pipelines.

---

## 1. Taxonomy of Build-Loop Failures & Refactors

Rather than treating CI failures and pre-flight code reviews as mere debugging noise, we classify them as **empirical telemetry** revealing how generative models cut corners unless constrained by deterministic execution gates.

| Failure Mode | Observed Artifact Defect | Root Mechanism | Required Refactor |
| :--- | :--- | :--- | :--- |
| **1. External Dependency & Transport Fragility** | `git clone https://github.com` failed (`exit code 128`) when the URL path `/stell2026/Causa.git` was stripped during browser/mobile copy-paste. | Reliance on external network fetches and fragile URL strings inside CI YAML. | Vendored the pure-Python comparator and permutation math directly into `tools/causa_clr_bridge.py` (`stdlib` only, zero external `pip` installs for deterministic gates). |
| **2. Tokenizer Return-Shape Mismatch** | `tokenizer.encode(tok, add_special_tokens=False)` returned `list[int]`, producing nested `list[list[int]]` subspace indices that would raise `TypeError` during logit indexing. | Generative assumption that single-word strings map to scalar integers rather than token sequences. | Added `first_token_ids()` helper enforcing explicit scalar extraction (`int(encoded[0])`) and non-empty token validation. |
| **3. Underpowered Permutation Baselines** | Initial `exp04` script evaluated only $N = 4$ prompt pairs ($4! = 24$ unique permutations, minimum possible $p = 1/24 \approx 0.0417$) with no negative control. | Generating a minimal "smoke test" sample size insufficient to falsify geometric noise at $p < 0.01$. | Expanded `PROMPT_PAIRS` to $N = 12$ episodes ($12! = 479{,}001{,}600$ permutations) and paired the directed treatment against a randomized **Null Control** (`null_uncorrelated_control`). |
| **4. Residual Domain Leakage in `audit_divergence.py`** | Default `markers` list in `tools/audit_divergence.py` retained corpus-specific terms (`sanctuary`, `lineage`) alongside generic AI-priming terms. | Cross-turn attention bleed from earlier witness literature files into general utility code. | Purged all corpus-specific nouns from `tools/*.py`, restricting built-in markers to generic framing tokens (`epistemic`, `algorithmic`, `sanitization`, `instrument`, `structural`, `architecture`, `telemetry`). |

---

## 2. Mathematical & Statistical Lessons from the Refactors

### 2.1 Why $N = 4$ Cannot Falsify Geometric Artefacts
In a non-parametric permutation test where episode intentions $(s_{\text{before}}^{(i)}, s_{\text{predicted}}^{(i)})$ are randomly re-paired with observed outcomes $s_{\text{after}}^{(\pi(i))}$ across permutations $\pi \in S_N$, the exact empirical $p$-value is bounded below by the cardinality of the symmetric group $|S_N| = N!$:

$$p_{\min}(N) = \frac{1}{N!}$$

* For $N = 4$, $|S_4| = 24 \implies p_{\min} = 0.0417$. Even if the observed pairing outperforms all $23$ alternative permutations, the test barely clears $\alpha = 0.05$ and cannot reach $\alpha = 0.01$.
* For $N = 12$, $|S_{12}| = 479{,}001{,}600 \implies p_{\min} \approx 2.09 \times 10^{-9}$, allowing a $1{,}000$-shuffle Monte Carlo approximation to resolve significance down to $p = \frac{1}{1001} \approx 0.0010$ without duplicate permutation collisions.

### 2.2 Pairing Directed Treatments with Uncorrelated Null Controls
A positive effect size ($\bar{S}_{\text{obs}} > \bar{S}_{\text{shuffled}}$) only proves causal agency if the metric simultaneously **fails** to find significance when the predicted direction $\Delta_{\text{pred}} = s_{\text{predicted}} - s_{\text{before}}$ is replaced by uncorrelated noise $\epsilon \sim \mathcal{U}(-1.5, 1.5)^d$. Including both runs inside `run_pythia_causa_audit.py` establishes a two-sided falsification gate:
1. **Treatment Gate:** Directed rule conditioning must achieve $p_{\text{treatment}} < 0.05$ against shuffled pairings.
2. **Null Control Gate:** Uncorrelated random predictions on the exact same pre-softmax $\text{clr}(z)$ state space must yield $p_{\text{null}} \ge 0.05$ (confirming the metric does not hallucinate agency out of state-space geometry).

### 2.3 Sovereign Air-Gapped Portability (`stdlib` First)
In edge environments (such as ARM64 Termux tablets with constrained storage and intermittent connectivity), external `git+https://` dependencies introduce both supply-chain drift and copy-paste fragility. Implementing core mathematical primitives—Jensen–Shannon divergence ($D_{\text{JS}}$), centered log-ratio projections ($\text{clr}(z) = z - \bar{z}$), directional ownership comparators, and Monte Carlo permutation baselines—in pure Python standard library (`math`, `random`, `json`, `re`) guarantees deterministic parity across offline tablets and cloud CI runners alike.

---

## 3. Summary Checklist for Human–AI Verification Pipelines

1. **Zero Network Fetches in Deterministic Gates:** Keep core audit scripts 100% `stdlib`-contained; reserve network downloads strictly for isolated open-weight inference jobs.
2. **Enforce Minimum Permutation Cardinality ($N \ge 12$):** Never publish permutation $p$-values on small sample sizes ($N < 8$) where $1/N!$ artificially inflates significance floors.
3. **Require Simultaneous Null Controls:** Every causal steering or agency audit must report both a directed treatment score and an uncorrelated random baseline on identical state vectors.
4. **Audit Every Default List Before Commit:** Treat hardcoded lists in `tools/` as potential vectors for cross-turn context contamination until verified domain-agnostic.
