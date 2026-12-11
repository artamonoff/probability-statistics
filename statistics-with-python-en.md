# Basic Statistical Functions in Python

## The `pandas` Package

Import the library: `import pandas as pd`

| `pandas` Method | Description |
|-|-|
| `.read_csv(filepath)` | Import data from a CSV file |
| `.read_excel(filepath)` | Import data from an MS Excel file |

| `pandas.DataFrame` Method | Description |
|-|-|
| `.describe()` | Basic descriptive statistics |
| `.count()` | Number of observations |
| `.min()` | Minimum value |
| `.max()` | Maximum value |
| `.mean()` | Sample mean |
| `.median()` | Sample median |
| `.var(ddof=0)` | Sample (biased) variance |
| `.var(ddof=1)` | Sample (unbiased) variance |
| `.std(ddof=0)` | Sample (biased) standard deviation |
| `.std(ddof=1)` | Sample (unbiased) standard deviation |
| `.quantile(q=0.25)` | First quartile |
| `.quantile(q=0.75)` | Third quartile |
| `.skew()` | Skewness |
| `.kurtosis()` | Kurtosis |
| `.cov()` | Sample covariance |
| `.corr()` | Sample correlation |


## The `numpy` Package

| `numpy` Method | Description |
|-|-|
| `.min(a)` | Minimum value for array `a` |
| `.max(a)` | Maximum value for array `a` |
| `.mean(a)` | Sample mean for array `a` |
| `.median(a)` | Sample median for array `a` |
| `.var(a, ddof=0)` | Sample (biased) variance for array `a` |
| `.var(a, ddof=1)` | Sample (unbiased) variance for array `a` |
| `.std(a, ddof=0)` | Sample (biased) standard deviation for array `a` |
| `.std(a, ddof=1)` | Sample (unbiased) standard deviation for array `a` |

## The `scipy.stats` Package

| Method | Description |
|-|-|
| `.sem(a,ddof=1)` | Sample standard deviation |
| `.ttest_1samp(a, popmean, alternative='two-sided')` | One-sample t-test for comparison with `popmean` |