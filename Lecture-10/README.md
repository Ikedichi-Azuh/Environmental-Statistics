# Environmental Statistics
## Lecture 10: Recapitulation II
This lecture revisits the main ideas from Lectures 6–9. The emphasis is on connecting simulation-based diagnostics, bootstrap, spatial and temporal autocorrelation, generalized least squares (GLS), and generalized additive models (GAMs). The aim is not to introduce new methods, but to understand when the methods from the previous lectures are useful
and how they relate to one another.

### Learning Objectives
By the end of this lecture, you should be able to:
1. Read the four panels of `plot(model)` and recognise a good fit and a problem in each.
2. Distinguish an outlier, a high-leverage point and an influential point, and use Cook's distance to find the influential ones.
3. Explain how simulating new responses from a fitted model gives scaled residuals, and why these residuals are Uniform(0, 1) when the model is adequate.
4. Use the DHARMa package to check a model, and tell a good fit from a problem in its plots.
5. Recognise when missing data require imputation rather than complete-case analysis, and distinguish MCAR, MAR and MNAR.
6. Distinguish single imputation from multiple (chained) imputation, and explain why only the second gives honest standard errors.
7. Recognise that spatial autocorrelation is assessed in the residuals of a fitted model.
8. Understand the purpose of variograms and correlograms.
9. Understand how GLS accounts for spatial autocorrelation through the covariance matrix $\Sigma = \sigma^2 C$, and compute $\Sigma$ by hand for a small example.
10. Understand how omitted predictors and spatial processes such as dispersal can generate spatial autocorrelation.
11. Understand why a more flexible mean structure (a GAM) can reduce residual autocorrelation, and why `gamm()` is needed to model correlated errors.
12. Recognise the ACF as a one-dimensional correlogram for temporal data.
13. Distinguish between `s()`, `te()` and `ti()` when specifying interactions in GAMs.
14. Understand when bootstrap methods are useful for estimating uncertainty, and what the bootstrap cannot do.

---

## Material availability

**Materials not yet available.**

Materials will be released on **22 December 2026** from **09:00** (Berlin time).

