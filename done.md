
# Summary

The following topics are complete to different degrees...

## Information Theory

|  Topic                     | Reference         |  Notebook     |  links | comments |
|----------------------------|-------------------|---------------|--------|----------|
| KL divergence (D_KL)       | [1] Section 2.8  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/KL-divergence.ipynb) |  [API](https://sankhamukherjee.github.io/densityNN/lib.density.utils.html#lib.density.utils.divergences.D_KL) \| [lib](https://github.com/sankhaMukherjee/densityNN/blob/master/src/lib/density/utils/divergences.py)      |  |
| D_KL Optimize normal dist. |                  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/KL-divergence.ipynb) |  [API](https://sankhamukherjee.github.io/densityNN/lib.density.utils.html#lib.density.utils.divergences.D_KL) \| [lib](https://github.com/sankhaMukherjee/densityNN/blob/master/src/lib/density/utils/divergences.py)      | Optimize the mean and diagonal covariance matrix of a multivariate normal using the KL divergence |


## Linear Regression

|  Topic                     | Reference         |  Notebook     |  links | comments |
|----------------------------|-------------------|---------------|--------|----------|
| Bayesian LR       | [1] Section 7.6  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/Bayesian%20Inference%20for%20linear%20regression.ipynb) |      | Complete the documentation and improve the Notebook, Generate an API |

## Gaussian Processes

|  Topic                     | Reference         |  Notebook     |  links | comments |
|----------------------------|-------------------|---------------|--------|----------|
| Gaussian Process - basics       | [1] Section 15.1 - 15.2.3  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/Gaussian%20Processes.ipynb) |      | Complete the documentation and improve the Notebook, Generate an API |
| Gaussian Process - Bayesian Optimization       | [2] Lecture 10  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/BayesianOptimization.ipynb) |      | Complete the documentation and improve the Notebook, Generate an API, Need to complete a new API |


## Samplings and Inference

|  Topic                     | Reference         |  Notebook     |  links | comments |
|----------------------------|-------------------|---------------|--------|----------|
| Rejection Sampling         | [1] Section 23.3  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/Sampling.ipynb) |  [API](https://sankhamukherjee.github.io/densityNN/lib.density.sampling.html#lib.density.sampling.RejectionSampling.RejectionSamplerUniform) \| [lib](https://github.com/sankhaMukherjee/densityNN/blob/776d8abf82f5839ac8afd2af93cc538a240183ab/src/lib/density/sampling/RejectionSampling.py#L3)   |   |
| Importance Sampling        | [1] Section 23.4  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/Sampling.ipynb) | [API](https://sankhamukherjee.github.io/densityNN/lib.density.integrate.html#lib-density-integrate-package) \| [lib](https://github.com/sankhaMukherjee/densityNN/blob/master/src/lib/density/integrate/importanceSampling.py)  |   |
| MCMC (Metropolis-Hastings) | [1] Section 24.3  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/Sampling.ipynb) |  [API](https://sankhamukherjee.github.io/densityNN/lib.density.sampling.html#lib.density.sampling.MCMC.MetropolisHastingsNormal) \| [lib](https://github.com/sankhaMukherjee/densityNN/blob/08ff5052998500ffd20d7c128c8b69016ed6aae7/src/lib/density/sampling/MCMC.py#L3)  | Study proposal distributions |




## References:

1. Murphy K. P., Machine Learning: a Probabilistic Perspective,  ISBN-13: 978-0262018029, ISBN-10: 0262018020 
2. Nando de Freitas, [Machine Learning 2013, Video Lectures](https://www.youtube.com/playlist?list=PLE6Wd9FR--EdyJ5lbFl8UuGjecvVw66F6)
