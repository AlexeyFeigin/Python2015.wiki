## Clarification on function notations

### Function definition

This is a function definition:

```python
def my_sum(nums):
    result = 0
    for k in nums:
        result = result + k
    return result
```

Now we've defined the function `my_sum` and we can call it. For example, `my_sum([0])` will evaluate to 0. We refer to this as calling the function with the argument `[0]` (a list with a single element, `0`).

Going through the above function definition bit by bit:

`def` is the keyword signifying that we're defining a new function.

`my_sum` is the name of the function (that we're going to use this name to call the function later).

Next come 0 or more arguments enclosed in brackets and separated by commas. In this case, there is one argument `nums`. What's happening here is that arguments will get passed to the function during a function call and we are naming them.

Everything that is indented is inside the function definition. It is code that will get executed when the function is called.


### Function description

When a function is described in English, it is useful to provide some examples. For example, if the `my_sum` function was given as a homework exercise, it might have read like this:

Write a function `my_sum` that takes a list of integers and returns their sum.

```
my_sum([0])        -> 0
my_sum([1, 1])     -> 2
my_sum([3, 4, 10]) -> 17
```

The above convention for providing examples has the code for calling the function on the left hand side of the `->` arrow and the value returned by that code on the right hand side of the `->` arrow. The `->` arrow itself isn't a part of the Python language. It's just a convention for giving examples of how a function should behave. This convention is used by Coding Bat. Once the function has been written correctly, when we type what's on the left hand side into the interpreter, we get:

```python
>>> my_sum([0])
0
>>> my_sum([1, 1])
2
>>> my_sum([3, 4, 10])
17
```

### Function documentation

Function documentation on the Python website has another notation for talking about function arguments that you should be aware of.

Consider documentation for this function from section 5.1 of the tutorial:

list.**pop**(**[** *i* **]**)
* Remove the item at the given position in the list, and return it. If no index is specified, `a.pop()` removes and returns the last item in the list. (The square brackets around the *i* in the method signature denote that the parameter is optional, not that you should type square brackets at that position. You will see this notation frequently in the Python Library Reference.)

Here square brackets denote an optional parameter (argument). They DO NOT indicate a list. This convention is used throughout Python documentation.

Example usage of the `pop` method on lists:

```python
>>> ls = ['a', 'b', 'c', 'd']
>>> ls.pop()
'd'
>>> ls
['a', 'b', 'c']
>>> ls.pop(0)
'a'
>>> ls
['b', 'c']
>>> ls.pop(1)
'c'
>>> ls
['b']
>>> ls.pop()
'b'
>>> ls
[]
>>> 
```

Note that it is possible to call `pop` with an argument or without. The argument is optional. In the documentation, this is indicated with square brackets: list.**pop**(**[** *i* **]**).

## `str.split`

### Homework

* Re-write `str_split_comma` using `str.split`

## List of lists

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

## Homework

* Review and add to the wiki

* I want your comma Fibonacci exercise output to be perfect. Number, comma, space, number, comma, space, ... no comma space at the end. E.g.:

  ```
  1, 1, 2, 3, 5, 8
  ```

* Write a function called `str_concat` that takes a list of strings and returns all the strings in the list concatenated into one string.

  ```
  str_concat(['a', 'b', 'cd']) -> 'abcd'
  str_concat(['Hello'])        -> 'hello'
  str_concat([])               -> ''
  ```

* Write a function called `str_concat_comma` that takes a list of strings and returns a string of all the strings in the list concatenated into one string and connected by a comma.

  ```
  str_concat_comma(['a', 'b', 'cd']) -> 'a,b,cd'
  str_concat_comma(['Hello'])        -> 'hello'
  str_concat_comma([])               -> ''
  ```

* ### New:
  Write tests for the two functions above.

* Play around with reading/writing text files.

* Write a function that compares if two text files have the same contents.

* Write a function that compares if two CSV files have the same contents.

* [[Commodities formatting task]].
    * This is possible without Chapter 5, but you might find things in Chapter 5 that make the solution easier.
    * [[Coding Bat 2|http://codingbat.com/python]] exercises may help if you get stuck.

* Tutorial sections 5.1 (before 5.1.1), 5.2, 5.3, 5.5 and 5.6 (5.7 and 5.8 are useful too)
    * Fred likes strawberry ice cream.<br>
      Sarah likes chocolate ice cream.<br>
      Jack likes vanilla ice cream.<br>
      Christine likes coconut ice cream.<br>
      Veronica likes mint ice cream.<br>

      Write a function called `favourite_ice_cream` that takes a string containing one of the above names and returns that person's favourite ice cream flavour.

    * Write a function called `freq_letters` that takes a string and returns a table of the letters of the alphabet in alphabetical order which occur in the string together with the number of times each letter occurs. Case should be ignored. For example, when given then string 'ThiS is String with Upper and lower case Letters', the function would return a string which when printed would look like this:

      ```
a  2
c  1
d  1
e  5
g  1
h  2
i  4
l  2
n  2
o  1
p  2
r  4
s  5
t  5
u  1
w  2
```

    * ### New:
      Write tests for `freq_letters`.

* Tutorial Chapter 7
    * Skip 7.2.2. "Saving structured data with json" and stop

---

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