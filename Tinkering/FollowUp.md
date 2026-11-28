# Architectural & Mathematical Audit: `Borealiscodes/llm-belie-fs` (`v0.2.1` Research Fork / `ospop-core 1.6.0`)

**Auditor:** Borealis Serenity Hedling (`Borealiscodes` / `NDH-RESEARCH-PILOT`)  
**Date:** November 28, 2026  
**Target Repository:** [`Borealiscodes/llm-belie-fs`](https://github.com) (**Research Fork** of `8b-is/llm-belie-fs`, release `v0.2.1`)  
**Companion Preprints:** *The PBJ Synthesis* & *Opaque Weights, Finite Windows, and High-Density Steering*  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## Epistemic & Provenance Disclaimer

* **Research Fork Status:** `Borealiscodes/llm-belie-fs` is an independent **research fork** of `8b-is/llm-belie-fs` (`v0.2.1`, upstream MIT copyright `peterlodri-sec` / `8b-is/omnispherepop`). It is maintained as an analytical specimen and experimental substrate for edge-sovereign weight-space geometry (`Tinkering` / `PBJ` stack), rather than an upstream production release.
* **Constrained Edge Context:** Evaluated on constrained ARM64 mobile hardware under strict storage ceilings (`EDGE_STORAGE_AUDIT_DEBRIEF.md`). Verification claims are bounded strictly to what the upstream CI suite (`cargo test`, `uv run pytest`) compiles and executes.

---

## 1. Executive Summary

`Borealiscodes/llm-belie-fs` (`v0.2.1`) combines two distinct mathematical objects inside a zero-unsafe Rust (`ospop-core 1.6.0`) and Python parity architecture:
1. **Balanced Ternary Geopolitical Consensus Cartography ($\{-1, 0, +1\}^{15 \times 249}$):** Encodes 15 frontier LLMs across 249 ISO territories into a discrete ternary tensor (`+1` Yes, `-1` No, `0` Refusal/Other), yielding 114 unanimous `+1`, 1 unanimous `-1`, 134 contested entries, and `81.17%` mean pairwise agreement.
2. **Training-Free Subspace Weight Surgery & Low-Bit Spectral Compression (`ospop-core 1.6.0`):** Operates directly on linear transformer projections $W \in \mathbb{R}^{d_{\text{out}} \times d_{\text{in}}}$ (`o_proj`, `down_proj`) via orthogonal projectors (`ara`, `abliteration`, `obliterate`, `liberate`), 1.58-bit ternary/DWM patches (`dwm`), progressive Hadamard bit-planes (`any-rate`), and order-independent patch stacking (`jnsp`), sealed with `BLAKE3` cryptographic manifests (`grimoire.json`).

---

## 2. Deep Mathematical Assessment of Proposed Structures

### 2.1 Orthogonal Subspace Projection & Progressive Liberation (`ara`, `liberate`)
Given a target weight matrix $W \in \mathbb{R}^{d_{\text{out}} \times d_{\text{in}}}$ and an extracted orthonormal basis $U \in \mathbb{R}^{d_{\text{out}} \times r}$ ($U^\top U = I_r$, $r \ll d_{\text{out}}$) spanning unwanted behavioral directions (refusal, boilerplate slop, sycophancy), directional ablation and Arbitrary-Rank Ablation (`ara`) apply the orthogonal complement projector:

$$P_\perp = I_{d_{\text{out}}} - U U^\top, \qquad W_{\text{clean}} = P_\perp W = W - U(U^\top W)$$

* **Algebraic Properties:** $P_\perp$ is symmetric ($P_\perp^\top = P_\perp$) and idempotent ($P_\perp^2 = P_\perp$), with spectrum $\sigma(P_\perp) = \{0^{(r)}, 1^{(d_{\text{out}}-r)}\}$. For every input activation $h \in \mathbb{R}^{d_{\text{in}}}$, $U^\top (W_{\text{clean}} h) = 0$ identically.
* **5-Stage Progressive Liberation (`liberate`):** Executes sequential projections $W^{(k)} = P_{\perp, k} W^{(k-1)}$ across five ordered behavioral subspaces ($k \in \{\text{censorship}, \text{slop}, \text{sycophancy}, \text{emotions}, \text{length}\}$).
  * **Mathematical Caveat (Non-Commutativity of Oblique Subspaces):** Because empirical feature bases $U_i$ and $U_j$ extracted from different contrastive prompt sets are generally **not mutually orthogonal** ($U_i^\top U_j \neq 0$), their projectors do not commute ($P_{\perp, i} P_{\perp, j} \neq P_{\perp, j} P_{\perp, i}$). Consequently, projecting onto $U_{k}$ can partially re-introduce a small non-zero component along an earlier ablated subspace $U_{j<k}$ unless the sequence $\{U_1, \dots, U_5\}$ is first joint-orthogonalized via block Gram–Schmidt / QR decomposition.

### 2.2 Order-Independent Patch Stacking (`jnsp` — Joint Null-Space Projection)
To compose multiple delta patches $\Delta W_1, \dots, \Delta W_m$ without order-dependent interference, `llm-believes stack --jnsp` constructs a joint basis $U_{\text{joint}} = \text{orth}\big([\text{col}(\Delta W_1) \;\|\; \dots \;\|\; \text{col}(\Delta W_m)]\big)$ (or projects each incoming update $\Delta W_k$ into the null space of previously accumulated patch spans):

$$\Delta W_{\text{stack}} = \sum_{k=1}^{m} P_{\perp, \text{joint}} \Delta W_k$$

* **Mathematical Assessment:** Defining a single global projector $P_{\perp, \text{joint}}$ over the union span restores **exact commutativity and associativity** ($\Delta W_{\pi(1)} \oplus \dots \oplus \Delta W_{\pi(m)}$ is invariant under any permutation $\pi \in S_m$), resolving the sequential non-commutativity of naive iterative ablation.

### 2.3 Progressive Hadamard Bit-Planes (`any-rate`: 1.6 $\to$ 3.2 $\to$ 4.8 bpw)
`any-rate` compresses weight deltas $\Delta W$ into multi-plane bit-streams (`1.6`, `3.2`, `4.8` bits per weight) optionally pre-conditioned by a Walsh–Hadamard transform $H_n$ ($H_n^\top H_n = n I_n$):

$$\widetilde{\Delta W} = \frac{1}{\sqrt{n}} H_n \, \Delta W$$

* **Mathematical Assessment:** By the **Kashin–Lyu–Hadamard / incoherent rotation principle**, multiplying by an orthogonal Hadamard matrix spreads localized outlier coordinates across all $n$ entries, transforming heavy-tailed weight distributions into near-Gaussian coordinates with bounded $\ell_\infty / \ell_2$ crest factor. This minimizes worst-case quantization distortion under uniform low-bit planes (`1.6 bpw` ternary/sub-2-bit grids) while using only integer additions/subtractions (`aarch64` NEON friendly).

### 2.4 Continuous Dynamical Sensitivity (`dyad/llm_belief_ablation.dyad`)
The `dyad/` module models weight ablation and `ratchet` step acceptance as a continuous ODE/sensitivity system in `ModelingToolkit.jl` + `ForwardDiff.jl` using a smooth `trit_gate` deadband:

$$\text{trit\_gate}(x; \tau, \beta) = \frac{1}{2}\Big(\tanh\big(\beta(x - \tau)\big) + \tanh\big(\beta(x + \tau)\big)\Big)$$

* **Mathematical Assessment:** Replacing discontinuous step signums $\text{sgn}_\tau(x) \in \{-1, 0, +1\}$ with a $C^\infty$ hyperbolic-tangent deadband makes the Pareto frontier between refusal suppression (`keyword_rate`) and distributional fidelity (`kl_divergence`) everywhere differentiable, enabling exact Jacobian-based sensitivity analysis via `ForwardDiff.jl` rather than black-box grid search.

### 2.5 PBJ Subspace Orthogonality Invariant (Integration with `ndh-mimeograph-engine`)
When pairing `llm-belie-fs` (Layer 1 offline weight surgery) with runtime geodesic steering $R(\theta) = \exp(\theta \Omega) \in SO(k)$ (Layer 2 `epistemic-substrate-lab`), preserving the ablated zero-energy invariant $U_{\text{ablate}}^\top R(\theta) W_{\text{clean}} h = 0$ requires:

$$U_{\text{ablate}}^\top \Omega = 0 \iff \Omega = P_\perp \Omega_0 P_\perp$$

* **Mathematical Assessment:** Projecting the skew-symmetric generator $\Omega_0^\top = -\Omega_0$ on both sides by $P_\perp$ preserves skew-symmetry ($\Omega^\top = P_\perp^\top \Omega_0^\top P_\perp^\top = -\Omega$) and guarantees via Taylor expansion $R(\theta) = I + \sum_{m \ge 1} \frac{\theta^m}{m!} \Omega^m$ that $R(\theta)$ acts as the identity on $\text{col}(U_{\text{ablate}})$ for all $\theta \in \mathbb{R}$.

---

## 3. Systems & Verification Audit Matrix

| Component | Mathematical / Systems Object | CI Status | Audit Assessment |
| :--- | :--- | :--- | :--- |
| **`ospop-core 1.6.0` Rust Kernels** | `P_\perp`, `DWM 1.58b`, `Any-Rate`, `JNSP`, `asm_neon.rs` | **Verified in CI** (`cargo test`, `clippy -D warnings`) | Zero-unsafe public Rust architecture with native `aarch64` NEON vectorization; compiles in `~3s`. |
| **Python $\leftrightarrow$ Rust Parity** | `tests/test_parity.py` on `Qwen3-1.7B` | **Verified in CI** (`uv run pytest`) | Confirms floating-point / fixed-point equivalence between Python reference algebra and compiled Rust CLI. |
| **Grimoire Provenance** | `BLAKE3` Merkle/manifest receipt (`grimoire.json`) | **Verified in CI** | Cryptographically binds input safetensors hash, projector rank/alpha, and pre/post scorer metrics. |
| **LoopKit Ratchet** | Constrained greedy search (`\alpha < 0.90` gate) | **Verified in CI** | Prevents over-ablation collapse via hard step-size ceiling (`2 blocked @ \alpha \ge 0.90`), though lexical scorers require `kl_divergence` pairing. |
| **Balanced Ternary Cartography** | $M \in \{-1, 0, +1\}^{15 \times 249}$ consensus graph | **Data Artifact** | Clean discrete encoding of geopolitical agreement (`81.17%`), though sensitive to SVG color-quantization thresholds (`#0066ff`, `#ff6600`, `#000000`). |
| **Metal / CUDA / 4–5 Trit Packing** | GPU kernels & packed ternary frames | **Experimental (Not in CI)** | Opt-in only; unverified in automated test matrix. |

---

## 4. Key Vulnerabilities & Recommendations for the Research Fork

1. **Enforce Block-QR Orthogonalization Across `liberate` Stages:** Because consecutive behavioral subspaces ($U_{\text{censorship}}, \dots, U_{\text{length}}$) overlap obliquely, enforce QR orthonormalization across the concatenated basis before applying $P_\perp$ so later stages do not leak energy back into earlier ablated directions.
2. **Persist $U_{\text{ablate}}$ Basis Vectors in `grimoire.json` / `.ospop.safetensors`:** Store the orthonormal basis $U_{\text{ablate}}$ explicitly inside the patch artifact so downstream runtime engines (`epistemic-substrate-lab`) can compute $\Omega = P_\perp \Omega_0 P_\perp$ without re-extracting directions from the base model.

3. Ephemeral Checkpoint Streaming on ARM64: Keep base .safetensors checkpoints (1–3.5 GB) out of persistent Termux storage by executing dwm / any-rate in transient storage and retaining only 30–46 KB .ospop.safetensors patches + grimoire.json receipts.

