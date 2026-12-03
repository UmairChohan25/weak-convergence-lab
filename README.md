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
| 03 | [Modes of Convergence](notebooks/03_modes_of_convergence.ipynb) | Completed |
---

## Experiment 04: Donsker's Invariance Principle

This experiment investigates functional weak
convergence of scaled random walks towards
Brownian motion and explores alternative
alpha-stable functional limits.

[View Research Notebook](notebooks/04_donsker_invariance_principle.ipynb)

### Mathematical Methods

- Functional Central Limit Theorem
- Finite-dimensional distributions
- Brownian covariance structure
- Joint characteristic functions
- Fourth-moment tightness criterion
- Modulus of continuity
- Continuous Mapping Theorem
- Brownian reflection principle
- Skorokhod topology
- Alpha-stable Levy motion
- Extreme-value asymptotics
- Frechet limiting distributions

### Joint Characteristic Function Results

| Distribution | Estimated exponent | Theoretical exponent |
|---|---:|---:|
| Rademacher | 1.011519 | 1.0 |
| Uniform | 1.010224 | 1.0 |
| Exponential | 0.507177 | 0.5 |

### Stable Maximum Increment Analysis

| Metric | Empirical | Theoretical |
|---|---:|---:|
| Median maximum increment | 0.699648 | 0.691921 |
| Probability of increment > 0.5 | 0.680333 | 0.676443 |

### Scaled Random Walks

![Random Walks](figures/donsker_scaled_random_walks.png)

### Covariance Structure

![Covariance](figures/donsker_covariance_comparison.png)

### Joint Characteristic Functions

![CF Convergence](figures/donsker_joint_cf_convergence.png)

### Analytical Tightness

![Fourth Moment Bounds](figures/donsker_fourth_moment_tightness.png)

### Path Functional Distributions

![Path Functionals](figures/donsker_path_functionals.png)

### Brownian versus Stable Functional Limits

![Functional Limits](figures/donsker_heavy_tailed_paths.png)

### Maximum Increment Analysis

![Maximum Increments](figures/donsker_maximum_increment_analysis.png)

### Frechet Limiting Distribution

![Frechet Limit](figures/donsker_frechet_convergence.png)

### Research Relevance

The experiment provides theoretical and computational
foundations for investigating continuous-time
approximations of discrete stochastic algorithms.

It distinguishes Gaussian functional limits from
alpha-stable jump processes and supports future
research into the limitations of Brownian-driven
SDE models for stochastic gradient descent.

---
| 04 | [Donsker's Invariance Principle](notebooks/04_donsker_invariance_principle.ipynb) | Completed |