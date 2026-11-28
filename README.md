# Eventual orders of modular Hadamard matrices at composite moduli

This work is preserved in the [supporting research archive](https://github.com/4ndrxxs/formal-combinatorics/blob/main/archive/README.md#further-modular-hadamard-results). The related active repository addresses [Kuperberg’s Conjecture 5.1](https://github.com/4ndrxxs/kuperberg-modular-hadamard).

For a positive odd composite modulus m, which sufficiently large individual orders n admit a sign matrix H with HHᵀ congruent to nI modulo m?

## Partial result

For m with at most two distinct prime divisors, including arbitrary prime powers, the criterion is that n be a sum of gcd(n,4) squares modulo m. For any odd m it holds when one of n, n−1 and n−2 is coprime to m. At three prime divisors every sufficiently large multiple of 16 is supported, with stronger divisibility results under additional prime conditions. The unrestricted pointwise classification for three or more prime divisors remains open in this project.

## Proof

The main Lean files are listed in reading order.

- [Statements.TwoPrimePowerSpectrumStatement](Statements/TwoPrimePowerSpectrumStatement.lean)
- [Quantum.Hadamard.CompositeSquareNorms](Quantum/Hadamard/CompositeSquareNorms.lean)
- [Quantum.Hadamard.ThreeCenterConductor](Quantum/Hadamard/ThreeCenterConductor.lean)
- [Quantum.Hadamard.ArithmeticSingularTripleOrders](Quantum/Hadamard/ArithmeticSingularTripleOrders.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://doi.org/10.1016/j.disc.2005.02.021)
- [Reference 2](https://doi.org/10.5281/zenodo.24421216)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
