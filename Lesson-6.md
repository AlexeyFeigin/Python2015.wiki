After 1 hour, we are still doing Coding Bat 1.

## SageMath

Python library ecosystem

Vitual machines

SageMath virtual machine

Import the Sage-6.7.ova file into Virtual Box:

* Open the file. It should say Import Appliance 
* 

#### Install extra libraries

Make sure you are connected to the Internet.

Load the SageMath virtual machine (and keep it in focus).

Press RightCtrl+F1.

You should see a black terminal.

Login with the username `sage`, password `sage`.

Type the following commands:

```
sage -sh
pip install --upgrade pip
pip install pandas statsmodels pytest
exit
```

```
exit
```

Press RightCtrl+F7 to get back to the graphical interface.

### Set up an account

Go to Settings -> Manage Users -> Add User.

Follow the prompts.

### Normal usage

Run SageMath notebook

1. Run Sage virtual machine
2. Go out of the virtual machine
3. Open browser and go to<br>
   localhost:8000
3. Login
4. Create a new notebook (or open an old one)
5. Change 'sage' to 'python' (**important!**)

Use SageMath notebook

* When you evaluate a cell, it's like pasting the cell's contents into the interpreter
* Note the underlying interpreter has one state across all cells
    * If you go back and re-evaluate cells above then the output of cells below may become stale. So try to work sequentially, and if needed, re-evaluate the whole worksheet (Actions -> Restart; Actions -> Evaluate All).
* Shift+Enter evaluates a cell and goes to the next
* Click on the left of the output to expand/collapse output

Getting data into the virtual machine

Quitting the virtual machine (Send shutdown signal)

