After 1 - 3.5 hours, we are still digesting the content of tutorial section 4 to 4.5.

This lesson ran for 5 hours (not the usual 2 - 2.5).

(#a)

## Clarifying `if` statements

Deconstructing section 4.1:

```python
>>> x = int(raw_input("Please enter an integer: "))
Please enter an integer: 42
>>> if x < 0:
...     x = 0
...     print 'Negative changed to zero'
... elif x == 0:
...     print 'Zero'
... elif x == 1:
...     print 'Single'
... else:
...     print 'More'
```

An `if` statement evaluates a condition. If the condition is `True`, the interpreter goes inside the `if` clause ('inside' meaning indented content). If the condition is `False`, the interpreter skips what is inside the `if` clause.

That is the simplest usage of `if`. The `elif` and `else` clauses are optional. Syntactically, this is a valid Python program:

```python
x = int(raw_input("Please enter an integer: "))
if x < 0:
     x = 0
     print 'Negative changed to zero'
```

The `else` clause can be used without `elif` clauses. The code inside the `else` clause gets executed when the condition in the `if` statement is `False`.

```python
x = int(raw_input("Please enter an integer: "))
if x < 0:
     x = 0
     print 'Negative changed to zero'
else:
     print 'More'
```

The `elif` clause has an extra condition that, if evaluated to `True` execute their own clause. The `elif` statement is a convenient way of combining successive `if`s and `else`s. The following two programs are equivalent. Check that you agree with this.

```python
x = int(raw_input("Please enter an integer: "))
if x < 0:
     x = 0
     print 'Negative changed to zero'
elif x == 0:
    print 'Zero'
elif x == 1:
    print 'Single'
else:
     print 'More'
```

```python
x = int(raw_input("Please enter an integer: "))
if x < 0:
    x = 0
    print 'Negative changed to zero'
    else:
        if x == 0:
            print 'Zero'
        else:
            if x == 1:
                print 'Single'
            else:
                print 'More'
```

It is also possible to have an `if` with `elif`s but no `else`.

```python
x = int(raw_input("Please enter an integer: "))
if x < 0:
     x = 0
     print 'Negative changed to zero'
elif x == 0:
    print 'Zero'
elif x == 1:
    print 'Single'
```

## Housekeeping

Add to the wiki!

Home should give a rough overview of wiki structure. Feel free to update previous lesson pages if the info fits there.

The contents of this wiki are growing. Unfortunately, this wiki does not have native search capability, but there is a [Google Chrome extension](https://chrome.google.com/webstore/detail/github-wiki-search/gdifdhnjmjaidbajhapmbcbnoocoeooc?hl=en) that lets you search GitHub wikis.

Wiki conflicts.
* Sometimes while you're editing, someone will save over the top of you. You'll get a warning at the top of the screen. In that case, copy you changes onto your own personal page, then come back and paste them in later. Don't save the page, otherwise the other person's changes will be lost.
* Make small edits and save often!


## Types

All objects have a type. The `type` function returns the type of an object. You should always keep it clear in your head what the types of the objects you're working with are.


## Functions

Some function definitions:

```python
def print_hello():
    print 'hello'

# Above:
# def is a keyword (language feature)
# print_hello is the function name
# there are no arguments

def print_add(a, b):
    print a + b

# Above:
# def is a keyword
# print_add is the function name
# there are 2 arguments called a and b

def add(a, b):
    return a + b

def hello_add(a, b):
    print 'hello'
    return a + b
```

After a function is the defined, you can later call it. When you call it, it executes the code inside the function and returns a values. If python gets to the end of the function without encountering a return statement then the function will return `None`.

```python
>>> add(1, 2) * 5
15
>>> 3 * 5
15
>>> print_add(1, 2) * 5
3

Traceback (most recent call last):
  File "<pyshell#46>", line 1, in <module>
    print_add(1, 2) * 5
TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
>>> None * 5

Traceback (most recent call last):
  File "<pyshell#47>", line 1, in <module>
    None * 5
TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
>>> hello_add(1, 2)
hello
3
>>> hello_add(1, 2) * 5
hello
15
```

Another example:

```python
def func(arg1):
    print arg1 + 1
    return arg1 / 2
    print 'hello'  # never executed
```

```python
>>> func(2)
3
1
```

Above, 3 is printed, 1 is returned.

```python
>>> func(2) * 10
3
10
```

Above, 3 is printed, 1 is returned by `func(2)`, so the whole line evaluates to 1 * 10, which is 10.


## Simple example of a `for` statement

This function returns the sum of a list of numbers. (There is a built-in function `sum` for this purpose, but what if we had to write it ourselves?)

```python
def my_sum(nums):
    result = 0
    for k in nums:
        result = result + k
    return result
```


## Complicated example of a `for` statement

```python
# Generates a list of prime numbers between 2 and 30
primes = []
for a in range(2, 30):
    for b in range(2, a):
         if a % b == 0:
            break
    else:
        primes.append(a)
print primes
```


## Working with `True` and `False` values

`True` and `False` objects are called boolean objects (type `bool`).

These can be combined by `not`, `and` and `or`. They are evaluated in that order, left to right. Brackets can be used to override the order (inside the brackets gets evaluated first).

```python
>>> False or True
True
>>> True or True
True
>>> False or False
False
>>> not True
False
>>> not False
True
>>> False and True
False
>>> True and True
True
>>> False and False
False
>>> False and True
False
>>> (not True) or True
True
>>> not (True or True)
False
>>> not True or True
True
>>> (not True) or True
True
>>> False or True and False
False
>>> False or (True and False)
False
>>> 
```

## Homework

* Review and add to the wiki
* I want your comma Fibonacci exercise output to be perfect. Number, comma, space, number, comma, space, ... no comma space at the end. E.g.:
```
1, 1, 2, 3, 5, 8
```
* Tutorial Chapter 4 up to and including 4.5.
* Tutorial Chapter 5<sub><sub><sub>mistake_tag</sub></sub></sub>
* Tutorial Chapter 7
    * Skip 7.2.2. "Saving structured data with json" and stop
* Coding Bat `sleep_in` problem: trace on paper with 4 possible input combinations.
* Do all the '1' Coding Bat problems. If you are stuck, try to think how to best express exactly where you are stuck, what you are stuck with and what you think it will look like when you understand the solution (the 'missing piece'). After a while, skip it. Occasionally keep coming back to problems you've skipped (including Fibonacci). Keep skimming tutorial Chapters 3 and 4 and the wiki, to make sure you haven't forgotten something useful. http://codingbat.com/python