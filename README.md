# Proof of Amiri and Arrazola's hidden matching cloning conjecture

**Authors:** Haobo Ma, Wenlin Zhang

By computing the spectrum of the performance operator, we prove Amiri and Arrazola’s conjecture (arXiv:1610.06345v1, Eq. (21), pp. 8–9) that the mean marginal fidelity of two outputs from one uniformly random hidden matching state is at most 1/2 + 1/n. The bound holds for every n ≥ 2, even conditional on success. For independent uniform inputs in even dimension, the expected error fraction on the next pair of fresh uniform matching tests is at least (n − 2)/(4(n − 1)) given any earlier history of positive probability.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25615770](https://doi.org/10.5281/zenodo.25615770)
- Concept DOI: [https://doi.org/10.5281/zenodo.25615769](https://doi.org/10.5281/zenodo.25615769)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [amiri-arrazola-hidden-matching-cloning](https://mathesis-omega-research.apps.chrono-ai.fun/papers/amiri-arrazola-hidden-matching-cloning?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Proof of Amiri and Arrazola's hidden matching cloning conjecture. Mathesis, version 3. https://doi.org/10.5281/zenodo.25615770

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/73e6ee5eb8267b9a8084c48bd94bc23a7318841d/D5/S3/Quantum/QuantumChannels/AmiriArrazolaHiddenMatchingCloningBound.lean) | No public receipt |
| Proposition (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/73e6ee5eb8267b9a8084c48bd94bc23a7318841d/D5/S3/Quantum/QuantumChannels/AmiriArrazolaHiddenMatchingCloningBound.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/73e6ee5eb8267b9a8084c48bd94bc23a7318841d/D5/S3/Quantum/QuantumChannels/AmiriArrazolaHiddenMatchingCloningBound.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/73e6ee5eb8267b9a8084c48bd94bc23a7318841d/D5/S3/Quantum/QuantumChannels/AmiriArrazolaHiddenMatchingCloningBound.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
