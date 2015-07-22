## SageMath

Python library ecosystem

Vitual machines

SageMath virtual machine

### First time (setting up)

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

## Pandas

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

### Using Pandas

```python
import pandas as pd
```

Check the version

```python
print pd.__version___
```

Should be 16.2. That means that when you look up documentation for pandas online, make sure you are looking at version 16.2.

## CRD

Inspecting the CRD.

### Unzipping files

```python
import gzip

gzip.open(filename)
```

## Regression

Example:

```python
>>> import pandas as pd
>>> import statsmodels.formula.api as sm
>>> df = pd.DataFrame({"A": [10,20,30,40,50], "B": [20, 30, 10, 40, 50], "C": [32, 234, 23, 23, 42523]})
>>> result = sm.ols(formula="A ~ B + C", data=df).fit()
>>> print result.params
Intercept    14.952480
B             0.401182
C             0.000352
dtype: float64
>>> print result.summary()
                            OLS Regression Results                            
==============================================================================
Dep. Variable:                      A   R-squared:                       0.579
Model:                            OLS   Adj. R-squared:                  0.158
Method:                 Least Squares   F-statistic:                     1.375
Date:                Thu, 14 Nov 2013   Prob (F-statistic):              0.421
Time:                        20:04:30   Log-Likelihood:                -18.178
No. Observations:                   5   AIC:                             42.36
Df Residuals:                       2   BIC:                             41.19
Df Model:                           2                                         
==============================================================================
                 coef    std err          t      P>|t|      [95.0% Conf. Int.]
------------------------------------------------------------------------------
Intercept     14.9525     17.764      0.842      0.489       -61.481    91.386
B              0.4012      0.650      0.617      0.600        -2.394     3.197
C              0.0004      0.001      0.650      0.583        -0.002     0.003
==============================================================================
Omnibus:                          nan   Durbin-Watson:                   1.061
Prob(Omnibus):                    nan   Jarque-Bera (JB):                0.498
Skew:                          -0.123   Prob(JB):                        0.780
Kurtosis:                       1.474   Cond. No.                     5.21e+04
==============================================================================

Warnings:
[1] The condition number is large, 5.21e+04. This might indicate that there are
strong multicollinearity or other numerical problems.
```

## Homework

* Get comfortable with using the browser Notebook interface to the SageMath virtual machine.