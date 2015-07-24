This lesson took 3 hours.

## Paths and files

Paths

* Absolute and relative paths
    * If you are going to use a relative path make sure you know where your working directory is. For example, if you are going to refer to a file just by the file name, make sure you initially run your code from a source file in the same directory as the file you want to open.
    * If you are working in the Sage Notebook, always use absolute paths.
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
    * If you do not specify a mode, `'r'` is assumed.

Using file objects for reading text files, one line at a time.

```python
fr = open('test.txt', 'r')
for line in fr:
    print line,
```

```python
fr.close()
```

Carriage returns

* `'\n'`
* To print string `s` without interpreting special characters, like `\n`, use
  
  ```python
  print repr(s)
  ```

Using file objects for writing text files, one line at a time.

```python
fw = open('test.txt', 'w')
fw.write('Hello!\n')
fw.write('Hello again!\n')
fw.close()
```

Don't forget to close files open for writing. When the Python interpreter exists, it will close all open files. However, it is good practice to close the files when you are done with them. The content is not guaranteed to be written into the file until you close it (or do other special things to it, beyond the scope of this course).

Modules<sub><sub><sub>mistake_tag</sub></sub></sub>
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


### Text files

To see the strings of each line in a file:

```python
fr = open('test.txt', 'r')
for line in fr:
    print repr(line)
```

Printing a file and copying it into another file:

```python
#fr = open('test.txt')
fr = open('test.txt', 'r')
test_lines = []
for line in fr:
    print line,
    test_lines.append(line)

print test_lines

fw = open('out.txt', 'w')
fw.write('Output\n')
for line in test_lines:
    fw.write(line)
fw.close()
```

### CSV files

Comma separated values (CSV) file format. CSV files are human-readable, but are technically binary files. CSV file can be opened in Excel (and other spreadsheet software). Many (all?) stats programs can read CSV files.

`import csv`
* Makes the `csv` module available.

`csv.reader` function
* Takes a file object argument. Returns a CSV reader object. You can iterate over it (using `for`) to get the rows of the file.

`csv.writer` function
* Takes a file object argument. Returns a CSV writer object.
* The CSV writer object will have a `writerow` method, that takes a list and writes it as a row into the CSV file.

Go to the [[commodities formatting task]] page and copy the contents of the CSV file there into a file on your machine called `commodities.csv`.

```python
import csv

fr = open('commodities.csv', 'rb')
reader = csv.reader(fr)
lines  = []
for line in reader:
    # Each line is a list of strings
    print line
```

```python
import csv

fr = open('commodities.csv', 'rb')
reader = csv.reader(fr)
lines  = []
for line in reader:
    lines.append(line)

fw = open('commodities1.csv', 'wb')
writer = csv.writer(fw)
for line in lines:
    writer.writerow(line + ['new column content!'])
fw.close()
```

## Homework

* Review and add to the wiki
* I want your comma Fibonacci exercise output to be perfect. Number, comma, space, number, comma, space, ... no comma space at the end. E.g.:

  ```
  1, 1, 2, 3, 5, 8
  ```

* Do all the '1' Coding Bat problems. If you are stuck, try to think how to best express exactly where you are stuck, what you are stuck with and what you think it will look like when you understand the solution (the 'missing piece'). After a while, skip it. Occasionally keep coming back to problems you've skipped (including Fibonacci). Keep skimming tutorial Chapters 3 and 4 and the wiki, to make sure you haven't forgotten something useful. http://codingbat.com/python

* Play around with reading/writing text files.

* Write a program that compares if two text files have the same contents.

* Write a program that compares if two CSV files have the same contents.

* [[Commodities formatting task]].
    * This is possible without Chapter 5, but you might find things in Chapter 5 that make the solution easier.

* Tutorial Chapter 5<sub><sub><sub>mistake_tag</sub></sub></sub>

* Tutorial Chapter 7
    * Skip 7.2.2. "Saving structured data with json" and stop