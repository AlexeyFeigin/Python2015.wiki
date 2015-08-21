This class took 2 hours.

## Sage Notebook shared folders

Recall in [[Lesson 6]] you added a shared folder to the virtual machine. This folder is accessible both from the physical (host) machine and the virtual machine. Check that it works.

Shared folders from the perspective of the virtual machine. In the Sage notebook:

```python
import os

# Returns list of directory contents
os.listdir('/media')
```

Importing Python files into a worksheet. To import `source_file.py`:

```python
import sys

# Note trailing '/'
MY_DIR = '/media/sf_shared-folder-name/path/to/stuff/'

sys.path.append(MY_DIR)

import source_file
```

If you want to import all the functions and variables from `source_file.py` into the current interpreter session, worksheet or source file:

```python
from source_file import *
```

The reason we're using all caps for `MY_DIR` is because it is a convention to use all caps for global constants. A global is a variable first assigned at the top level (not inside a function). A constant is a variable we intend to set once and never change. We're assigning a value to `MY_DIR` at the top level and we never intend to change it, so it is a global constant.

Helpful tips - keyboard shortcuts:
* Press Enter for a new line
* Press Shift + Enter to evaluate
* See also: [[Using the Sage Notebook | Lesson-6#normal-usage]]

## Testing

### `assert` keyword

Syntax: `assert <python statement>`

`assert` will evaluate the python statement to `True` or `False`. If the statement is `True`, it will do nothing. If the statement is `False`, it raise an error.

```python
>>> assert True
>>> assert False
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AssertionError
>>> assert 0 == 0
>>> assert 0 == 1
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AssertionError
```

### Testing: example

File `forty_two.py`:

```python
def forty_two():
    return 42


def forty_three():
    # Incorrect
    return 42
```

File `test_forty_two.py`:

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

Pytest will assume all functions beginning with beginning with `test_` are test functions. The test functions should take no arguments. If a test function completes without raising an error, it is assumed to have completed correctly. If a test function raises and error, this is counted as a fail. We use `assert` statement to make sure errors are raised for unexpected results.

`pytest.main` will collect all your test functions, run them all and show you the results.

**Important:** Restart your worksheet each time you run `pytest.main`, otherwise pytest won't scan the source file for updates. (Action -> Restart Worksheet; Action -> Evaluate All.)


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

def test_func1():
   ...
   assert ... src.func(...) ...
   ...

def test_func2():
   ...
   assert ... src.func(...) ...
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

To run all the tests in `test_source.py`, use:

```python
import pytest

MY_DIR = '/media/sf_shared-folder-name/path/to/stuff/'

# Argument is a list of strings, containing options and
# paths to Python files containing test functions.
# '--color=no' is an option. You don't need to understand it; treat it as magic.
pytest.main(['--color=no', MY_DIR + 'test_source.py'])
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

* Write a function called `str_concat_comma` that takes a list of strings and returns a string of all the strings in the list concatenated into one string and connected by a comma.

  ```
  str_concat_comma(['a', 'b', 'cd']) -> 'a,b,cd'
  str_concat_comma(['Hello'])        -> 'hello'
  str_concat_comma([])               -> ''
  ```

* If you are having trouble with the above, try doing [[Coding Bat Warmup-2|http://codingbat.com/python/Warmup-2]] exercises.

* Write a function called `str_split_comma` that takes a string, breaks it up into pieces at commas (removing the commas), and returns a list of the pieces.

    ```
    str_split_comma('one,two,three') -> ['one', 'two', 'three']
    str_split_comma('a,bc')          -> ['a', 'bc']
    str_split_comma('Fred,,,Glenda') -> ['Fred', '', '', 'Glenda']
    str_split_comma(',')             -> ['', '']
    str_split_comma('')              -> ['']
    ```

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

* Tutorial Chapter 7
    * Skip 7.2.2. "Saving structured data with json" and stop