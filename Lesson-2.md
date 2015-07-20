After 1 ~ 1.5 hours, we are up to tutorial section 3.2 (some have started Chapter 4).

* CRD
* Fibonacci sequence (next element equal to sum of previous two)
* A function is something that does a calculation and returns a value. It may take one or more arguments. `function_name()` or `function_name(argument)` or `function_name(arg1, arg2)` etc..
* `input` function
* `while` loop
* How to simulate simple programs on paper

```python
a = input('Fib a: ')
b = input('Fib b: ')
while b < 1000:
    print b
    # c = a + b
    # a = b
    # b = c
    a, b = b, a+b
print 'end'
```

What happens if we indent `print 'end'`?

```python
a = input('Fib a: ')
b = input('Fib b: ')
while b < 1000:
    print b
    # c = a + b
    # a = b
    # b = c
    a, b = b, a+b
    print 'end'
```

* A few notes on loops:
    * Indented lines are inside the loop
    * Lines that are not indented are outside the loop
    * The `while` keyword precedes the stopping condition. The loop will keep running as long as the while condition is true.

* Use Ctrl+C to end a program stuck in an infinite loop (or to interrupt a program, generally).
* Schema for playing around with little bits of code

```python
while True:
    a = input()
    ...
```

* Everything in Python is an object. Objects have attributes. Attributes are accessed like this: `object_name.attribute_name` (the dot operator). Attributes are other objects (everything is an object). If the attribute is a function, you can call it with brackets: `object_name.function_name(argument)`. Another example:

```python
>>> ls = []
>>> ls.append(0)
>>> ls
[0]
```

Here, `ls` is the object, `append` is the attribute (and also a function). A function that is an attribute of an object is called a method. So, `append` is a method of list objects, but `input` is a function that is not a method.

* `help` function: `help(object)` gives help about the object.
* `dir`  function: `dir(object)` gives all the attributes of the objects.
* Playing around with list slices

```python
>>> letter = ['a', 'b', 'f', 'g']
>>> letters = letter
>>> letters
['a', 'b', 'f', 'g']
>>> letters[1:3]
['b', 'f']
>>> letters[1:3] = ['z', 'z']
>>> letters
['a', 'z', 'z', 'g']
>>> letters[:3]
['a', 'z', 'z']
>>> letters[1:]
['z', 'z', 'g']
>>> letters[1]
'z'
>>> letters[:]
['a', 'z', 'z', 'g']
>>> letters[1:3] = []
>>> letters
['a', 'g']
>>> letters[:]
['a', 'g']
>>> letters[:] = []
>>> letters
[]
>>> letters[:] = ['a']
>>> letters
['a']
```

* Note that Python is case-sensitive.
* `%` is the [modulo operation](https://en.wikipedia.org/wiki/Modulo_operation), similar to *modulus* in mathematics.

## Homework

* Review the page above and add your own content.
* Download the CRD from the shared drive (I will send you an email with location on shared drive).
* Do tutorial up to and including 4.5 (don't go on to functions).
    * Using your new-found control flow knowledge, play around with some of the features you learned in section 3.
* Print Fibonnaci sequence on one line, separated by commas.
* Explain the following program.

```python
data = [[1, 2], [1, 3], [4, 5]]
for line in data:
    print 'Partner: ', line[0], 'V: ', line[1]
```

* Optional: Try some problems at Coding Bat.
     * http://codingbat.com/python

### Questions

Put your homework questions here.