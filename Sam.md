## Installing Python

Here are things you can all do before next week:

Get a GitHub account.
https://github.com/

Put your FirstnameLastname as your username when you sign up.

Install Python2.7 on your machine.

https://www.python.org/downloads/

Click on Download Python 2.7.10

Install on your machine. 

Download and install VirtualBox.

Download SageMath (see separate sections on the Wiki for how to install it)

Import 'ova' file into the VM

sagevm login: sage
password: sage

Refer to Lesson X for instructions

## Things to learn

1. Reading from and writing to CSV files in Python
2. Manipulating Excel files and cleaning up data so you can use it

## Class Notes

% returns the remainder of a division

Functions

A function is a piece of code that you will be calling upon repeatedly.

def word() creates a function called word
The argument is contained in parentheses ()
def print(a + b) will print a + b

## CodingBat Warmup 1: pos_neg

Given 2 int values, return True if one is negative and one is positive. Except if the parameter "negative" is True, then return True only if both are negative. 

Can you explain why code (2) works but code (1) does not?

Hint: Consider the difference between ```None``` and ```False```.

Is your code missing an ```elif``` condition? Try writing out **all** possible combinations.

Code (1)

```python
def pos_neg(a, b, negative):
  if negative:
    if a < 0 and b < 0:
      return True
  else:
    if a < 0 and b > 0:
      return True
    elif a > 0 and b < 0:
      return True
```

Code (2)

``` Python
def pos_neg(a, b, negative):
  if negative:
    return (a < 0 and b < 0)
  else:
    return ((a < 0 and b > 0) or (a > 0 and b < 0))
```


## CodingBat List-1: sum3

Given an array of ints length 3, return the sum of all the elements.

```Python
def sum3(nums):
  if len(nums) == 3:
    return nums[0] + nums[1] + nums[2]
```

This code gives the correct answer, but is there a way to create a loop that returns the sum of an array of ints of length n?

## Lesson 9 Homework

```Python
def str_concat(str1, str2, str3):
     str_concat = str1 + str2 + str3
     return str_concat
concat = str_concat('a', 'b', 'cd')
print concat
```

```Python
def str_concat_comma(str1, str2, str3):
    str_concat_comma = str1 + ', ' + str2 + ', ' + str3
    return str_concat_comma
concat_comma = str_concat_comma('a', 'b', 'cd')
print concat_comma
```

## Lesson 17 (Aspect), 4 & 5 Nov 2015

What we did today:

* Installed extra Sage libraries (refer to Lesson 6)
* Set up shared folders for use with Sage (refer to Lesson 13)
* Completed Lesson 17, ran make_coy_table.py and fill.py in Sage

Notes

* MY_DIR refers to the directory the Python code is located in
If the shared folder on your computer is called 'Shared Folder', the folder name in Sage will be 'sf_Shared_Folder'

* List contents of a directory:

```Python
import os

os.listdir('/media')
```

* Other comments:
RightCTRL + F1 to switch from Sage to the command line
RightCTRL + F7 to switch from the command line back to Sage

* Data source: AspectASXFinancials.csv  

Structure
ASXCode
Date
ItemId
Value ($)
Prelim (Y/N)

* Parts of the Aspect code to change:  

1) Extra wanted variables  
EXTRA_VARS - modify to include variable names

2) Years in your sample  
DATES_OF_TICKERS

3) Variable descriptions (data frame)  
df_var_descs = pd.DataFrame

* Parts of the Aspect code that don't really need to be changed:

1) Company table  
get_coy_table refers to AlexCoyTable.csv

2) Companies with more than one name/ticker change  
get_df_tickers

* Totals

DataItems.csv - Aspect fields  

GroupId
ClassId
ItemId
Unit
ItemDescription
Indus
Bank
Insur
PropInvest

DataGroup.csv - high level balance sheet and P&L categories  

GroupId
GroupDescription
ShortName

TotalsItems_Mapping - Aspect mapping of individual accounts to balance sheet and P&L categories  

TotalId
TotalDescription
ItemId
ItemDescription

* Example 1: get_ACCUM_LOSSES  

The Aspect ShortName and the ItemDescription in your code must be exactly the same as the Aspect table.

* Example 2: Dividends from Associates (refer to AspectDataGuide.pdf)  

GroupId - 8  
GroupDescription - Cash Flow  
ClassId - 30  
ClassDescription - CFO  
ItemId - 1130  
ItemDescription - Dividends from Associates  

Add DIVIDENDS_FROM_ASSOC to EXTRA_VARS  

* Example 3: Totals  

5000 Total Inventories  

GroupId 1  
GroupDescription 'Balance Sheet - Current Assets' (BS_CA)  

* Ticker changes  

range(2009,2004,-1) --> 2009, 2008, 2007, 2006, 2005  
range(2010,2015) --> 2010, 2011, 2012, 2013, 2014  
range(2004,1999,-1) --> 2004, 2003, 2002, 2001, 2000  

The sample period here is 2005 to 2009. However, we still need to check the periods before and after the sample period for any ticker changes.  

If the program finds a ticker in a year, it stops. The program starts with 2009 and works backwards.
If it can't find a ticker in the period 2005 to 2009, maybe the ticker was changed in a later year. Start with 2010 and go forwards. If it still can't find a ticker, maybe the ticker was changed in an earlier year. Start with 2005 and work backwards.

* It is worth creating another Aspect directory with a smaller file for testing purposes so you don't have to run the program for the entire database every time, as this takes time. Have one folder for the 'real' data and one folder for the 'test' data so you can test the program for one company before running it for the entire database.

* Refer to Lessons 15 & 16 - Filtering Data.

## Installing Jupyter Notebook

```Python
pip install --upgrade pip
pip install jupyter
jupyter notebook
```

http://localhost:8888

## Python libraries to install

pyodbc is an an open source Python module that makes accessing ODBC databases simple.

Installation instructions:

```Python
pip install pyodbc
pip install sqlalchemy
```