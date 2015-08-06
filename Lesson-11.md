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

`my_sum` is the name of the function (we're going to use this name to call the function later).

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
