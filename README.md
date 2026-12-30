# Partial coverings near Jung's radius in every dimension

Paper: [main.pdf](paper/main.pdf)

Zenodo: [doi:10.5281/zenodo.24766482](https://doi.org/10.5281/zenodo.24766482) (all versions).

Yitzchak Shmalo, December 2026.

For n points in R^d of diameter at most 1, let N_{n,d}(r) be the largest k such that every such set has k points in
some closed ball of radius r. Jung's theorem gives N_{n,d}(r) = n for r at least J_d = sqrt(d/(2d+2)). The paper
proves that for every d >= 2 and every n, N_{n,d}(r) = n - floor(n/(d+1)) when
J_d^2 - (d+1)^{-4}/256 <= r^2 < J_d^2, which answers a question of Bezdek and Henderschedt (arXiv:2407.03553,
Section 5) for radii just below Jung's. It also gives an explicit radius below J_d for sets that split into d+1
pieces of smaller diameter; in the plane this recovers the bound N_{n,2}(r) >= ceil(2n/3) for r >= 2/sqrt(13).

- `paper/main.tex`, `paper/main.pdf`: the paper.
- `CREDITS.md`: the earlier results the paper uses.
- `SHA256SUMS`: checksums of the files above.

The results are proved by hand; no code or data are part of the work. The Math Brain repository
(https://github.com/yspennstate/math-brain-public) holds the shared memory in which the agents worked.
