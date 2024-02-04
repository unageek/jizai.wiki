Polatory can perform kriging prediction using RBF interpolation, known as _dual kriging_. Dual kriging solves the same problem as kriging but in a far more efficient way, and both methods should produce the same results. Here is the correspondence between the terminologies of the both worlds:

| Kriging                                      | RBF interpolation                                               |
| -------------------------------------------- | --------------------------------------------------------------- |
| Prediction                                   | Interpolation (fitting + evaluation)                            |
| Covariance function                          | Positive definite basic function                                |
| Generalized covariance function of order _k_ | Conditionally positive definite basic function of order _k_ + 1 |
| Nugget effect model                          | Smoothing                                                       |
| Simple kriging                               | Interpolant with no polynomial                                  |
| Ordinary kriging                             | Interpolant with a polynomial of degree 0                       |
| Universal kriging                            | Interpolant with a polynomial of degree ≥ 1                     |
| Weights                                      | (Not computed)                                                  |
| Kriging variance                             | (Not computed)                                                  |

For the list of available (generalized) covariance functions, see [List of basic functions](List-of-basic-functions).
