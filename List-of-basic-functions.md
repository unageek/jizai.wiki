In the following definitions, all scaling parameters are fixed to 1.


## [Polyharmonic splines](https://en.wikipedia.org/wiki/Polyharmonic_spline)

### `biharmonic2d`

The basic function for biharmonic spline interpolation of 2D data. It can also be used for interpolation of any dimensional data.

$$
ϕ_\mathtt{bh2}(r) = \begin{cases}
  0 & \text{if }r = 0, \\
  r^2 \ln r & \text{otherwise}.
 \end{cases}
$$

$ϕ_\mathtt{bh2}(‖⋅‖)$ is conditionally positive definite of order 2 on every $ℝ^d$. Thus, the interpolant requires the polynomial part of degree ≥ 1.

### `biharmonic3d`

The basic function for biharmonic spline interpolation of 3D data. It can also be used for interpolation of any dimensional data.

$$
ϕ_\mathtt{bh3}(r) = -r.
$$

$ϕ_\mathtt{bh3}(‖⋅‖)$ is conditionally positive definite of order 1 on every $ℝ^d$. Thus, the interpolant requires the polynomial part of degree ≥ 0.

### `triharmonic2d`

The basic function for triharmonic spline interpolation of 2D data. It can also be used for interpolation of any dimensional data.

$$
ϕ_\mathtt{th2}(r) = \begin{cases}
  0 & \text{if }r = 0, \\
  -r^4 \ln r & \text{otherwise}.
 \end{cases}
$$

$ϕ_\mathtt{th2}(‖⋅‖)$ is conditionally positive definite of order 3 on every $ℝ^d$. Thus, the interpolant requires the polynomial part of degree ≥ 2.

### `triharmonic3d`

The basic function for triharmonic spline interpolation of 3D data. It can also be used for interpolation of any dimensional data.

$$
ϕ_\mathtt{th3}(r) = r^3.
$$

$ϕ_\mathtt{th3}(‖⋅‖)$ is conditionally positive definite of order 2 on every $ℝ^d$. Thus, the interpolant requires the polynomial part of degree ≥ 1.


## Generalized multiquadrics

### `inverse_multiquadric1`

$$
ϕ_\mathtt{imq1}(r) = (r^2 + c^2)^{-1/2}.
$$

$ϕ_\mathtt{imq1}(‖⋅‖)$ is positive definite on every $ℝ^d$.

### `multiquadric1`

$$
ϕ_\mathtt{mq1}(r) = -(r^2 + c^2)^{1/2}.
$$

$ϕ_\mathtt{mq1}(‖⋅‖)$ is conditionally positive definite of order 1 on every $ℝ^d$. Thus, the interpolant requires the polynomial part of degree ≥ 0.

### `multiquadric3`

$$
ϕ_\mathtt{mq3}(r) = (r^2 + c^2)^{3/2}.
$$

$ϕ_\mathtt{mq3}(‖⋅‖)$ is conditionally positive definite of order 2 on every $ℝ^d$. Thus, the interpolant requires the polynomial part of degree ≥ 1.


## Covariance functions

### `cov_cubic`

$$
C_\mathtt{cub}(r) = \begin{cases}
  1 - 7 r^2 + \frac{35}{4} r^3 - \frac{7}{2} r^5 + \frac{3}{4} r^7 & \text{if }r ≤ 1, \\
  0 & \text{otherwise}.
 \end{cases}
$$

$C_\mathtt{cub}(‖⋅‖)$ is positive definite on $ℝ^d$ up to $d = 3$.

### `cov_exponential`

The exponential model.

$$
C_\mathtt{exp}(r) = \exp(-3r).
$$

$C_\mathtt{exp}(‖⋅‖)$ is positive definite on every $ℝ^d$.

### `cov_gaussian`

The Gaussian model.

$$
C_\mathtt{gau}(r) = \exp(-3r^2).
$$

$C_\mathtt{gau}(‖⋅‖)$ is positive definite on every $ℝ^d$.

### `cov_generalized_cauchy{3,5,7,9}`

The generalized Cauchy model of order $α = 3, 5, 7, 9$.

$$
C_\mathtt{gcα}(r) = (1 + a r^2)^{-α/2}.
$$

The parameter $a$ is chosen so that $C_\mathtt{gcα}(1) ≈ 0.0442$.

$C_\mathtt{gcα}(‖⋅‖)$ is positive definite on every $ℝ^d$.

### `cov_spherical`

$$
C_\mathtt{sph}(r) = \begin{cases}
  1 - \frac{3}{2} r + \frac{1}{2} r^3 & \text{if }r ≤ 1, \\
  0 & \text{otherwise}.
 \end{cases}
$$

$C_\mathtt{sph}(‖⋅‖)$ is positive definite on $ℝ^d$ up to $d = 3$.

### `cov_spheroidal{3,5,7,9}`

The spheroidal model of order $α = 3, 5, 7, 9$.

$$
C_\mathtt{spα}(r) = \begin{cases}
  1 - a r & \text{if }r ≤ r_0, \\
  b (1 + c r^2)^{-α/2} & \text{otherwise}.
 \end{cases}
$$

The parameters $r_0$, $a$, $b$ and $c$ are chosen so that the function is smooth and $C_\mathtt{spα}(1) ≈ 0.0373$.

$C_\mathtt{spα}(‖⋅‖)$ is positive definite on $ℝ^d$ up to $d = 6$, at least (checked numerically).

The spheroidal model is a piecewise function consists of the linear and the Cauchy models. It resembles to the spherical model while has smoother shape ( $C_\mathtt{spα}(r)$ is of class $C^2$ on $(0, ∞)$ ). However, it does not have a geometrical interpretation as the spherical model does. See [this article](https://www.seequent.com/the-spheroidal-family-of-variograms-explained/) for details.


## The nugget effect model

The nugget effect model is not implemented as an RBF. Instead, you can combine it with any other RBFs by calling the function `model::set_nugget`. The nugget effect model is included in fitting but excluded from evaluation to keep the interpolant continuous.

$$
C_\mathtt{nug}(r) = \begin{cases}
  1 & \text{if }r = 0, \\
  0 & \text{otherwise}.
 \end{cases}
$$

$C_\mathtt{nug}(‖⋅‖)$ is positive definite on every $ℝ^d$.
