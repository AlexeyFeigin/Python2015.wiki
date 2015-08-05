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

(from the tutorial)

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

[Here](../blob/master/loops/prime_numbers.xlsx?raw=true) is a trace of this program.

## Iterating over letters in a string

```python
>>> for letter in 'abcdef':
	print letter

	
a
b
c
d
e
f
```

Note that this is different to iterating over a list of strings.

```python
>>> for letter in ['asdf', 'bbb', 'abcdef']:
	print letter

	
asdf
bbb
abcdef
```

## More examples of `for` statements

### Function `space2`

argument: string

returns: List of letters, with every even letter (odd index) replaced by a space.

```
space2('abcdef') -> ['a', ' ', 'c', ' ', 'e', ' ']
space2('Hello')  -> ['H', ' ', 'l', ' ', 'o']
```

```python
def space2(s):
    letters = []
    for i in range(len(s)):
        if i % 2 == 0:
            letters.append(s[i])
        else:
            letters.append(' ')
    return letters
```

### Function `list_indeces`

argument: list

returns: List of tuples of length two. Each tuple contains the index of the element and the element itself.

```
list_indeces(['a', 'b', 'cd']) -> [(0, 'a'), (1, 'b'), (2, 'cd')]
```

```python
def list_indeces(words):
    i = 0
    result = []
    for word in words:
        result.append((i, word))
        i = i + 1
    return result
```

```python
>>> list_indeces(['a', 'b', 'cd'])
[(0, 'a'), (1, 'b'), (2, 'cd')]
>>> ls = ['a', 'b', 'cd']
>>> ls[0]
'a'
>>> ls[1]
'b'
>>> ls[2]
'cd'
```

#### What happens in incrementing `i`

```python
>>> i = 0
>>> i = i + 1
>>> i
1
>>> i = i + 1
>>> i
2
>>> i = i + 1
>>> i
3
>>> i = i + 1
>>> i
4
>>> 
```

### Function `double`

argument: list of strings

returns: The list with every string twice.

```
double(['banana', 'orange', 'apple'])
  -> ['bananabanana', 'orangeorange', 'appleapple']
```

```python
def double(words):
    result = []
    for word in words:
        result.append(word + word)
    return result
```