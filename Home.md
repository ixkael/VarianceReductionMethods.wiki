# Introduction / motivation
We are interested in 
<img src="https://latex.codecogs.com/gif.latex?p(C|\mathrm{sims})"/> for a set of simulations. 

This is classically split into <img src="https://latex.codecogs.com/gif.latex?p(C|\mathrm{sims})="/><img src="https://latex.codecogs.com/gif.latex?\int"/><img src="https://latex.codecogs.com/gif.latex?\mathrm{d}\hat{C}p(C|\hat{C})p(\hat{C}|\mathrm{sims})"/>. For a particular covariance estimator (i.e. the classic sample covariance for uncorrelated simulations) the second term is a delta function, the integral disappears, and <img src="https://latex.codecogs.com/gif.latex?p(C|\hat{C})"/> is a Wishard distribution. 

Here are some interesting new avenues we identified (typically dropping the classic estimator):
- sub-sampling/dividing individual simulations (similar to jackknifing)
- correlating sets of N-body simulations (similar to paired-fixed or generalized)
- correlating N-body sims with auxiliary simulations

# Litterature review and questions
## Getting the covariance or precision matrix from uncorrelated simulations:
- Modeling covariance elements with closed functions (Pearson and Samushia 2016) and fitting the parameters
Standard shrinkage estimateors (Pope & Szapudi 2008, Simpson et al 2016)
Tappering (Paz & Sanchez 2016)
- NERCOME non-linear shrinkage estimator, splitting and averaging sample covariances (Joachimi 2017) --**Derive it from first principles?**
- Bayesian linear shrinkage and new likelihood with marginalized covariance, standard sample covariance, theory prior with single parameter (Hall and Taylor 2018, Sellentin & Heavens 2016)
-- **Numerical marginalization?  Analytic approx? Scale dep prior?**
- Precision matrix expansion from C = A + B with A well understood theoretically
-- **What is the distribution of the PME estimate?**
-- Jackknifing / using sub-boxes in one or multiple simulations 
-- Exploiting sparsity of precision matrix: Padmanabhan et al https://arxiv.org/pdf/1512.01241.pdf
-- Modeling non-Gaussian short scale physics and fitting for it with simulations or jackknife: O'Connel and Eisenstein (https://arxiv.org/pdf/1808.05978.pdf) https://arxiv.org/abs/1510.01740 

## Parameter / data compression

- MOPED. -- **Effect of erroneous covariance on compression and parameters (bias and variance)?**

## Correlated simulations?

## Other random questions
- Good metrics to look at covariances? Cosmological parameters not always ideal. 
- Are cosmic shear covariances solved? Do we care about other probes or multiple probes?
- Understand response approach further: 1705.0192. What assumptions of 1807.04266 should be relaxed? Is the shot noise/Gaussian term accurate? Beyong LCDM models? 
