
# Summary

The following topics are complete to different degrees...

## Information Theory

|  Topic                     | Reference         |  Notebook     |  links | comments |
|----------------------------|-------------------|---------------|--------|----------|
| KL divergence (D_KL)       | [1] Section 2.8  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/KL-divergence.ipynb) |  [API](https://sankhamukherjee.github.io/densityNN/lib.density.utils.html#lib.density.utils.divergences.D_KL) \| [lib](https://github.com/sankhaMukherjee/densityNN/blob/master/src/lib/density/utils/divergences.py)      |  |
| D_KL Optimize normal dist. |                  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/KL-divergence.ipynb) |  [API](https://sankhamukherjee.github.io/densityNN/lib.density.utils.html#lib.density.utils.divergences.D_KL) \| [lib](https://github.com/sankhaMukherjee/densityNN/blob/master/src/lib/density/utils/divergences.py)      | Optimize the mean and diagonal covariance matrix of a multivariate normal using the KL divergence |



## Samplings and Inference

|  Topic                     | Reference         |  Notebook     |  links | comments |
|----------------------------|-------------------|---------------|--------|----------|
| Rejection Sampling         | [1] Section 23.3  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/Sampling.ipynb) |        | convert to library |
| Importance Sampling        | [1] Section 23.4  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/Sampling.ipynb) |        | convert to library |
| MCMC (Metropolis-Hastings) | [1] Section 24.3  | [NBook](https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/Sampling.ipynb) |        | convert to library, study proposal distributions |


## References:

1. Murphy K. P., Machine Learning: a Probabilistic Perspective,  ISBN-13: 978-0262018029, ISBN-10: 0262018020 

[samp-NB]: https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/Sampling.ipynb

[KL-div-NB]: https://github.com/sankhaMukherjee/densityNN/blob/master/notebooks/KL-divergence.ipynb
[KL-div-API]: https://sankhamukherjee.github.io/densityNN/lib.density.utils.html#lib.density.utils.divergences.D_KL
[KL-div-lib]: https://github.com/sankhaMukherjee/densityNN/blob/master/src/lib/density/utils/divergences.py