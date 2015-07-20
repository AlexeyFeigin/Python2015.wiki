## Commodities

Copy the following into a file.

```
Firm ID,Commodities
firm0,"diamond, bauxite, silver, mineral sands"
firm1,"copper, coal, nickel, bauxite, gold, diamond"
firm2,"iron ore, bauxite, silver, coal"
firm3,"gold, coal, diamond, bauxite"
firm4,"copper, diamond, iron ore, silver"
firm5,"bauxite, mineral sands, lead and zinc, nickel, silver"
firm6,"coal, iron ore, diamond, lead and zinc, mineral sands, bauxite, copper, nickel, gold"
firm7,"copper, lead and zinc, nickel"
firm8,"mineral sands, iron ore"
firm9,"mineral sands, nickel, bauxite, diamond, copper, iron ore, gold"
firm10,"iron ore, diamond"
firm11,"copper, lead and zinc, bauxite, diamond, iron ore, mineral sands, nickel, coal"
firm12,"lead and zinc, iron ore, diamond, coal, gold, mineral sands, silver"
firm13,"bauxite, diamond"
firm14,"silver, gold, copper, iron ore"
firm15,"iron ore, lead and zinc"
firm16,"diamond, iron ore, lead and zinc, bauxite"
firm17,"gold, diamond, iron ore, mineral sands, lead and zinc"
firm18,"silver, diamond, nickel, coal"
firm19,"copper, silver, iron ore"
firm20,"coal, silver, mineral sands, nickel, gold, copper"
firm21,"coal, copper, iron ore, nickel"
firm22,"nickel, diamond, silver"
firm23,"mineral sands, nickel, iron ore, bauxite, silver, gold, lead and zinc, copper, coal"
firm24,"silver, mineral sands, bauxite, nickel, coal"
firm25,"gold, iron ore, bauxite, mineral sands, diamond, nickel, copper, silver"
firm26,"nickel, bauxite"
firm27,"mineral sands, diamond, bauxite, gold, lead and zinc"
firm28,"lead and zinc, bauxite, coal, silver"
firm29,"iron ore, nickel, diamond, lead and zinc, mineral sands, copper, gold, coal, silver"
firm30,"copper, nickel, iron ore, mineral sands, lead and zinc, gold, coal, diamond, bauxite"
firm31,"silver, gold, bauxite, lead and zinc, copper, nickel, iron ore, diamond, coal, mineral sands"
firm32,"mineral sands, copper, diamond, bauxite, iron ore, silver, nickel, lead and zinc, gold, coal"
firm33,"iron ore, gold"
firm34,"coal, copper, lead and zinc"
firm35,"mineral sands, bauxite, silver, coal, lead and zinc"
firm36,"bauxite, coal, silver, gold, copper"
firm37,"gold, diamond, copper, lead and zinc, bauxite, coal"
firm38,"nickel, diamond, bauxite, coal, copper, mineral sands, iron ore, gold"
firm39,"nickel, bauxite, silver, lead and zinc, diamond, mineral sands, gold"
firm40,"copper, iron ore, silver, coal, mineral sands"
firm41,"mineral sands, diamond, gold, bauxite"
firm42,"nickel, iron ore, bauxite, copper"
firm43,"gold, coal, diamond, mineral sands"
firm44,"lead and zinc, mineral sands, silver, copper, bauxite, coal, iron ore, diamond, nickel"
firm45,"diamond, bauxite, gold"
firm46,"mineral sands, copper"
firm47,"coal, nickel, gold, iron ore, copper, lead and zinc, silver, mineral sands"
firm48,"iron ore, silver, copper, nickel"
firm49,"mineral sands, silver, diamond, lead and zinc, copper, bauxite, gold, coal, nickel, iron ore"
firm50,"iron ore, mineral sands, coal"
firm51,"nickel, diamond"
firm52,"gold, silver, nickel, bauxite, iron ore, copper, coal, mineral sands, lead and zinc, diamond"
firm53,"lead and zinc, mineral sands, gold"
firm54,copper
firm55,"gold, nickel"
firm56,"bauxite, gold, lead and zinc, diamond, copper, mineral sands, nickel"
firm57,"lead and zinc, copper, coal, nickel, gold, iron ore, bauxite, diamond"
firm58,"iron ore, bauxite, copper, mineral sands, coal"
firm59,"silver, diamond, iron ore, coal, bauxite"
firm60,"copper, diamond, mineral sands, iron ore, nickel"
firm61,"coal, bauxite"
firm62,"copper, iron ore"
firm63,lead and zinc
firm64,"silver, diamond, lead and zinc, coal"
firm65,copper
firm66,"lead and zinc, nickel, copper"
firm67,"silver, lead and zinc, gold, nickel, bauxite, mineral sands, diamond"
firm68,iron ore
firm69,"bauxite, lead and zinc, mineral sands, copper, coal, nickel, gold, silver, diamond"
firm70,nickel
firm71,"silver, iron ore, mineral sands, bauxite, coal, gold, diamond, nickel, lead and zinc, copper"
firm72,"mineral sands, gold, iron ore, silver, coal, lead and zinc, bauxite"
firm73,silver
firm74,"silver, mineral sands, diamond, copper"
firm75,"copper, gold, silver, mineral sands, lead and zinc, nickel, coal"
firm76,"mineral sands, diamond, lead and zinc, bauxite, coal, nickel, gold, copper, silver, iron ore"
firm77,"mineral sands, gold, nickel, iron ore, diamond"
firm78,"copper, iron ore, silver, gold"
firm79,"diamond, silver, nickel, coal, gold, mineral sands, bauxite, iron ore, copper, lead and zinc"
firm80,"bauxite, coal"
firm81,"iron ore, silver, diamond, gold, bauxite, coal"
firm82,"copper, gold, lead and zinc, coal, diamond, nickel, bauxite, silver, mineral sands, iron ore"
firm83,"lead and zinc, nickel, gold, iron ore, diamond, bauxite, mineral sands"
firm84,"coal, silver, gold, nickel, mineral sands, copper, diamond"
firm85,"nickel, bauxite, silver, iron ore, copper, coal"
firm86,"gold, silver, mineral sands, iron ore"
firm87,nickel
firm88,"diamond, bauxite, lead and zinc, mineral sands, copper, nickel, silver"
firm89,"diamond, silver, nickel, copper, lead and zinc, bauxite, mineral sands, gold, coal"
firm90,"gold, coal, silver, mineral sands, bauxite, copper, diamond, lead and zinc, iron ore"
firm91,"nickel, bauxite, lead and zinc, diamond, copper, silver, iron ore"
firm92,"nickel, iron ore, gold, copper, silver, coal, lead and zinc, mineral sands, bauxite, diamond"
firm93,"gold, iron ore, silver, mineral sands, bauxite, copper, lead and zinc, nickel, diamond, coal"
firm94,"copper, mineral sands, silver, bauxite, gold, lead and zinc"
firm95,"mineral sands, bauxite, gold, coal, copper, iron ore, silver, diamond, nickel"
firm96,"mineral sands, bauxite, iron ore"
firm97,"silver, iron ore, mineral sands, nickel, diamond, lead and zinc, copper, bauxite, gold, coal"
firm98,"copper, gold, diamond, silver, nickel, mineral sands, coal, lead and zinc"
firm99,bauxite
```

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


## Homework

* Get comfortable with using the browser Notebook interface to the SageMath virtual machine.