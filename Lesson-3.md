After X hours, we are up to ...

Add to the wiki!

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

Modules
* `import` keyword
* `os` module

`os.getcwd()`

`os.chdir()`

Paths

* Forward slash (`/`); backslash `\`
* Don't forget how the string backslash escapes work, which you learned in section 3!

Reading and writing files

* Text files and binary files
* `open(path, mode)`
  Modes:

    * `'r'` read text file
    * `'rb'` read binary file
    * `'w'` write text file
    * `'wb'` write binary file