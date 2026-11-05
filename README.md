# Marketing Sales: Multiple Linear Regression

Multiple linear regression analysis in Python that estimates sales from a small business's historical marketing promotions. The goal is to find which promotion types drive sales so marketing effort can be targeted better.

## Dataset

`marketing_sales_data.csv` has 572 rows, where each row is an independent marketing promotion.

| Column | Type | Description |
|---|---|---|
| `TV` | Categorical | TV promotional budget: Low, Medium, High |
| `Radio` | Numeric | Radio promotional budget (millions of dollars) |
| `Social Media` | Numeric | Social media promotional budget (millions of dollars) |
| `Influencer` | Categorical | Influencer size: Mega, Macro, Micro, Nano |
| `Sales` | Numeric | Sales (millions of dollars), the target variable |

Source: Saragih, H.S. (2020). [Dummy Marketing and Sales Data](https://www.kaggle.com/datasets/harrimansaragih/dummy-advertising-and-sales-data).

## Approach

1. **Exploration:** pairplot, correlations, and mean sales by category for `TV` and `Influencer`.
2. **Cleaning:** dropped missing rows (none were found) and renamed `Social Media` to `Social_Media` so it works in the `ols()` formula.
3. **Modeling:** fit an OLS model with `statsmodels`, with `TV` as a categorical variable.
4. **Assumption checks:** linearity, independence, normality, constant variance, and no multicollinearity.
5. **Interpretation:** R-squared, coefficients, confidence intervals, and stakeholder-friendly conclusions.

## Results

**Model:** `Sales ~ C(TV) + Radio`

```
Sales = 218.53 - 154.30 (TV = Low) - 75.31 (TV = Medium) + 2.97 * Radio
```

High is the baseline TV category.

| Term | Coefficient | p-value |
|---|---|---|
| Intercept | 218.53 | < 0.001 |
| TV: Low | -154.30 | < 0.001 |
| TV: Medium | -75.31 | < 0.001 |
| Radio | 2.97 | < 0.001 |

- **R-squared: 0.904.** `TV` and `Radio` together explain about 90% of the variation in sales.
- **TV level** has the largest effect. At the same radio spend, High TV promotions are associated with about 154 million more in sales than Low, and about 75 million more than Medium.
- **Radio:** each additional 1 million in radio spend is associated with about 2.97 million more in sales, holding TV level constant.
- **Social media and influencer size** added little. `Influencer` means are nearly identical across categories, and `Social_Media` is not significant once `TV` and `Radio` are included (p = 0.82).
- **Assumptions** were all reasonably met: the residuals are roughly normal, the variance is constant (Breusch-Pagan p = 0.70), and VIF is about 1.66.

These are associations from past promotions, not guaranteed outcomes.

## Repository contents

```
.
├── Activity_Perform_multiple_linear_regression_completed.ipynb   # full analysis with outputs
├── marketing_sales_data.csv                                      # dataset
└── README.md
```

## Run it yourself

```bash
git clone https://github.com/bpalanga/<repo-name>.git
cd <repo-name>
pip install pandas seaborn matplotlib statsmodels jupyter
jupyter notebook Activity_Perform_multiple_linear_regression_completed.ipynb
```

## Tools

Python, pandas, seaborn, matplotlib, statsmodels

## Possible improvements

- Test a `TV` x `Radio` interaction term.
- Check for diminishing returns in radio spend with a transformation.
- Validate on a held-out test set.
- Review outliers and influential points.
