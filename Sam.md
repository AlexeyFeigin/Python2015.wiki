## CodingBat Warmup 1: pos_neg

Given 2 int values, return True if one is negative and one is positive. Except if the parameter "negative" is True, then return True only if both are negative. 

Can you explain why code (2) works but code (1) does not?

Hint: Consider the difference between ```None``` and ```False```.

Is your code missing an ```elif``` condition? Try writing out **all** possible combinations.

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


## CodingBat List-1: sum3

Given an array of ints length 3, return the sum of all the elements.

```Python
def sum3(nums):
  if len(nums) == 3:
    return nums[0] + nums[1] + nums[2]
```

This code gives the correct answer, but is there a way to create a loop that returns the sum of an array of ints of length n?

## Lesson 9 Homework

```Python
def str_concat(str1, str2, str3):
     str_concat = str1 + str2 + str3
     return str_concat
concat = str_concat('a', 'b', 'cd')
print concat
```

```Python
def str_concat_comma(str1, str2, str3):
    str_concat_comma = str1 + ', ' + str2 + ', ' + str3
    return str_concat_comma
concat_comma = str_concat_comma('a', 'b', 'cd')
print concat_comma
```

