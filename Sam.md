## CodingBat Warmup 1: pos_neg

Given 2 int values, return True if one is negative and one is positive. Except if the parameter "negative" is True, then return True only if both are negative. 

Can you explain why code (2) works but code (1) does not?

Hint: Consider the difference between ```python None``` and ```python False```.

Is your code missing an ```python elif``` condition? Try writing out **all** possible combinations.

Code (1)

```python
def pos_neg(a, b, negative):
  if negative:
    if a < 0 and b < 0:
      return True
  else:
    if a < 0 and b > 0:
      return True
    elif a > 0 and b < 0:
      return True
```

Code (2)

``` Python
def pos_neg(a, b, negative):
  if negative:
    return (a < 0 and b < 0)
  else:
    return ((a < 0 and b > 0) or (a > 0 and b < 0))
```