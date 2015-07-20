After 1 - 3.5 hours, we are still digesting the content of 4 to 4.5.

## Clarifying `if` statements

Deconstructing section 4.1:

```python
>>> x = int(raw_input("Please enter an integer: "))
Please enter an integer: 42
>>> if x < 0:
...     x = 0
...     print 'Negative changed to zero'
... elif x == 0:
...     print 'Zero'
... elif x == 1:
...     print 'Single'
... else:
...     print 'More'
```

An `if` statement evaluates a condition. If the condition is `True`, the interpreter goes inside the `if` clause ('inside' meaning indented content). If the condition is `False`, the interpreter skips what is inside the `if` clause.

That is the simplest usage of `if`. The `elif` and `else` clauses are optional. Syntactically, this is a valid Python program:

```python
x = int(raw_input("Please enter an integer: "))
if x < 0:
     x = 0
     print 'Negative changed to zero'
```

The `else` clause can be used without `elif` clauses. The code inside the `else` clause gets executed when the condition in the `if` statement is `False`.

```python
x = int(raw_input("Please enter an integer: "))
if x < 0:
     x = 0
     print 'Negative changed to zero'
else:
     print 'More'
```

The `elif` clause has an extra condition that, if evaluated to `True` execute their own clause. The `elif` statement is a convenient way of combining successive `if`s and `else`s. The following two programs are equivalent. Check that you agree with this.

```python
x = int(raw_input("Please enter an integer: "))
if x < 0:
     x = 0
     print 'Negative changed to zero'
elif x == 0:
    print 'Zero'
elif x == 1:
    print 'Single'
else:
     print 'More'
```

```python
x = int(raw_input("Please enter an integer: "))
if x < 0:
    x = 0
    print 'Negative changed to zero'
    else:
        if x == 0:
            print 'Zero'
        else:
            if x == 1:
                print 'Single'
            else:
                print 'More'
```

It is also possible to have an `if` with `elif`s but no `else`.

```python
x = int(raw_input("Please enter an integer: "))
if x < 0:
     x = 0
     print 'Negative changed to zero'
elif x == 0:
    print 'Zero'
elif x == 1:
    print 'Single'
```

## Example of a `for` statement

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

## Housekeeping

Add to the wiki!

Home should give a rough overview of wiki structure. Feel free to update previous lesson pages if the info fits there.

The contents of this wiki are growing. Unfortunately, this wiki does not have native search capability, but there is a [Google Chrome extension](https://chrome.google.com/webstore/detail/github-wiki-search/gdifdhnjmjaidbajhapmbcbnoocoeooc?hl=en) that lets you search GitHub wikis.

## SageMath

Python library ecosystem

Vitual machines

SageMath virtual machine

Run SageMath notebook

1. Run Sage virtual machine
2. Go out of the virtual machine
3. Open browser and go to<br>
   localhost:8080
4. Create a new notebook (or open an old one)
5. Change 'sage' to 'python' (**important!**)

Use SageMath notebook

* When you evaluate a cell, it's like pasting the cell's contents into the interpreter
* Note the underlying interpreter has one state across all cells
    * If you go back and re-evaluate cells above then the output of cells below may become stale. So try to work sequentially, and if needed, re-evaluate the whole worksheet (Actions -> Restart; Actions -> Evaluate All).
* Shift+Enter evaluates a cell and goes to the next

Getting data into the virtual machine

Quitting the virtual machine (Save state)

## Paths and files

Modules
* `import` keyword
* `os` module

Working directory

* `os.getcwd()`
* `os.chdir()`

Paths

* Forward slash `/`; backslash `\`
* Don't forget how the string backslash escapes work, which you learned in Chapter 3!

Reading and writing files

* Text files and binary files
* `open(path, mode)`
    * Returns (evaluates to) a file object. The file object will have methods, enabling you to interact with the file.
    * Modes:
        * `'r'` open text file for reading
        * `'rb'` open binary file for reading
        * `'w'` open text file for writing
        * `'wb'` open binary file for writing
    * Example: `open('test.txt', 'r')`
      (Open the text file 'test.txt' for reading, located in the current working directory.)

Using file objects for reading text files, one line at a time.

```python
fr = open('test.txt', 'r')
for line in fr:
    print line
```

```python
fr.close()
```

Carriage returns

* `'\n'`

Using file objects for writing text files, one line at a time.

```python
fw = open('test.txt', 'w')
fw.write('Hello!\n')
fw.write('Hello again!\n')
fw.close()
```

Don't forget to close files open for writing. When the Python interpreter exists, it will close all open files. However, it is good practice to close the files when you are done with them. The content is not guaranteed to be written into the file until you close it (or do other special things to it, beyond the scope of this course).

## Types

All objects have a type. The `type` function returns the type of an object. You should always keep it clear in your head what the types of the objects you're working with are.

## Homework

* Review and add to the wiki
* If you have not already done so:
    * Do tutorial up to and including 4.5 (don't go on to functions).
        * Using your new-found control flow knowledge, play around with some of the features you learned in section 3.
* Keep going with the tutorial
    * Skip Chapter 6
    * Skip 7.2.2. "Saving structured data with json" and stop
* Do at least the introductory Coding Bat problems. If you are stuck, try to think how to best express exactly where you are stuck, what you are stuck with and what you think it will look like when you understand the solution (the 'missing piece'). http://codingbat.com/python