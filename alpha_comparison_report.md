# Alpha comparison (label-free selection)

Seed list: [42, 43, 44, 45, 46]; primary seed 42; clients 5. Selection used only client sizes and covariate (type / amount) divergence. Fraud columns are descriptive only.

## Selection rule (fixed before running)
- every client between 5% and 50% of the training rows
- client-size CV <= 0.75
- mean client-vs-global JS divergence >= 0.01 (type) and >= 0.01 (amount bins)
- must hold on the primary seed and on >= 60% of comparison seeds; smallest qualifying alpha wins

**Recommended alpha: 0.1** (all_criteria_met): smallest alpha meeting the size-sufficiency and measured-heterogeneity criteria on the primary seed and on >= 60% of the comparison seeds.

## Per-alpha summary (mean over comparison seeds unless stated)

| alpha | primary-seed size OK | primary-seed heterogeneity OK | seed pass-rate | mean size CV | smallest client share (worst seed) | mean type JS | mean amount JS | qualifies |
|---|---|---|---|---|---|---|---|---|
| 0.1 | True | True | 1.00 | 0.303 | 0.084 | 0.0917 | 0.2488 | True |
| 0.3 | True | True | 1.00 | 0.228 | 0.090 | 0.0353 | 0.1317 | True |
| 0.5 | True | True | 1.00 | 0.212 | 0.103 | 0.0267 | 0.1016 | True |
| 1 | True | True | 1.00 | 0.172 | 0.102 | 0.0198 | 0.0596 | True |

## Natural fraud distribution on the primary seed (DESCRIPTIVE ONLY; not used for selection)

| alpha | min fraud count | max fraud count | min prevalence | max prevalence |
|---|---|---|---|---|
| 0.1 | 359 | 1028 | 0.0513% | 0.1048% |
| 0.3 | 298 | 1094 | 0.0618% | 0.0970% |
| 0.5 | 368 | 1216 | 0.0536% | 0.1138% |
| 1 | 570 | 874 | 0.0584% | 0.1075% |

## Expected effect of alpha

- alpha = 0.1: very small alpha: each stratum is sent almost entirely to one or two banks; extreme covariate heterogeneity, high risk of very small or very large clients
- alpha = 0.3: small alpha: strong concentration of strata in a few banks; clearly non-IID, usually still usable sizes
- alpha = 0.5: moderate alpha: noticeable skew but most banks receive a share of most strata
- alpha = 1: alpha = 1: uniformly random simplex proportions; mild heterogeneity, close to IID for large strata

Dirichlet(alpha) concentrates probability mass on few clients when alpha is small and spreads it evenly when alpha is large; the realised effect on this dataset is the measured table above.
