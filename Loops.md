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

