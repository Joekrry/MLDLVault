---
tags: [statistics, regression, diagnostics]
status: complete
---

# Regression Diagnostics

For linear regression $y=X\beta+\varepsilon$, the OLS fit $\hat y=Hy$ with hat matrix $H=X(X^\top X)^{-1}X^\top$ ([[Orthogonality and Projections]]).

## Checks
| Check | Quantity | Reveals |
|---|---|---|
| Residual vs fitted | $e_i=y_i-\hat y_i$ | Nonlinearity (curvature), heteroscedasticity (funnel) |
| Q-Q plot of residuals | Quantiles vs normal | Heavy tails, skew |
| Leverage | $h_{ii}=H_{ii}\in[0,1]$, $\sum h_{ii}=p$ | Unusual $x$; flag $h_{ii}>2p/n$ |
| Studentized residual | $e_i/(s\sqrt{1-h_{ii}})$ | Outliers in $y$ |
| Cook's distance | $D_i=\frac{e_i^2}{ps^2}\frac{h_{ii}}{(1-h_{ii})^2}$ | Influence on the fit; investigate $D_i>4/n$ or large relative |
| Variance inflation factor | $\text{VIF}_j=\frac1{1-R_j^2}$ | Multicollinearity; $>5$ to $10$ concerning |
| Autocorrelation | Durbin-Watson, residual ACF | Dependent errors (time series) |

## Remedies
Transform variables, add terms; weighted least squares or heteroscedasticity-robust standard errors; robust regression (Huber) for outliers; drop or combine collinear features, or use ridge ([[Condition Number and Numerical Linear Algebra]]); check [[Leakage Detection]].

## Pitfalls
High leverage is not high influence; collinearity inflates coefficient variance but not prediction accuracy in-distribution; residual diagnostics assume the model form being tested; p-values for coefficients rely on assumptions ([[Hypothesis Testing and p-values]]).

## Links
Related: [[Regression Metrics]], [[Error Analysis and Slice Discovery]].
