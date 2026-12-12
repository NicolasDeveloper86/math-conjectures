# Maximum-Diagonal Perfect Matchings on the $2n \times 2n$ Diagonal Grid (OEIS A403080)

- **Source:** Dawid Ryłko, [OEIS A403080](https://oeis.org/A403080) (December 2, 2026):
  > *"Triangle read by rows: $T(n, k)$ is the number of perfect matchings in the $2n \times 2n$ grid graph with the diagonal edges from $(i, j)$ to $(i+1, j+1)$ added that use exactly $2k$ diagonal edges, $0 \le k \le n(n-1)$. Conjecture: $T(n, n(n-1)) = n!^2$ for even $n$ and $(n-1)!(n+1)!$ for odd $n$; true for $n \le 10$."*
- **Verdict:** **Proved for all $n \ge 1$.**
- **Files:**
  - [`PROOF.md`](PROOF.md): complete elementary bijective proof for all $n \ge 1$.
  - [`verify_a403080.py`](verify_a403080.py): exact profile-DP verifier matching the full OEIS A403080 triangle for $n = 1, 2, 3$, exact backtracking on the diagonal parity reduction for $n = 1 \dots 5$, and verification of the Unique Allowed Neighbor Lemma through $n = 15$.

## Two fewer diagonal edges

For $n\ge 2$, the penultimate entry of row $n$ satisfies

$$
T(n,n(n-1)-1)=\frac{2n(n-1)(2n+5)}9 T(n,n(n-1)).
$$

The [proof](PENULTIMATE.md) prescribes the grid-edge endpoints on one odd diagonal and requires one endpoint on each other odd diagonal. For a fixed board, every admissible pattern of the same size on the chosen diagonal occurs equally often. The [illustrated note](Two-fewer-diagonals.pdf) shows the change on a $6\times 6$ board.

## Run verification

```bash
python3 verify_a403080.py
python3 verify_counts.py
```

[`verify_counts.py`](verify_counts.py) computes the full matching polynomial through $n=6$ and checks every admissible three-mark pattern through $n=12$ by a separate diagonal enumeration. For an additional row-by-row check of all 1,958 single-line prescriptions through $n=7$, run `python3 verify_counts.py --patterns 7`.
