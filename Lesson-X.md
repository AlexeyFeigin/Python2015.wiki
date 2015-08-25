## Pandas

* Writing CSV files (`df.to_csv('foo.csv')`)
* Creating your own variables: maths operations on a Series.
* `Series.apply`
* Converting to datetime: `pandas.to_datetime(string or array of strings, format='%d/%m/%Y')`
  * http://strftime.org/
* `merge(left, right, how='outer', left_on=['Col1'], right_on=['Col2'], sort=False)`

## Increasing the memory of the virtual machine

## `str.split`

## List of lists

### Homework

* Write a function `inc_lists` that takes a list of lists of integers and adds 1 to every element in all the lists.

  Example usage:

  ```python
  >>> ls = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
  >>> inc_lists(ls)
  >>> ls
  [[2, 3, 4], [5, 6, 7], [8, 9, 10]]
  >>> inc_lists(ls)
  >>> ls
  [[3, 4, 5], [6, 7, 8], [9, 10, 11]]
  ```

## More loops
### Homework

* Write a function `star_triangle` that takes an integer `k` and returns a string that, when printed, looks like this:

  ```
  *
  **
  ***
  **
  *
  ```

  The longest row of the triangle should contain `k` stars.

  More examples:
  ```python
  >>> print star_triangle(2)
  *
  **
  *
  >>> print star_triangle(4)
  *
  **
  ***
  ****
  ***
  **
  *
  ```


## Homework

* Write tests for `freq_letters`.


## Pandas

Pandas is a data analysis library for Python.

```python
import pandas as pd
```

This will only work in the Sage Notebook. The standard interpreter does not include pandas.

Check the version

```python
print pd.__version__
```

Should be 16.2. That means that when you look up [[documentation for pandas | http://pandas.pydata.org/pandas-docs/version/0.16.2/]] online, make sure you are looking at version 16.2.

In this course everyone installed the same thing at the same time, so we all should have version 16.2. But if you install again in a few months or years, the version may change, so be aware.


## Regression

Example:

```python
>>> import pandas as pd
>>> import statsmodels.formula.api as sm
>>> df = pd.DataFrame({"A": [10,20,30,40,50], "B": [20, 30, 10, 40, 50], "C": [32, 234, 23, 23, 42523]})
>>> result = sm.ols(formula="A ~ B + C", data=df).fit()
>>> print result.params
Intercept    14.952480
B             0.401182
C             0.000352
dtype: float64
>>> print result.summary()
                            OLS Regression Results                            
==============================================================================
Dep. Variable:                      A   R-squared:                       0.579
Model:                            OLS   Adj. R-squared:                  0.158
Method:                 Least Squares   F-statistic:                     1.375
Date:                Thu, 14 Nov 2013   Prob (F-statistic):              0.421
Time:                        20:04:30   Log-Likelihood:                -18.178
No. Observations:                   5   AIC:                             42.36
Df Residuals:                       2   BIC:                             41.19
Df Model:                           2                                         
==============================================================================
                 coef    std err          t      P>|t|      [95.0% Conf. Int.]
------------------------------------------------------------------------------
Intercept     14.9525     17.764      0.842      0.489       -61.481    91.386
B              0.4012      0.650      0.617      0.600        -2.394     3.197
C              0.0004      0.001      0.650      0.583        -0.002     0.003
==============================================================================
Omnibus:                          nan   Durbin-Watson:                   1.061
Prob(Omnibus):                    nan   Jarque-Bera (JB):                0.498
Skew:                          -0.123   Prob(JB):                        0.780
Kurtosis:                       1.474   Cond. No.                     5.21e+04
==============================================================================

Warnings:
[1] The condition number is large, 5.21e+04. This might indicate that there are
strong multicollinearity or other numerical problems.
```

## [[CRD]]

## Homework

* Get comfortable with using the browser Notebook interface to the SageMath virtual machine.