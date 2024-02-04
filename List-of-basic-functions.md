In the following definitions, all scaling parameters are fixed to 1.


## Splines

### `biharmonic2d`

The basis function for biharmonic spline interpolation of 2D data. It can also be used for generic interpolation of any dimensional data.

$$
ϕ_\text{bh2}(r) = \begin{cases}
  0 & \text{if }r = 0, \\
  r^2 \ln r & \text{otherwise}.
 \end{cases}
$$

$ϕ_\text{bh2}(‖⋅‖)$ is conditionally positive definite of order 2 on every $ℝ^d$. Thus, the interpolant requires the polynomial part of degree ≥ 1.

### `biharmonic3d`

The basis function for biharmonic spline interpolation of 3D data. It can also be used for generic interpolation of any dimensional data.

$$
ϕ_\text{bh3}(r) = -r.
$$

$ϕ_\text{bh3}(‖⋅‖)$ is conditionally positive definite of order 1 on every $ℝ^d$. Thus, the interpolant requires the polynomial part of degree ≥ 0.

### `multiquadric1`

$$
ϕ_\text{mq1}(r) = -\sqrt{r^2 + c^2}.
$$

$ϕ_\text{mq1}(‖⋅‖)$ is conditionally positive definite of order 1 on every $ℝ^d$. Thus, the interpolant requires the polynomial part of degree ≥ 0.


## Covariance functions

### `cov_exponential`

The exponential model.

$$
C_\text{exp}(r) = \exp(-r).
$$

$C_\text{exp}(‖⋅‖)$ is positive definite on every $ℝ^d$.

### `cov_spheroidal3`

The spheroidal model of order 3.

$$
C_\text{sp3}(r) = \begin{cases}
  1 - ar & \text{if }r ≤ r_0, \\
  b (1 + c r^2)^{-3/2} & \text{otherwise}.
 \end{cases}
$$

Parameters $r_0$, $a$, $b$ and $c$ are chosen so that the function will be smooth and $C_\text{sp3}(1) ≈ 0.037$.

$C_\text{sp3}(‖⋅‖)$ is positive definite on $ℝ^d$ up to $d = 3$, at least (checked numerically).

The spheroidal model is a piecewise function consists of the linear and the Cauchy models. It resembles to the spherical model while has smoother shape ( $C_\text{sp*}(r)$ is of class $C^2$ on $(0, ∞)$ ). However, it does not have a geometrical interpretation as the spherical model. See [this article](https://www.seequent.com/the-spheroidal-family-of-variograms-explained/) for details.

### `cov_spheroidal5`

The spheroidal model of order 5.

$$
C_\text{sp5}(r) = \begin{cases}
  1 - ar & \text{if }r ≤ r_0, \\
  b (1 + c r^2)^{-5/2} & \text{otherwise}.
 \end{cases}
$$

$C_\text{sp5}(‖⋅‖)$ is positive definite on $ℝ^d$ up to $d = 3$, at least (checked numerically).

### `cov_spheroidal7`

The spheroidal model of order 7.

$$
C_\text{sp7}(r) = \begin{cases}
  1 - ar & \text{if }r ≤ r_0, \\
  b (1 + c r^2)^{-7/2} & \text{otherwise}.
 \end{cases}
$$

$C_\text{sp7}(‖⋅‖)$ is positive definite on $ℝ^d$ up to $d = 3$, at least (checked numerically).

### `cov_spheroidal9`

The spheroidal model of order 9.

$$
C_\text{sp9}(r) = \begin{cases}
  1 - ar & \text{if }r ≤ r_0, \\
  b (1 + c r^2)^{-9/2} & \text{otherwise}.
 \end{cases}
$$

$C_\text{sp9}(‖⋅‖)$ is positive definite on $ℝ^d$ up to $d = 3$, at least (checked numerically).


## The nugget effect model

The nugget effect model is not implemented as an RBF. Instead, you can combine it with any other RBFs by calling the function `model::set_nugget`. The nugget effect model is included in fitting but excluded from evaluation to keep the interpolant continuous.

$$
C_\text{nug}(r) = \begin{cases}
  1 & \text{if }r = 0, \\
  0 & \text{otherwise}.
 \end{cases}
$$

$C_\text{nug}(‖⋅‖)$ is positive definite on every $ℝ^d$.
