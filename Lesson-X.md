## CRD

Inspecting the CRD.

### Unzipping files

```python
import gzip

gzip.open(filename)
```


## SageMath

Python library ecosystem

Vitual machines

SageMath virtual machine

### First time (setting up)

#### Change password

Press RightCtrl+F1.

You should see a black terminal.

Login with the username `root`, password `sage`.

Change the passwords:

`passwd root`

(Follow the prompts.)

`passwd sage`

(Follow the prompts.)

```
su sage
cd
```

#### Install pandas

Make sure you are connected to the internet and type the following commands:

```
sage -sh
pip install --upgrade pip
pip install pandas
exit
```

#### Get out of the terminal

```
exit
```

Press RightCtrl+F7.

#### Set up an account

Go to Settings -> Manage Users -> Add User.

Follow the prompts.

### Normal usage

Run SageMath notebook

1. Run Sage virtual machine
2. Go out of the virtual machine
3. Open browser and go to<br>
   localhost:8000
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

## Pandas

### Using Pandas

```python
import pandas
```

Check the version

```python
print pandas.__version___
```

Should be 16.2. That means that when you look up documentation for pandas online, make sure you are looking at version 16.2.

## Homework

* Get comfortable with using the browser Notebook interface to the SageMath virtual machine.