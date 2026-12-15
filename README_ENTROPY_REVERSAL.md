# One literal query to a Kolmogorov complexity threshold

**Draft v0.1 · December 15, 2026 · Open for mathematical review**

Can the halting problem be reduced to a gapped Kolmogorov randomness test by just copying, complementing and fixing bits? [Allender, Hirahara and Tirumala discuss this question on page 25](https://people.cs.rutgers.edu/~allender/papers/aht.pdf#page=25). These drafts propose an affirmative answer for **nonuniform** projections.

## Start here

1. **[One Query to the Kolmogorov Half Threshold](one_query_and_nonuniform_hardness.pdf)** · [LaTeX](one_query_and_nonuniform_hardness.tex). Theorem 1.1 gives the shared wiring. Sections 2–4 and Appendix A give the proof. Section 5 covers time-bounded input predicates. Theorem 6.1 and Section 6.1 explain the halting application. Sections 7–8 give separate circuit bounds.
2. **[Polynomial-Length Boolean Projections Can Reverse Kolmogorov Complexity Thresholds](polynomial_threshold_reversal.pdf)** · [LaTeX](polynomial_threshold_reversal.tex). This paper treats the original reversal question, gives more precise output lengths and proves the characterization by another route. Section 5 evaluates the entropy difference using a binomial identity. The two unpublished lower-bound notes in its bibliography are background only.

## Main claim

Fix plain or prefix-free Kolmogorov complexity $Q$ for an optimal machine. For a sequence of Boolean functions $D_n$ on $n$ bits, the following are equivalent.

- The lexicographically ordered truth table of $D_n$ has $Q$-complexity polynomial in $n$.
- For each length there is a projection $f_n$ of polynomial output length such that $D_n(x)=1$ exactly when $Q(f_n(x))>|f_n(x)|/2$.

A projection chooses each output bit from the constants, input bits and negated input bits. The threshold test returns the answer directly. The same wiring must work for every input of a given length. There is no algorithmic requirement on how that wiring is chosen.

For any fixed $0<\alpha<1$ the drafts give a margin greater than $m^\alpha$ on **both** sides of the threshold at a suitable polynomial output length $m$. With a fixed polynomial bound on truth-table descriptions, the input-dependent blocks may be shared across all eligible tables. Only constant prefix bits change.

Why halting? Its table on all inputs of length $n$ has a short description. Supply the exact count of halting inputs and simulate the computations in parallel until that many have halted. This uses noncomputable advice. It gives no uniform procedure for deciding halting.

## Context and scope

- [Power from Random Strings, Corollary 32](https://people.cs.rutgers.edu/~allender/papers/KT.pdf#page=17) gives a nonuniform truth-table reduction from halting to a related plain-complexity test. The focus here is the restriction to **one query formed solely of literals and constants**, with no postprocessing.
- The constructions adapt [Ragavan's one-bit answer recursion, Section 7.3](https://hexagonmath.org/pdf/2612.01006v2#page=73) and [Bogner and Verduyn Lunel's hidden answer construction, Section 3](https://hexagonmath.org/pdf/2612.01087v1#page=5).
- The output measure is unrestricted. Decidability of bounded $KT$ tests makes them valid source predicates. No claim is made about computing $KT$ with small circuits or about efficient generation of the wiring.
- Exponential circuit hardness of numerical Kolmogorov complexity already follows from earlier advice bounds. See [Buhrman et al., Lemma 2](https://arxiv.org/pdf/0912.3162#page=4) and [Loff, Section 1.2](https://ir.cwi.nl/pub/22337/22337B.pdf#page=32). The circuit sections examine matching size bounds and tolerance to errors.

## Review and reproducibility

The original question and research directions came from a human researcher. OpenAI Codex contributed substantially to the mathematical arguments, exposition, code and internal reviews. The drafts have not undergone external peer review. No priority claim is made.

Corrections and related-work pointers are welcome. Particularly useful checks concern the degree reduction for **every** fixed tuple of shifts, the distribution after averaging over the hidden position, the description length of a likely output, and the simultaneous choice of wiring across tables.

Both manuscripts can be compiled with Tectonic. Run the following commands from the repository root.

~~~sh
tectonic one_query_and_nonuniform_hardness.tex
tectonic polynomial_threshold_reversal.tex
~~~