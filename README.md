# Erdős Problem 533 — $\delta_3(4) = 0$ (Lean 4)

A self-contained Lean 4 formalization of `Erdos533.erdos_533.variants.delta_four_eq_zero` from
[`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/blob/d3dbc6f0a6e87ee69238d653b045db30ca5a6c63/FormalConjectures/ErdosProblems/533.lean)
(upstream commit `d3dbc6f0a6e87ee69238d653b045db30ca5a6c63`).

> **Attribution:** Formalized by **Gemini Neon** under the direction of **洪浩淼 (Hong Haomiao)** (`@dumbjack`), who maintains this repository.
> Original result by **P. Erdős, A. Hajnal, M. Simonovits, V. T. Sós, and E. Szemerédi** (*Turán-Ramsey theorems and $K_p$-independence numbers*, Combin. Probab. Comput. **3** (1994), 297–325); problem statement adapted from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures) and [Erdős Problems #533](https://www.erdosproblems.com/533).

## Theorem Statement

```lean
theorem Erdos533.erdos_533.variants.delta_four_eq_zero :
    ∀ δ : ℝ, 0 < δ → ∃ c : ℝ, 0 < c ∧ ∀ᶠ n : ℕ in atTop,
      ∀ G : SimpleGraph (Fin n), G.CliqueFree 4 →
        δ * (n : ℝ) ^ 2 ≤ G.edgeFinset.card →
          ∃ S : Finset (Fin n), c * n ≤ (S.card : ℝ) ∧
            G.CliqueFreeOn (S : Set (Fin n)) 3
```

## Proof Outline

By the handshaking lemma, $\sum_{v \in V(G)} \deg(v) = 2 |E(G)| \ge 2\delta n^2$, so for $n \ge 1$ some vertex $v$ has degree at least $2\delta n$. Its neighborhood $S = N_G(v)$ has cardinality $\deg(v) \ge 2\delta n$ and is triangle-free: any triangle in $N_G(v)$ together with $v$ would form a $K_4$ in $G$, contradicting `G.CliqueFree 4`.

## Verification

- **Toolchain:** `leanprover/lean4:v4.36.0`
- **Mathlib:** `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`
- **Build:** `lake build Challenge Solution` (`Solution.lean`: 0 errors, 0 warnings, 0 `sorry`)
- **Axioms:** `#print axioms Erdos533.erdos_533.variants.delta_four_eq_zero` depends only on `[propext, Classical.choice, Quot.sound]`
- **Statement Parity:** `set_option pp.all true` confirms exact 0-diff match between `Challenge.lean` and `Solution.lean`

## License

Apache-2.0 (see `LICENSE`).
