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


### Text files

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

`csv.writer`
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

* Play around with reading/writing text files.
* Write a program that compares if two files have the same contents.
* Write a program that compares if two CSV files have the same contents.
* [[Commodities formatting task]].