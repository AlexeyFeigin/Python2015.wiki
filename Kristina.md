### **Notes**

### **Coding Bat Problem - Warmup-1 > makes 10**

_My Solution:_

> def makes10(a, b):

>   If a = 10:
>     return True
>     
>   If b = 10:
>     return True
>     
>   If (a + b) = 10:
>     return True
>     
>   Else:
>     return False


_Solution:_

> def makes10(a, b):
>   return (a == 10 or b == 10 or a+b == 10)


### Fibonacci Series:

    def fib(n):
        result = []
        a, b = 0, 1
        while a < n:
            result.append(a)
            a, b = b, a + b
        print str(result)[1:-1]

### str_concat_comma homework problem question:

    def str_concat_comma(words):
        result = ' '
        for w in words:
            result = result + ',' + w
        return result[2:]

### str_split_comma homework problem question:

### Solution that doesn't work...

    def str_split_comma(words):
        result = []
        word   = []
        for letter in words:
            if letter == ',':
                result.append(word)
                word = []
            else:
                word.append(letter)
        return result

### Solution that does work...

    def str_split_comma(words):
        result = []
        commas_idx = []
        for i in range(len(words)):
            if words[i] == ',':
                commas_idx.append(i)
        i_prev = 0
        for idx in commas_idx:
            result.append(words[i_prev:idx])
            i_prev = idx + 1
        result.append(words[i_prev:])
        return result

Note: The above solution uses slicing and 'idx' represents the position of a character.