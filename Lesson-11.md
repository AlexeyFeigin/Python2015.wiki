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

Next come 0 or more arguments enclosed in brackets and separated by commas. In this case, there is one argument `nums`. What's happening here is that arguments will get passed to the function during a function call and we are naming them (so we can refer to them inside the function).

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

Consider documentation for this function from [[section 5.1 of the tutorial |https://docs.python.org/2/tutorial/datastructures.html#more-on-lists]]:

list.**pop**(**[** *i* **]**)
* Remove the item at the given position in the list, and return it. If no index is specified, `a.pop()` removes and returns the last item in the list. (The square brackets around the *i* in the method signature denote that the parameter is optional, not that you should type square brackets at that position. You will see this notation frequently in the Python Library Reference.)

Here square brackets denote an optional parameter (argument). They DO NOT indicate a list. This convention is used throughout the Python documentation.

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

* If you are having trouble with the above two problems:

  * Can you do any problem in [[Coding Bat Warmup-2|http://codingbat.com/python/Warmup-2]] except `string_times` and `front_times`? If not, try the following:
  * Write a function `exclaim` that takes a list of strings and returns a list of strings where each of the strings has an exclamation mark appended.
      
    ```
    exclaim(['some', 'strings', here']) -> ['some!', 'strings!', 'here!']
    ```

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