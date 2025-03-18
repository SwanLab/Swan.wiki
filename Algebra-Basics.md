This page contains a basic information about mathematical operators and algebric operations that can be perfomed in Swan.

In what follows $a, b, c: \Omega \subset \mathbb{R}^d \to \mathbb{R}$ denote scalar functions,  $f, g, h: \Omega \subset \mathbb{R}^d \to \mathbb{R}^n$ denote vector functions, and  $A, B, C: \Omega \subset \mathbb{R}^d \to \mathbb{R}^{n \times n}$ denote tensors.

## Differential Operators
Differential operators are currently defined for Lagrangian Functions.
| Operation                         | Expression               |  Swan                                  | Notes          |
|-----------------------------------|--------------------------|----------------------------------------|----------------|
| Partial Derivative                | `∂u / ∂xᵢ`               | `Partial(u, i)`                        |                |
| Gradient                          | `∇u`                     |`Grad(u)`                               |                |
| Symmetric Gradient                | `∇ˢu = (∇u + (∇u)ᵀ) / 2` |`SymGrad(u)`                            |                |
| Divergence                        | `div(u)`                 | `Divergence(u)`                        |                |
| Laplacian                         | `Δu`                     | `u.computeLaplacianFun(xV)`            |  `xV are the Gauss points` |            |
| Curl                              | `curl u`                 | `u.computeCurl()`                      |  `Only for 2D?`|
| Deviatoric                        | `      `                 | `Deviatoric(A)`                        |                |
| Volumetric Strain                 | `      `                 | `VolumetricStrain(u)`                  |                |
| Deviatoric Strain                 | `      `                 | `DeviatoricStrain(u)`                  |                |
| Deviatoric Elastic Energy Density | `      `                 | `DeviatoricElasticEnergyDensity(u,mu)` |                |
| Volumetric Elastic Energy Density | `      `                 | `VolumetricElasticEnergyDensity(u,mu)` |                |

## Algebric Operations
In this section we describe operations can be defined for `DomainFunctions` or `LagrangianFunction`.
| Operation             | Formula                                                                                              | Inputs                           | Output                          | Swan         |
|-----------------------|------------------------------------------------------------------------------------------------------|----------------------------------|---------------------------------|-----------------------|
| Scalar - Scalar       | `c(x) = a(x) b(x)`                                                                                  | Scalar Functions                 | Scalar Function                 | `a.*b` or `DP(f, g)`    |
| Scalar - Vector       | `g_i(x) = a(x) f_i(x)`                                                                               | Scalar Function + Vector Function | Vector Function                 |              |
| Vector - Vector (Dot Product) | `f ⋅ g = ∑_{i=1}^{d} f_i g_i`                                                                      | Vector Functions                 | Scalar Function                 | `DP(f, g)`             |
| Vector - Vector (Outer Product) | `[f ⊗ g]_{ij} = f_i g_j`                                                                          | Vector Functions                 | Second Order Tensor Function    | -                     |
| Tensor - Tensor (Double Dot Product) |                                                             | Tensor Functions                 | Tensor Function with Double Contraction                | `DDP(A, B)`            |

## Norms and Inner Products
| Operation          | Definition                                      |Swan                               |
|--------------------|-------------------------------------------------|-----------------------------------|
| L2 Inner Product   | `⟨f, g⟩ = ∫ f ⋅ g`                               | `ScalarProduct(f,g,'L2')`         |
| L2 Norm           | `‖f‖ = sqrt(⟨a, a⟩)`                             |  `Norm(f,'L2')`                    |
| H1 Inner Product  | `⟨f, g⟩ = ∫f ⋅ g + ε∇f ⋅ ∇g`                      | `ScalarProduct(f,g,'H1',epsilon)`  |
| H1 Norm           | `‖f‖ = sqrt(⟨f, f⟩)`                             |  `Norm(f,'H1', epsilon)`|


## Integral Operations
| Function | Definition               |  Swan          | Notes          |
|----------|--------------------------|----------------|--------------- |
| Mean     | `(1 / \|Ω\|)∫_Ω f(x) dx` | `Mean(f,quad)` | `f` is a Lagrangian or Domain Function defined over a mesh, representing the domain `Ω`. The operator computes the numerical integral of `f` over the mesh using quadrature with a specified order, denoted as quad.|

## Nonlinear Functions
| Function                          |  Expression                                 | Swan           |
|-----------------------------------|---------------------------------------------|----------------|
| Logarithm                         |  `log(u)`                                   |  `u.log()`      |
| Exponential                       |  `exp(u)`                                   |  `u.exp()`     |
| Square Root                       |  `x^(1/2)`                                   |  `u.sqrt()`      |
| Heaviside                         |  `H(x) = 0, if x < 0, H(x) = 1, if x >= 0`  |  `Heaviside(x)`|
