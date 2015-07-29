## Simple example of a `for` statement

This function returns the sum of a list of numbers. (There is a built-in function `sum` for this purpose, but what if we had to write it ourselves?)

```python
def my_sum(nums):
    result = 0
    for k in nums:
        result = result + k
    return result
```

## Playing around with `for`, `range` and empty loops:

```python
>>> for k in [1, 2, 1]:
	print k

	
1
2
1
>>> range(2, 2)
[]
>>> range(10)
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> range(0, 10)
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> range(0, 2)
[0, 1]
>>> range(1, 2)
[1]
>>> range(2, 2)
[]
>>> for a in []:
	print a

	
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

[Here](/AlexeyFeigin/Python2015/loops/prime_numbers.xlsx) is a trace of this program.