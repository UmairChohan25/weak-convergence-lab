---

## Experiment 03: Modes of Convergence

This experiment investigates the mathematical
relationships between almost-sure convergence,
convergence in probability, convergence in distribution
and convergence in Lp.

[View Research Notebook](notebooks/03_modes_of_convergence.ipynb)

### Mathematical Methods

- Strong Law of Large Numbers
- Chebyshev's inequality
- Typewriter sequence
- Rare-event counterexamples
- Uniform integrability
- Vitali convergence theorem
- Rademacher random variables
- Borel-Cantelli lemmas
- Subsequence characterization
- Monte Carlo uncertainty analysis

### Key Numerical Results

| Metric | Result |
|---|---:|
| Estimated mean-square convergence exponent | 1.001271 |
| Theoretical exponent | 1.000000 |
| R-squared | 0.999990 |
| Typewriter structure checks passed | 60/60 |
| Original Bernoulli sequence observed events | 10 |
| Quadratic subsequence observed events | 2 |
| Exponential subsequence observed events | 1 |

### Pathwise Convergence

![Almost Sure Convergence](figures/moc_almost_sure_convergence.png)

### Typewriter Sequence

![Typewriter Sequence](figures/moc_typewriter_sequence.png)

### Rare-Event Counterexample

![Rare Event Convergence](figures/moc_rare_event_convergence.png)

### Uniform Integrability

![Uniform Integrability](figures/moc_uniform_integrability.png)

### Borel-Cantelli Lemmas

![Borel Cantelli](figures/moc_borel_cantelli.png)

### Mathematical Convergence Matrix

![Convergence Matrix](figures/moc_convergence_matrix.png)

### Research Relevance

The experiment provides theoretical and computational
foundations for evaluating strong, weak, distributional
and pathwise convergence in stochastic modelling.

These distinctions are relevant to numerical stochastic
differential equations and the assessment of stochastic
gradient descent approximations.

---