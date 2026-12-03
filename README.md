# Weak Convergence Lab

A computational investigation of weak convergence, probability distributions, limit theorems, stochastic processes and their applications to stochastic optimization.

**Author:** Umair Riaz Chohan  
**University:** University of Turin, Italy  
**Program:** MSc in Stochastics and Data Science

## Research Overview

This repository investigates the mathematical foundations of distributional and functional convergence through analytical methods, numerical simulations and reproducible computational experiments.

The project provides mathematical foundations for investigating the limitations of Brownian stochastic differential equation models for stochastic gradient descent in deep neural networks.

## Research Objectives

- Investigate classical and generalized limit theorems.
- Quantify distributional and functional convergence.
- Compare theoretical and empirical convergence rates.
- Investigate heavy-tailed and alpha-stable distributions.
- Compare Gaussian and non-Gaussian stochastic processes.
- Examine relationships between different modes of convergence.
- Investigate probability metrics and statistical divergences.
- Develop reproducible scientific computing experiments.

## Research Notebooks

## Research Notebooks

| No. | Research Notebook | Status |
|---|---|---|
| 01 | [Classical Central Limit Theorem](notebooks/01_central_limit_theorem.ipynb) | Completed |
| 02 | [Generalized Central Limit Theorem](notebooks/02_generalized_central_limit_theorem.ipynb) | Completed |
| 03 | [Modes of Convergence](notebooks/03_modes_of_convergence.ipynb) | Completed |
| 04 | [Donsker's Invariance Principle](notebooks/04_donsker_invariance_principle.ipynb) | Completed |
| 05 | [Probability Metrics](notebooks/05_probability_metrics.ipynb) | Completed |
| 06 | [Edgeworth Expansions](notebooks/06_edgeworth_expansions.ipynb) | Completed |


---

## Experiment 01: Classical Central Limit Theorem

This experiment investigates normal approximation errors for Uniform, Exponential and Bernoulli distributions.

[View Research Notebook](notebooks/01_central_limit_theorem.ipynb)

### Mathematical Methods

- Classical Central Limit Theorem
- Monte Carlo simulations
- Kolmogorov distance
- Berry-Esseen inequality
- Dvoretzky-Kiefer-Wolfowitz inequality
- Numerical CDF evaluation
- Convergence rate estimation
- Regression stability analysis

### Key Numerical Results

| Distribution | Estimated exponent | Theoretical exponent |
|---|---:|---:|
| Uniform | 1.000531 | 1.000000 |
| Exponential | 0.500039 | 0.500000 |
| Bernoulli | 0.498441 | 0.500000 |

The numerical results are consistent with the theoretical convergence rates for the investigated distributions.

The continuous symmetric Uniform distribution exhibits faster convergence due to the cancellation of the leading skewness correction.

The Exponential and Bernoulli distributions exhibit convergence consistent with the classical square-root rate.

### Theoretical Convergence Analysis

![Convergence Analysis](figures/clt_theoretical_convergence.png)

### Convergence Exponent Stability

![Exponent Stability](figures/clt_exponent_stability.png)

### Research Relevance

This experiment establishes quantitative foundations for investigating Gaussian distributional approximations and the influence of distributional properties on convergence rates.

---

## Experiment 02: Generalized Central Limit Theorem

This experiment investigates heavy-tailed distributions, infinite variance, alpha-stable limiting laws and alternative normalization schemes.

[View Research Notebook](notebooks/02_generalized_central_limit_theorem.ipynb)

### Mathematical Methods

- Generalized Central Limit Theorem
- Heavy-tail probability analysis
- Tail exponent estimation
- Classical versus stable normalization
- Interquartile range analysis
- Empirical characteristic functions
- Analytical characteristic functions
- Modified Bessel functions
- Stable distribution convergence
- Brownian and Lévy process simulations

### Distributions Investigated

| Distribution | Finite Variance | Limiting Stability Parameter |
|---|---|---:|
| Gaussian | Yes | 2.0 |
| Student-t (df=3) | Yes | 2.0 |
| Student-t (df=1.5) | No | 1.5 |
| Cauchy | No | 1.0 |

### Normalization Analysis

| Distribution | Classical scaling exponent | Corrected scaling exponent |
|---|---:|---:|
| Gaussian | 0.008153 | 0.008153 |
| Student-t (df=3) | 0.022208 | 0.022208 |
| Student-t (df=1.5) | 0.199784 | 0.033117 |
| Cauchy | 0.497227 | -0.002773 |

The results demonstrate that classical square-root normalization is inappropriate for the selected infinite-variance distributions.

### Characteristic Function Convergence

| Distribution | Estimated exponent | Theoretical exponent |
|---|---:|---:|
| Student-t (df=3) | 0.495945 | 0.500000 |
| Student-t (df=1.5) | 0.341886 | 0.333333 |

The estimated convergence rates are consistent with the theoretical asymptotic predictions for the investigated characteristic function errors.

### Stable Distribution Constant

For the Student-t distribution with 1.5 degrees of freedom, the analytically calculated limiting characteristic function constant is:

**c = 1.89042507**

### Heavy-Tail Probability Analysis

![Tail Comparison](figures/gclt_tail_comparison.png)

### Classical versus Stable Normalization

![Normalization Comparison](figures/gclt_normalization_comparison.png)

### Characteristic Function Convergence

![CF Convergence](figures/gclt_cf_convergence.png)

### Additional Visualizations

- [Convergence Rate Stability](figures/gclt_cf_exponent_stability.png)
- [Brownian and Lévy Motion](figures/gclt_brownian_levy_comparison.png)

### Research Relevance

The generalized central limit theorem provides alternative mathematical frameworks for investigating stochastic systems when classical Gaussian assumptions are inappropriate.

---

## Experiment 03: Modes of Convergence

This experiment investigates the mathematical relationships between almost-sure convergence, convergence in probability, convergence in distribution and convergence in Lp.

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

### Key Mathematical Findings

- Almost-sure convergence implies convergence in probability.
- Convergence in probability implies convergence in distribution.
- Convergence in probability does not necessarily imply almost-sure convergence.
- Almost-sure convergence does not necessarily imply Lp convergence.
- Uniform integrability provides additional conditions for moment convergence.
- Dependence structures influence almost-sure convergence.

### Pathwise Convergence

![Almost Sure Convergence](figures/moc_almost_sure_convergence.png)

### Rare-Event Counterexample

![Rare Event Convergence](figures/moc_rare_event_convergence.png)

### Mathematical Convergence Matrix

![Convergence Matrix](figures/moc_convergence_matrix.png)

### Additional Visualizations

- [Typewriter Sequence](figures/moc_typewriter_sequence.png)
- [Uniform Integrability](figures/moc_uniform_integrability.png)
- [Borel-Cantelli Lemmas](figures/moc_borel_cantelli.png)

### Research Relevance

The experiment provides theoretical and computational foundations for evaluating strong, weak, distributional and pathwise convergence in stochastic modelling.

These distinctions are relevant to numerical stochastic differential equations and stochastic gradient descent approximations.

---

## Experiment 04: Donsker's Invariance Principle

This experiment investigates functional weak convergence of scaled random walks towards Brownian motion and explores alternative alpha-stable functional limits.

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
- Alpha-stable Lévy motion
- Extreme-value asymptotics
- Fréchet limiting distributions

### Joint Characteristic Function Results

| Distribution | Estimated exponent | Theoretical exponent |
|---|---:|---:|
| Rademacher | 1.011519 | 1.0 |
| Uniform | 1.010224 | 1.0 |
| Exponential | 0.507177 | 0.5 |

### Stable Maximum Increment Analysis

Results at random walk resolution n = 5000:

| Metric | Empirical | Theoretical limiting value |
|---|---:|---:|
| Median maximum increment | 0.699648 | 0.691921 |
| Probability of increment > 0.5 | 0.680333 | 0.676443 |

### Key Mathematical Findings

- Standardized independent finite-variance increments admit Brownian functional limits under the assumptions of Donsker's theorem.
- Covariance agreement alone does not establish joint distributional convergence.
- Fourth-moment bounds establish tightness for the selected finite-fourth-moment increment distributions.
- Continuous path functionals converge under the Continuous Mapping Theorem.
- Appropriately normalized stable increments retain non-negligible jumps.
- Stable maximum increments exhibit Fréchet-type limiting behaviour.

### Scaled Random Walks

![Random Walks](figures/donsker_scaled_random_walks.png)

### Joint Characteristic Function Convergence

![CF Convergence](figures/donsker_joint_cf_convergence.png)

### Brownian versus Stable Maximum Increments

![Maximum Increments](figures/donsker_maximum_increment_analysis.png)

### Additional Visualizations

- [Brownian Covariance Structure](figures/donsker_covariance_comparison.png)
- [Fourth-Moment Tightness Bounds](figures/donsker_fourth_moment_tightness.png)
- [Path Functional Distributions](figures/donsker_path_functionals.png)
- [Brownian versus Stable Functional Limits](figures/donsker_heavy_tailed_paths.png)
- [Fréchet Limiting Distribution](figures/donsker_frechet_convergence.png)

### Research Relevance

The experiment provides theoretical and computational foundations for investigating continuous-time approximations of discrete stochastic algorithms.

It distinguishes Gaussian functional limits from alpha-stable jump processes and supports future research into the limitations of Brownian-driven SDE models for stochastic gradient descent.

---

## Experiment 05: Probability Metrics and Distributional Convergence

This experiment investigates the mathematical properties of probability metrics, statistical divergences and their relationships with weak convergence and moment convergence.

[View Research Notebook](notebooks/05_probability_metrics.ipynb)

### Mathematical Methods

- Kolmogorov distance
- Wasserstein-1 and Wasserstein-2 distances
- Total variation distance
- Hellinger distance
- Kullback-Leibler divergence
- Jensen-Shannon divergence
- Maximum Mean Discrepancy (MMD)
- Gaussian RBF kernels
- Bounded Lipschitz distance
- Pinsker's inequality
- Optimal transport
- Numerical integration
- Monte Carlo estimation
- Weak convergence counterexamples
- Heavy-tailed distribution analysis

### Heavy-Tailed Distribution Results

Median empirical distances against a standard Gaussian reference at sample size n = 10000:

| Distribution | Kolmogorov | W1 | W2 | MMD Squared |
|---|---:|---:|---:|---:|
| Gaussian | 0.009050 | 0.014023 | 0.021766 | 0.001056 |
| Student-t (df=5) | 0.022150 | 0.089904 | 0.278960 | 0.001290 |
| Student-t (df=3) | 0.034450 | 0.188342 | 0.702488 | 0.002751 |
| Alpha-Stable (alpha=1.5) | 0.035800 | 0.366263 | 3.351009 | 0.002864 |
| Student-t (df=1.5) | 0.061400 | 0.741028 | 5.843021 | 0.009454 |
| Cauchy | 0.084850 | 3.545488 | 69.618436 | 0.014611 |

The distributions are matched according to their theoretical interquartile ranges.

Finite empirical Wasserstein distances do not establish finite population Wasserstein distances.

MMD estimation uses at most 1000 observations per sample with a Gaussian kernel bandwidth of 1.

### Key Mathematical Findings

- Weak convergence does not necessarily imply Wasserstein convergence.
- Wasserstein convergence does not necessarily imply total variation convergence.
- Total variation convergence does not necessarily imply Wasserstein convergence.
- Gaussian-kernel MMD provides distributional comparisons without finite moment requirements.
- Total variation, Hellinger and Jensen-Shannon convergence are mathematically equivalent.
- Similar bounded probability metric values do not guarantee similar tail or moment properties.

### Weak Convergence Without Wasserstein Convergence

![Escaping Probability Mass](figures/pm_weak_convergence_counterexample.png)

### Heavy-Tailed Probability Metric Comparison

![Probability Metric Comparison](figures/pm_heavy_tail_metric_comparison.png)

### Mathematical Implication Matrix

![Metric Implications](figures/pm_metric_implication_matrix.png)

### Additional Visualizations

- [Kolmogorov Distance](figures/pm_kolmogorov_distance.png)
- [Wasserstein Distances](figures/pm_wasserstein_sensitivity.png)
- [Total Variation and Hellinger](figures/pm_tv_hellinger_comparison.png)
- [KL and JS Divergences](figures/pm_information_divergences.png)
- [MMD Bandwidth Sensitivity](figures/pm_mmd_bandwidth_sensitivity.png)
- [MMD Estimation Uncertainty](figures/pm_mmd_estimation_uncertainty.png)
- [Converging Point Mass Counterexample](figures/pm_pointmass_counterexample.png)
- [Heavy-Tailed Probability Distributions](figures/pm_heavy_tailed_distributions.png)

### Research Relevance

This experiment develops theoretical and computational tools for validating probability distribution approximations.

The results demonstrate the limitations of individual probability metrics when comparing Gaussian and heavy-tailed stochastic noise.

These findings provide mathematical foundations for investigating stochastic gradient dynamics and candidate Brownian and Lévy-driven stochastic differential equation approximations.

---
## Experiment 06: Edgeworth Expansions and Higher-Order Gaussian Approximations

This experiment investigates higher-order Gaussian
approximations through cumulant analysis, Hermite
polynomials, characteristic functions and
Edgeworth expansions.

It examines approximation accuracy, convergence
rates, lattice effects, probability validity
and limitations under heavy-tailed distributions.

[View Research Notebook](notebooks/06_edgeworth_expansions.ipynb)

### Mathematical Methods

- Moment and cumulant generating functions
- Standardized cumulants
- Probabilists' Hermite polynomials
- Gaussian-weighted polynomial orthogonality
- First-order Edgeworth expansions
- Second-order Edgeworth expansions
- Exact reference cumulative distributions
- Log-log convergence regression
- Lattice distribution analysis
- Continuity correction
- Negative density mass analysis
- Characteristic function expansions
- Non-analytic heavy-tail corrections
- Monte Carlo uncertainty analysis

### Continuous Distribution Convergence Rates

| Distribution | Gaussian exponent | First-order exponent | Second-order exponent |
|---|---:|---:|---:|
| Uniform | 1.001886 | 1.001886 | 2.003421 |
| Exponential | 0.500136 | 1.029466 | 1.549937 |
| Gamma (shape=2) | 0.500069 | 1.020380 | 1.534834 |

### Second-Order Approximation Improvements

Results at sample size n = 1000:

| Distribution | Gaussian error | Second-order error | Error reduction |
|---|---:|---:|---:|
| Uniform | 0.000028 | 7.90e-09 | 99.971309% |
| Exponential | 0.004205 | 1.7744e-06 | 99.957807% |
| Gamma (shape=2) | 0.002974 | 6.208e-07 | 99.979122% |

### Heavy-Tailed Characteristic Function Results

| Distribution | Approximation | Estimated exponent | Theoretical exponent |
|---|---|---:|---:|
| Student-t (df=3) | Gaussian | 0.491060 | 0.5 |
| Student-t (df=5) | Gaussian | 0.948699 | 1.0 |
| Student-t (df=5) | Second-order Edgeworth | 1.444099 | 1.5 |

The heavy-tailed results measure characteristic
function discrepancies rather than CDF errors.

### Consolidated Numerical Results

| Metric | Result |
|---|---:|
| Total convergence regressions | 18 |
| Minimum R-squared | 0.999804 |
| Maximum absolute exponent error | 0.055901 |

These numerical results are consistent with
the theoretical asymptotic predictions over
the investigated sample-size ranges.

### Higher-Order Approximation Errors

![Edgeworth Approximation Errors](figures/ew_approximation_error_rates.png)

### Heavy-Tailed Approximation Analysis

![Heavy-Tailed CF Convergence](figures/ew_heavy_tail_cf_convergence.png)

### Theoretical versus Numerical Convergence

![Final Convergence Validation](figures/ew_final_convergence_validation.png)

### Additional Visualizations

- [Cumulant Comparison](figures/ew_cumulant_comparison.png)
- [Cumulant Scaling](figures/ew_cumulant_scaling.png)
- [Hermite Polynomials](figures/ew_hermite_polynomials.png)
- [Hermite Orthogonality](figures/ew_hermite_orthogonality.png)
- [CDF Approximations](figures/ew_cdf_approximations.png)
- [Exponent Stability](figures/ew_exponent_stability.png)
- [Lattice Error Comparison](figures/ew_lattice_error_comparison.png)
- [Lattice CDF Comparison](figures/ew_lattice_cdf_comparison.png)
- [Negative Density Regions](figures/ew_negative_density_regions.png)
- [Negative Density Mass](figures/ew_negative_mass_decay.png)
- [Heavy-Tail Moment Classification](figures/ew_heavy_tail_moment_classification.png)
- [Monte Carlo Uncertainty](figures/ew_heavy_tail_mc_uncertainty.png)

### Key Mathematical Findings

- Symmetry eliminates leading skewness corrections
  when the relevant moments exist.
- Higher-order Edgeworth corrections improve
  asymptotic approximation rates for the
  selected continuous distributions.
- Smooth approximations cannot overcome
  lattice discontinuities.
- Continuity corrections can improve lattice
  approximation rates but do not constitute
  complete higher-order lattice expansions.
- Truncated Edgeworth approximations may fail
  to define valid probability distributions.
- Finite variance does not guarantee the
  existence of higher-order cumulants.
- Higher-order corrections do not necessarily
  improve accuracy at every finite sample size.
- Monte Carlo estimation uncertainty can
  dominate theoretical approximation errors.

### Research Relevance

The experiment provides mathematical and
computational foundations for investigating
finite-sample deviations from Gaussianity.

It highlights the importance of moment
conditions, distributional regularity and
statistical estimation uncertainty when
assessing stochastic approximations.

These findings are relevant to the mathematical
investigation of Brownian and non-Gaussian
models for stochastic gradient dynamics.

However, the experiments concern controlled
probability distributions and do not directly
establish the validity of any neural network
gradient noise model.



---

## Connection with Master's Thesis

**Thesis: Limits of Brownian SDE Models for SGD in DNNs**

This repository supports the mathematical foundations of investigating stochastic gradient descent dynamics in deep neural networks.

The research explores several fundamental questions:

- Under what conditions do discrete stochastic processes admit Gaussian limits?
- How do heavy tails affect classical normalization?
- When does distributional convergence extend to functional convergence?
- How do moment assumptions influence stochastic approximations?
- Which probability metrics are appropriate for Gaussian and heavy-tailed comparisons?
- What additional conditions are required to justify continuous-time stochastic models?

The generalized central limit theorem and alpha-stable stochastic processes provide alternative mathematical frameworks when Gaussian noise assumptions are inappropriate.

However, establishing the suitability of these models for real neural networks requires empirical gradient noise measurements and further theoretical investigation.

This repository investigates controlled mathematical examples and does not claim to establish the validity of any particular SGD noise model.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Scientific programming |
| NumPy | Numerical computations |
| SciPy | Probability distributions and statistical methods |
| Pandas | Experimental data analysis |
| Matplotlib | Scientific visualizations |
| JupyterLab | Interactive computational notebooks |
| Git and GitHub | Version control and research documentation |

## Repository Structure

```text
weak-convergence-lab/
├── notebooks/
│   ├── 01_central_limit_theorem.ipynb
│   ├── 02_generalized_central_limit_theorem.ipynb
│   ├── 03_modes_of_convergence.ipynb
│   ├── 04_donsker_invariance_principle.ipynb
│   ├── 05_probability_metrics.ipynb
│   └── 06_edgeworth_expansions.ipynb
├── figures/
├── results/
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```


## Installation

Clone the repository and install the dependencies:

```bash
git clone https://github.com/UmairChohan25/weak-convergence-lab.git

cd weak-convergence-lab

python3 -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt

jupyter lab
```

Open the notebooks directory and execute the individual research notebooks.

## Reproducibility

The project incorporates:

- Fixed random seeds for Monte Carlo experiments.
- Documented mathematical assumptions.
- Analytical reference distributions.
- Theoretical convergence predictions.
- Numerical and analytical comparisons.
- Mathematical consistency checks.
- Memory-efficient computational experiments.
- Experimental results exported as CSV files.
- Scientific visualizations exported as PNG files.
- Python dependencies provided in requirements.txt.

## Research Roadmap

### Classical Limit Theorems

- [x] Classical Central Limit Theorem
- [x] Berry-Esseen inequality
- [x] Dvoretzky-Kiefer-Wolfowitz inequality
- [x] Quantitative convergence analysis
- [x] Convergence exponent estimation

### Generalized Limit Theorems

- [x] Generalized Central Limit Theorem
- [x] Heavy-tailed distributions
- [x] Alpha-stable distributions
- [x] Classical and stable normalization
- [x] Characteristic function convergence

### Modes of Convergence

- [x] Almost-sure convergence
- [x] Convergence in probability
- [x] Convergence in distribution
- [x] Lp convergence
- [x] Uniform integrability
- [x] Borel-Cantelli lemmas
- [x] Subsequence principle

### Functional Weak Convergence

- [x] Donsker's invariance principle
- [x] Finite-dimensional distributions
- [x] Joint characteristic functions
- [x] Numerical tightness analysis
- [x] Analytical fourth-moment tightness argument
- [x] Continuous Mapping Theorem
- [x] Brownian path functionals
- [x] Alpha-stable Lévy motion
- [x] Extreme-value asymptotics

### Probability Metrics

- [x] Kolmogorov distance
- [x] Wasserstein distances
- [x] Total variation distance
- [x] Hellinger distance
- [x] Information-theoretic divergences
- [x] Maximum Mean Discrepancy
- [x] Bounded Lipschitz distance
- [x] Weak convergence counterexamples
- [x] Heavy-tailed metric analysis
- [x] Mathematical implication matrix

### Higher-Order Approximations

- [x] Moments and cumulants
- [x] Cumulant scaling analysis
- [x] Hermite polynomials
- [x] Hermite orthogonality
- [x] First-order Edgeworth expansions
- [x] Second-order Edgeworth expansions
- [x] Exact reference distribution analysis
- [x] Approximation error analysis
- [x] Convergence exponent estimation
- [x] Regression stability analysis
- [x] Lattice distribution analysis
- [x] Continuity correction
- [x] Probability validity analysis
- [x] Heavy-tailed distribution limitations
- [x] Monte Carlo uncertainty analysis


## Limitations

- Numerical experiments do not independently constitute formal mathematical proofs.
- Monte Carlo simulations introduce estimation uncertainty.
- Numerical analysis is conducted over finite sample-size ranges.
- Characteristic function errors are evaluated over bounded frequency grids.
- The analytical tightness argument uses finite fourth moments.
- Stable functional experiments use controlled independent stable increments.
- MMD results depend on the selected kernel bandwidth.
- Empirical Wasserstein distances do not establish population moment existence.
- Most distributional comparisons are univariate.
- Actual neural network gradient noise is not analyzed in this repository.

## Selected Academic References

1. Billingsley, P. (1999). Convergence of Probability Measures. 2nd Edition, Wiley.

2. Durrett, R. (2019). Probability: Theory and Examples. 5th Edition, Cambridge University Press.

3. Whitt, W. (2002). Stochastic-Process Limits. Springer.

4. Resnick, S. I. (2007). Heavy-Tail Phenomena: Probabilistic and Statistical Modeling. Springer.

5. Applebaum, D. (2009). Lévy Processes and Stochastic Calculus. 2nd Edition, Cambridge University Press.

6. Villani, C. (2009). Optimal Transport: Old and New. Springer.

7. Gibbs, A. L., and Su, F. E. (2002). On Choosing and Bounding Probability Metrics. International Statistical Review, 70(3), 419-435.
   https://arxiv.org/abs/math/0209021

8. Gretton, A., et al. (2012). A Kernel Two-Sample Test. Journal of Machine Learning Research, 13, 723-773.
   https://www.jmlr.org/papers/v13/gretton12a.html

9. Samorodnitsky, G., and Taqqu, M. S. (1994). Stable Non-Gaussian Random Processes. Chapman & Hall.

10. SciPy Statistical Documentation.
    https://docs.scipy.org/doc/scipy/reference/stats.html

## Research Status

**Status: Completed (Version 1.0)**

Independent computational investigation of
established mathematical results in probability
theory, stochastic processes, asymptotic
analysis and scientific computing.

The repository contains six interconnected
research notebooks, numerical experiments,
mathematical derivations, scientific figures
and reproducible experimental results.

The project provides foundations for further
research in numerical stochastic differential
equations, stochastic optimization and
mathematical machine learning.

Future extensions will be developed in
separate research repositories.


## Author

**Umair Riaz Chohan**

MSc in Stochastics and Data Science  
University of Turin, Italy

Research interests:

- Probability theory
- Stochastic processes
- Stochastic differential equations
- Weak convergence
- Mathematical statistics
- Stochastic optimization
- Mathematical foundations of machine learning

[GitHub Profile](https://github.com/UmairChohan25)

## License

This project is distributed under the [MIT License](LICENSE).
