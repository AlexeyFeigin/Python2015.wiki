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

Let's keep the convention of `MY_DIR` as the variable name for your starting directory, for the purposes of this course.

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