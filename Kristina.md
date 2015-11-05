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




