# OEIS A108866. Prime inputs and composite exclusions for Ordowski's numerator test

Thomas Ordowski conjectured in [OEIS A108866](https://oeis.org/A108866) that for $n > 3$, $\operatorname{num}(-2/n + \sum_{k=1}^n 2^k/k) \equiv 0 \pmod{n^2}$ holds if and only if $n$ is prime. This repository proves the prime implication for every prime $p > 3$ and excludes all $n > 3$ divisible by $2$ or $3$. The converse for composite $n$ coprime to $6$ remains open.

## Formalized declarations

| Kind | Declaration |
| --- | --- |
| Theorems | `OeisA108866.conjecture.variants.prime_direction`, `OeisA108866.odd_num_of_even`, `OeisA108866.conjecture.variants.even_exclusion`, `OeisA108866.three_not_dvd_num`, `OeisA108866.conjecture.variants.multiple_three_exclusion` |
| Definition | `OeisA108866.ratExpression` |

## Verification

Run `./verify.sh` at root (`v4.33.1`) or inside `palomar/` (`v4.35.0`) after `lake exe cache get`. Licensed under the Apache License, Version 2.0.
