## Paths and files

Paths

* Absolute and relative paths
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

Modules
* `import` keyword
* `os.path` module
* `os.path.join` function

```python
import os.path

my_dir  = 'my_directory'
my_file = 'my_file'

print os.path.join(my_dir, my_file)
```

The output will be different on Windows and Mac/Linux.

Windows:

```
my_directory\my_file
```

Mac/Linux:

```
my_directory/my_file
```

Soon, you'll be running Python inside a Linux virtual machine.

### CSV

Comma separated values (CSV) file format.

`import csv`

`csv.reader`

`csv.writer`

`csv.writer.writerow`

### File comparison program



Write a program that compares if two  files have the same contents.


## Commodities formatting task

Do the [[commodities formatting task]].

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
* Click on the left of the output to expand/collapse output

Getting data into the virtual machine

Quitting the virtual machine (Save state)

## Pandas

```python
import pandas
```

Check the version

```python
...
```

## Homework

* [[Commodities formatting task]].
* Get comfortable with using the browser Notebook interface to the SageMath virtual machine.