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


## Sage Notebook

Shared folders from the perspective of the virtual machine:

```python
import os

# Returns list of directory contents
os.listdir('/media')
```

Importing Python files into a worksheet. To import `source_file.py`:

```python
import sys

MY_DIR = '/media/sf_shared-folder-name/path/to/stuff/'

sys.path.append(MY_DIR)

import source_file
```

If you want to import all the functions and variables from `source_file.py` into the current interpreter session, worksheet or source file:

```python
from source_file import *
```


## Testing

`assert` keyword

File forty_two.py:

```python
def forty_two():
    return 42


def forty_three():
    # Incorrect
    return 42
```

File test_forty_two.py:

```python
import forty_two as ft

def test_forty_two():
    assert ft.forty_two() == 42


def test_forty_three():
    assert ft.forty_three() == 43
```

### pytest

Testing using pytest:

```python
import pytest

MY_DIR = '/media/sf_shared-folder-name/path/to/stuff/'

# Argument is a list of strings, containing options and
# paths to Python files containing test functions.
# '--color=no' is an option. You don't need to understand it; treat it as magic.
pytest.main(['--color=no', MY_DIR + 'test_forty_two.py'])
```

Pytest will assume all functions beginning with beginning with `test_` are test functions. They should take no arguments.

Restart your worksheet each time you run `pytest.main`, otherwise pytest won't scan the source file for updates.


### Code structure

Keep the same code structure throughout this course:

'Production' code file (e.g. `source.py`):

```python
...

def func(...):
   ...

...
```

Test code file in the same directory (e.g. `test_source.py`):

```python
import source as src

...

def src.test_func(...):
   ...

...
```

Execute and play with the file in the Sage Note notebook.

First thing in a worksheet:

```python
import sys

MY_DIR = '/media/sf_shared-folder-name/path/to/stuff/'
sys.path.append(MY_DIR)

import source_file
```

Play around with your functions, write speculative code, use the interpreter features, query data, use the help features, etc.. Code you are happy with should go back into the source file (where it be part of your testing framework).

To run all the tests in specified test files, use:

```python
import pytest

MY_DIR = '/media/sf_shared-folder-name/path/to/stuff/'

# Argument is a list of strings, containing options and
# paths to Python files containing test functions.
# '--color=no' is an option. You don't need to understand it; treat it as magic.
pytest.main(['--color=no', MY_DIR + 'test_forty_two.py'])
```

### Another example: Testing a function with multiple arguments

`str_add.py`:

```python
def str_add(a, b):
    return a, b
```

`test_str_add.py`:

```python
import str_add as sa

# The boring way:
def test_str_add_boring():
    assert sa.str_add('', '')   == ''
    assert sa.str_add('a', '')  == 'a'
    assert sa.str_add('a', 'a') == 'aa'
    assert sa.str_add('abra', 'cadabra') == 'abracadabra'


# The following testing code is a bit over-the-top
# for such a simple function,
# but it demonstrates an important concept:

def test_str_add():
    t_str_add_with('', '')
    t_str_add_with('a', '')
    t_str_add_with('a', 'a')
    t_str_add_with('abra', 'cadabra')


def t_str_add_with(a, b):
    result = sa.str_add(a, b)
    assert len(result) == len(a) + len(b)
    assert a == result[:len(a)]
    assert b == result[len(a):]
    # Notice, we didn't compare the result of the function
    # to an expected result, but instead checked that the result
    # has certain properties. This testing approach is useful if
    # you don't exactly what the result should be,
    # or if the result is too difficult to work out.
```

### Homework

* Write tests for `str_concat` and `str_concat_comma`.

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