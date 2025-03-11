This page contains a basic information about mathematical operators and algebric operations that can be perfomed in Swan.

In what follows $a, b, c: \Omega \subset \mathbb{R}^d \to \mathbb{R}$ denote scalar functions,  $f, g, h: \Omega \subset \mathbb{R}^d \to \mathbb{R}^n$ denote vector functions, and  $A, B, C: \Omega \subset \mathbb{R}^d \to \mathbb{R}^{n \times n}$ denote tensors.

## Differential Operators
Differential operators are currently defined for Lagrangian Functions.
| Operation            | Expression                                          | Input                      | Output             | Swan        |
|----------------------|-----------------------------------------------------|----------------------------|--------------------|------------------|
| Gradient             | `∇a`                                    | Scalar Lagrangian Function | Vector Domain Function | `Grad(a)` or `a.computeGrad()`|
| Symmetric Gradient   | `∇ˢa = (∇a + (∇a)ᵀ) / 2`     | Scalar Lagrangian Function | Vector Domain Function | `SymGrad(a)` |
| Divergence           | `div(f)`                                   | Vector Lagrangian Function | Scalar Function        | `Divergence(f)` or `a.computeDiv()` |
| Laplacian            | `Δa`                                          | Scalar Lagrangian Function | Scalar Function        ||
| Curl           | `curl f`                                            | Vector Lagrangian Function | Vector Function        | `f.computeCurl()` |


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
| Operation           | Formula                                          | Input                         | Output       |Swan |
|--------------------|-------------------------------------------------|------------------------------|-------------|------------------------------|
| L2 Inner Product  | `⟨f, g⟩ = ∫ f ⋅ g`                           | Vector/Scalar Functions      | Real Number | `ScalarProduct(f,g,'L2')`                            |
| L2 Norm           | `‖f‖ = sqrt(⟨a, a⟩)`                            | Vector/Scalar Functions      | Real Number |  `Norm(f,'L2')` or `a.normalize('L2')`  |
| H1 Inner Product  | `⟨f, g⟩ = ∫f ⋅ g + ε∇f ⋅ ∇g`                 | Vector/Real Functions        | Real Number | `ScalarProduct(f,g,'H1',epsilon)`                            |
| H1 Norm           | `‖f‖ = sqrt(⟨f, f⟩)`                            | Vector/Real Functions        | Real Number | `Norm(f,'H1', epsilon)` or `a.normalize('H1',epsilon)`    |


