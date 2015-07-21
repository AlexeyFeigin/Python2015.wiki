Keep doing the homework from [[last time|Lesson-3]].

This class took 3 hours.

## `int`s and `float`s

When we do an arithmetic operations to `int`s, we get an `int` back. Be careful with division. Dividing two `int`s rounds down the result.

```python
>>> type(1)
<type 'int'>
>>> type(2)
<type 'int'>
>>> 1 / 2
0
```

When we divide a `float` by a `float`, we get a `float` back:

```python
>>> type(1.)
<type 'float'>
>>> 1. / 2.
0.5
```

When there is a mix of `int`s and `float`s, Python converts the `int` to a `float` before performing the operation.

```python
>>> 1. / 2
0.5
>>> 1  / 2.
0.5
>>> 
```

The above is described (very compactly) in section 3.1.1 of the tutorial.