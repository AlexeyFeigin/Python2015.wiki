After 1 hour, we are still doing Coding Bat 1.

This lesson took 3 hours.

## SageMath

Python library ecosystem

Vitual machines

SageMath virtual machine

![](http://i.imgur.com/UADTxBE.jpg)

### Setting up

#### Import the Sage-6.7.ova file into Virtual Box

* Open the file. It should say 'Import Appliance' near the top.
* Click Import. Wait for it to complete.

#### Run the SageMath virtual machine

In your Virtual Box window, you should now see something called Sage on the left hand side. Click on it to select, then click Start button at the top. Wait for it to load. At the end you should see a window with a white background.

You will need to do this every time you run the virtual machine.

#### Install extra libraries

We need to install extra libraries, in addition to the ones already inside Sage.

Make sure you are connected to the Internet. Make sure the virtual machine is in focus.

Press RightCtrl+F1.

(RightCtrl here is the Host Key. The Host Key appears at the bottom right of the virtual machine window. It may be different depending on your physical (host) machine and OS. It can be changed in the settings.)

You should see a black terminal.

Login with the username `sage`, password `sage`.

Type the following commands:

```
sage -sh
pip install --upgrade pip
pip install pandas==0.16.2 statsmodels pytest xlrd openpyxl==1.8.6
exit
```

If `pip install --upgrade pip` fails with something like

```
      Retrying (Retry(total=4, connect=None, read=None, redirect=None)) after connec
    tion broken by 'ConnectTimeoutError(<pip._vendor.requests.packages.urllib3.conne
    ction.VerifiedHTTPSConnection object at 0x034F5DB0>, 'Connection to pypi.python.
    org timed out. (connect timeout=15)')': /simple/pip/
      Retrying (Retry(total=3, connect=None, read=None, redirect=None)) after connec
    tion broken by 'ConnectTimeoutError(<pip._vendor.requests.packages.urllib3.conne
    ction.VerifiedHTTPSConnection object at 0x034F5E50>, 'Connection to pypi.python.
    org timed out. (connect timeout=15)')': /simple/pip/
      Retrying (Retry(total=2, connect=None, read=None, redirect=None)) after connec
    tion broken by 'ConnectTimeoutError(<pip._vendor.requests.packages.urllib3.conne
    ction.VerifiedHTTPSConnection object at 0x034F5F30>, 'Connection to pypi.python.
    org timed out. (connect timeout=15)')': /simple/pip/
      Retrying (Retry(total=1, connect=None, read=None, redirect=None)) after connec
    tion broken by 'ConnectTimeoutError(<pip._vendor.requests.packages.urllib3.conne
    ction.VerifiedHTTPSConnection object at 0x034F5FD0>, 'Connection to pypi.python.
    org timed out. (connect timeout=15)')': /simple/pip/
      Retrying (Retry(total=0, connect=None, read=None, redirect=None)) after connec
    tion broken by 'ConnectTimeoutError(<pip._vendor.requests.packages.urllib3.conne
    ction.VerifiedHTTPSConnection object at 0x034F5970>, 'Connection to pypi.python.
    org timed out. (connect timeout=15)')': /simple/pip/
```

try

```
pip install --upgrade --disable-pip-version-check pip
```

Look at the output of each command. Make sure there are no error messages (or at least that they don't look too severe!).

```
exit
```

Press RightCtrl+F7 to get back to the graphical interface.

#### Set up an account

Go to Settings -> Manage Users -> Add User.

Follow the prompts.

#### Creating a shared folder

Power off any virtual machines you have running.

Within VirtualBox Manager, go to Machine -> Settings -> Shared folders.

Click on the plus icon on the right.

Select Other...

Select a folder. Select Auto-mount, Make permanent. Click OK.

This folder will now be shared between the SageMath virtual machine and your machine.

### Normal usage

#### Run the SageMath Notebook

1. Run Sage virtual machine
2. Go out of the virtual machine
3. Open browser and go to<br>
   localhost:8000
3. Login
4. Create a new worksheet (or open an old one)
5. Change 'sage' to 'python' at the top (**important!**). It's between 'Data...' and 'Typeset'<br>
   (If you don't do this, thing will "kind of" work. Some things will break some of the time. Very annoying!)

#### Using the SageMath worksheet

* When you evaluate a cell, it's like pasting the cell's contents into the interpreter
* Note the underlying interpreter has one state across all cells
    * If you go back and re-evaluate cells above then the output of cells below may become stale. So try to work sequentially, and if needed, re-evaluate the whole worksheet (Actions -> Restart; Actions -> Evaluate All).
* Shift+Enter evaluates a cell and goes to the next
* Click on the left of the output to expand/collapse output (there are two expanded views and one collapsed view).
* There are buttons for saving your worksheet on the top right.
* **Note:** Every time you save your worksheet and quit, the interpreter exits. When you open the Sage worksheet again, all the cell contents are there along with their outputs, but the underlying interpreter is blank. It's usually a good idea to re-evaluate all of your cells (Actions -> Evaluate All).
* While a cell is evaluating (if it takes a while), there will be a little green rectangle below it.
  * You can interrupt the evaluation by putting your cursor into the cell and pressing Esc.
* Also note that when you edit a cell and don't evaluate it, there will be a red line next to it.

To quit the virtual machine, make sure you've saved all your worksheets, switch to the virtual machine, go to the menu: Machine -> Close -> Send shutdown signal. Or you can close the virtual machine window, and it will ask you what to do. It can also be done from the Ora cle VM VirtualBox Manager (select your Sage virtual machine on the left, right-click on it (Ctrl-click on Mac), Close -> Send shutdown signal. You can also 'Save machine state' instead of shutting down if that works for you.


## Homework

* Review and add to the wiki

* I want your comma Fibonacci exercise output to be perfect. Number, comma, space, number, comma, space, ... no comma space at the end. E.g.:

  ```
  1, 1, 2, 3, 5, 8
  ```

* ### New:
  Write a function called `str_concat` that takes a list of strings and returns all the strings in the list concatenated into one string.

  ```
  str_concat(['a', 'b', 'cd']) -> 'abcd'
  str_concat(['Hello'])        -> 'hello'
  str_concat([])               -> ''
  ```

* ### New:
  Write a function called `str_concat_comma` that takes a list of strings and returns a string of all the strings in the list concatenated into one string and connected by a comma.

  ```
  str_concat_comma(['a', 'b', 'cd']) -> 'a,b,cd'
  str_concat_comma(['Hello'])        -> 'hello'
  str_concat_comma([])               -> ''
  ```

* Do all the '1' Coding Bat problems. If you are stuck, try to think how to best express exactly where you are stuck, what you are stuck with and what you think it will look like when you understand the solution (the 'missing piece'). After a while, skip it. Occasionally keep coming back to problems you've skipped (including Fibonacci). Keep skimming tutorial Chapters 3 and 4 and the wiki, to make sure you haven't forgotten something useful. http://codingbat.com/python

* Play around with reading/writing text files.

* Write a ~~program~~ function that compares if two text files have the same contents.<sub><sub><sub>mistake_tag</sub></sub></sub>

* Write a ~~program~~ function that compares if two CSV files have the same contents.<sub><sub><sub>mistake_tag</sub></sub></sub>

* [[Commodities formatting task]].
    * This is possible without Chapter 5, but you might find things in Chapter 5 that make the solution easier.
    * Coding Bat 2 exercises may help if you get stuck.

* Tutorial Chapter 5<sub><sub><sub>mistake_tag</sub></sub></sub>

* Tutorial Chapter 7
    * Skip 7.2.2. "Saving structured data with json" and stop