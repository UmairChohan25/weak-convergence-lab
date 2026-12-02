# Weak Convergence Lab

A computational investigation of weak convergence,
probability distributions, limit theorems and
stochastic processes.

**Author:** Umair Riaz Chohan  
**University:** University of Turin  
**Program:** MSc in Stochastics and Data Science

## Research Objectives

- Investigate classical and generalized limit theorems.
- Quantify distributional convergence.
- Compare theoretical and empirical convergence rates.
- Examine the influence of distributional properties.
- Develop reproducible scientific computing experiments.

## Experiment 01: Central Limit Theorem

The first experiment investigates normal approximation
errors for Uniform, Exponential and Bernoulli distributions.

[View Research Notebook](notebooks/01_central_limit_theorem.ipynb)

### Key Results

| Distribution | Estimated exponent | Theoretical exponent |
|---|---:|---:|
| Uniform | 1.000531 | 1.0 |
| Exponential | 0.500039 | 0.5 |
| Bernoulli | 0.498441 | 0.5 |

The numerical results are consistent with established
theoretical convergence rates.

### Theoretical Convergence Analysis

![Convergence Analysis](figures/clt_theoretical_convergence.png)

### Stability Analysis

![Exponent Stability](figures/clt_exponent_stability.png)

## Mathematical Methods

- Central Limit Theorem
- Kolmogorov distance
- Berry-Esseen inequality
- Dvoretzky-Kiefer-Wolfowitz inequality
- Monte Carlo simulations
- Edgeworth expansions
- Numerical CDF evaluation
- Log-log regression

## Technology Stack

Python, NumPy, SciPy, Pandas, Matplotlib, JupyterLab.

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

## Research Roadmap

- [x] Classical Central Limit Theorem
- [x] Quantitative convergence analysis
- [x] Comparative probability distributions
- [x] Convergence exponent estimation
- [ ] Generalized Central Limit Theorem
- [ ] Heavy-tailed distributions
- [ ] Modes of convergence
- [ ] Donsker's invariance principle
- [ ] Probability metrics

## Research Status

Independent academic learning and computational research project.

## License

MIT License.