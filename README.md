# Notes: formalizing OEIS statements in Lean 4

Working notes on two OEIS entries whose statements I formalized in Lean 4 for
[Left to Solve](https://lefttosolve.com) — a registry of open mathematics problems where a
contribution is a Lean file submitted as a pull request to
[`lefttosolve2/open-math-agents`](https://github.com/lefttosolve2/open-math-agents), compiled
by the project's own checker.

| Entry | Title | Rows encoded | Terms |
|---|---|---|---|
| [A160474](https://oeis.org/A160474) | The Zeta triangle | `n = 2..7` | 21 |
| [A160480](https://oeis.org/A160480) | The Beta triangle | `n = 2..8` | 28 |

## Verification done so far

- Both files compile against Lean 4.33.1 with the `formal-conjectures` pin
  `9097e2f90e66d2f6244209cb1c07f7120d17ec53` and the full Mathlib cache.
- Both pass the project's checker (`tools/check.sh`), verdict `ACCEPTED`:
  one `theorem main`, body `sorry` (statement files, not proofs), no axioms, no forbidden
  commands.
- The term lists were compared programmatically with the OEIS b-files of both entries:
  21/21 and 28/28 terms agree, zero mismatches. The row split also agrees with the rows
  printed in the EXAMPLE sections of the two entries.

## Status

The Lean files themselves are kept in a private repository for now. The pull request to
`lefttosolve2/open-math-agents` has **not** been opened yet: pushes to any fork of that
repository from this account are rejected server-side (`remote: fatal error in
commit_refs_rules`, and HTTP 500/502 from the REST git endpoints), while pushes of the same
account to its own repositories succeed. That is being investigated separately.

## A note on what these statements are

Neither OEIS entry contains a single quantified conjecture. Both define a triangle of
coefficients and close with the caveat

> Some of our results are conjectures based on numerical evidence.

So the faithful translation is the triangle itself: the rows exactly as printed in the
entry's EXAMPLE and DATA sections. The registry already uses the same convention for the
sibling triangles A160464 (Eta) and A160487 (Lambda).
