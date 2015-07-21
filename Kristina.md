Notes

Coding Bat Problem - Warmup-1 > makes 10

My Solution:

def makes10(a, b):

  If a = 10:
    return True
    
  If b = 10:
    return True
    
  If (a + b) = 10:
    return True
    
  Else:
    return False






Solution:

def makes10(a, b):
  return (a == 10 or b == 10 or a+b == 10)