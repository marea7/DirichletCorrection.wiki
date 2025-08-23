### **Welcome to the DirichletCorrection Package Wiki**

The **DirichletCorrection** package implements bias correction in multivariate Dirichlet regressions. It is based on the methodology proposed by Melo et al. (2009) and aims to improve parameter estimation by adjusting maximum likelihood estimators to be second-order bias-free. This is crucial for achieving more accurate estimations when dealing with multivariate data that follow the Dirichlet distribution, especially in the context of regression models with unknown parameters and covariates.

#### **Key Features**

- **Improved Estimation**: The package provides functions to calculate corrected parameter estimates, reducing bias in second-order estimations.
- **Bias-Corrected Parameters**: It includes a function to calculate a corrected matrix of parameters (θ_BC) and a bias vector (B(θ)) in matrix form.
- **Corrected Score Function**: The package includes the corrected score function, derived from the logarithm of the likelihood function, to adjust parameter estimations.
- **Monte Carlo Validation**: The effectiveness of the bias correction is validated through Monte Carlo simulation experiments, which show that the correction produces near-unbiased estimates without increasing mean squared errors.

#### **Function Overview**

The primary function in the package is designed to improve the estimation in multivariate Dirichlet regression models.

##### **Function: `dirichletBiasCorrection`**

**Description**: This function calculates improved estimates for multivariate Dirichlet regressions by correcting bias in second-order estimations. It is based on the methodology outlined by Melo et al. (2020).

**Arguments**:
- **`X`**: The **n x k model matrix**, containing observations of k known covariates.
- **`Y`**: A random **p-vector** that follows a Dirichlet distribution with parameter λ.

**Return**: The function returns a list with the following components:
1. **`Betas`**: The values of the **beta matrix without correction**.
2. **`Erro Padrão`**: The values of the **standard error**.
3. **`B(θ)`**: The **second-order bias vector** of θ, presented in matrix form.
4. **`Betas Corrigidos`**: Matrix with **estimates of the bias correction of θ**. (bias-corrected).
5. **`Função Score Corrigida`**: The **corrected score function**, derived from the logarithmic likelihood function.

**Usage Example**:
```R
result <- dirichletBiasCorrection(X, Y)
```

The output will provide the corrected estimates for the Dirichlet regression model, including the bias-free parameters, their standard errors, the bias vector, and the corrected score function.

 **Applications and Simulations**

The package is especially useful for statistical analyses involving multivariate data modeled using the Dirichlet distribution. Through Monte Carlo simulations, the package demonstrates that the bias correction does not increase the mean squared errors, making it a reliable tool for improving the precision of parameter estimates in regression models.
