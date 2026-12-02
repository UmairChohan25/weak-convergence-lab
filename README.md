# Weak Convergence Lab

A computational investigation of weak convergence, probability distributions, limit theorems, stochastic processes and their applications to stochastic optimization.

**Author:** Umair Riaz Chohan  
**University:** University of Turin, Italy  
**Program:** MSc in Stochastics and Data Science

## Research Overview

This repository investigates the mathematical foundations of distributional convergence through analytical methods, numerical simulations and reproducible computational experiments.

The project also provides a mathematical foundation for investigating the limitations of Brownian stochastic differential equation models for stochastic gradient descent in deep neural networks.

## Research Objectives

- Investigate classical and generalized limit theorems.
- Quantify distributional convergence.
- Compare theoretical and empirical convergence rates.
- Examine the influence of distributional properties.
- Investigate heavy-tailed and alpha-stable distributions.
- Compare Gaussian and non-Gaussian stochastic processes.
- Develop reproducible scientific computing experiments.

## Research Notebooks

| Experiment | Notebook | Status |
|---|---|---|
| 01 | [Classical Central Limit Theorem](notebooks/01_central_limit_theorem.ipynb) | Completed |
| 02 | [Generalized Central Limit Theorem](notebooks/02_generalized_central_limit_theorem.ipynb) | Completed |
| 03 | Modes of Convergence | Planned |
| 04 | Donsker's Invariance Principle | Planned |
| 05 | Probability Metrics | Planned |
| 06 | Edgeworth Expansions | Planned |

---

## Experiment 01: Classical Central Limit Theorem

The first experiment investigates normal approximation errors for Uniform, Exponential and Bernoulli distributions.

[View Research Notebook](notebooks/01_central_limit_theorem.ipynb)

### Research Methods

- Monte Carlo simulations
- Kolmogorov distance
- Berry-Esseen inequality
- Dvoretzky-Kiefer-Wolfowitz inequality
- Numerical CDF evaluation
- Convergence rate estimation
- Regression stability analysis

### Key Results

| Distribution | Estimated exponent | Theoretical exponent |
|---|---:|---:|
| Uniform | 1.000531 | 1.000000 |
| Exponential | 0.500039 | 0.500000 |
| Bernoulli | 0.498441 | 0.500000 |

The numerical results are consistent with established theoretical convergence rates.

The uniform distribution exhibits faster convergence due to the cancellation of the leading skewness correction, while exponential and Bernoulli distributions exhibit convergence consistent with the classical square-root rate.

### Theoretical Convergence Analysis

![Convergence Analysis](figures/clt_theoretical_convergence.png)

### Stability Analysis

![Exponent Stability](figures/clt_exponent_stability.png)

---

## Experiment 02: Generalized Central Limit Theorem

This experiment investigates heavy-tailed distributions, infinite variance, alpha-stable limiting laws and alternative normalization schemes.

[View Research Notebook](notebooks/02_generalized_central_limit_theorem.ipynb)

### Research Methods

- Heavy-tail probability analysis
- Tail exponent estimation
- Classical versus stable normalization
- Interquartile range analysis
- Empirical characteristic functions
- Analytical characteristic functions
- Modified Bessel functions
- Stable distribution convergence
- Brownian and Levy process simulations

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

The estimated convergence rates are consistent with the theoretical asymptotic predictions.

### Stable Distribution Constant

For the Student-t distribution with 1.5 degrees of freedom, the analytically calculated limiting characteristic function constant is:

**c = 1.89042507**

### Tail Probability Analysis

![Tail Comparison](figures/gclt_tail_comparison.png)

### Classical vs Stable Normalization

![Normalization Comparison](figures/gclt_normalization_comparison.png)

### Characteristic Function Convergence

![CF Convergence](figures/gclt_cf_convergence.png)

### Convergence Rate Stability

![CF Stability](figures/gclt_cf_exponent_stability.png)

### Brownian and Levy Motion

![Stochastic Processes](figures/gclt_brownian_levy_comparison.png)

---

## Connection with Master's Thesis

**Thesis: Limits of Brownian SDE Models for SGD in DNNs**

This repository supports the mathematical foundations of investigating stochastic gradient descent dynamics in deep neural networks.

The generalized central limit theorem and alpha-stable stochastic processes provide alternative mathematical frameworks when Gaussian noise assumptions are inappropriate.

However, establishing the suitability of these models for real neural networks requires empirical gradient noise measurements and further theoretical investigation.

## Mathematical Methods

- Probability theory
- Weak convergence
- Classical Central Limit Theorem
- Generalized Central Limit Theorem
- Kolmogorov distance
- Berry-Esseen inequality
- Dvoretzky-Kiefer-Wolfowitz inequality
- Edgeworth expansions
- Characteristic functions
- Alpha-stable distributions
- Brownian motion
- Levy processes
- Monte Carlo simulations
- Numerical analysis
- Log-log regression

## Technology Stack

- Python
- NumPy
- SciPy
- Pandas
- Matplotlib
- JupyterLab

## Repository Structure

    weak-convergence-lab/
    ├── notebooks/
    │   ├── 01_central_limit_theorem.ipynb
    │   └── 02_generalized_central_limit_theorem.ipynb
    ├── figures/
    ├── results/
    ├── requirements.txt
    ├── README.md
    ├── LICENSE
    └── .gitignore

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

## Reproducibility

- Fixed random seeds for Monte Carlo experiments.
- Documented mathematical assumptions.
- Analytical and numerical comparisons.
- Experimental results exported as CSV files.
- Scientific visualizations exported as PNG files.
- Python dependencies provided in requirements.txt.

## Research Roadmap

- [x] Classical Central Limit Theorem
- [x] Quantitative convergence analysis
- [x] Comparative probability distributions
- [x] Convergence exponent estimation
- [x] Generalized Central Limit Theorem
- [x] Heavy-tailed distributions
- [x] Alpha-stable normalization
- [x] Characteristic function analysis
- [x] Brownian and Levy process comparison
- [ ] Modes of convergence
- [ ] Donsker's invariance principle
- [ ] Probability metrics
- [ ] Higher-order Edgeworth expansions

## Limitations

- Numerical experiments do not constitute formal mathematical proofs.
- Monte Carlo simulations introduce estimation uncertainty.
- Numerical analysis is conducted over finite sample-size ranges.
- Characteristic function errors are evaluated over bounded frequency grids.
- No real neural network gradient noise is analyzed at this stage.

## Research Status

Ongoing independent computational investigation of established mathematical results in probability theory, stochastic processes and scientific computing.

## License

MIT License.