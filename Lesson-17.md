## Make sure you have Aspect

Download the aspect database

From the shared drive:

\bus_grp\accounting\Databases\aspect Financial Data\aspect 2014\aspectFullFeed_20140630.zip

It's about 54MB.

Also get the two documentation files:

\bus_grp\accounting\Databases\aspect Financial Data\aspectDataFields.PDF
\bus_grp\accounting\Databases\aspect Financial Data\aspectDataGuide.pdf

Get a general understanding of what each column in each table represents and how they relate to each other. Tables to look at:

aspectASXFinancials.csv
DataItems.csv
DataItemUnits.csv

## Pulling out Aspect items

I will teach you to use the code I sent you, but you won't be able to understand how it works yet. Later, if keep learning Python, you can slowly work through the code and understand it. It may give you ideas about how to write other such programs of your own.

Review VirtualBox/Virtual machine stuff, that you have shared folders set up (Lesson 13), how to use the notebook, how to import source code into the notebook.

Review the Aspect database tables and manuals (just get an overall sense of the structure of the database).

In the Aspect Guide, pay attention to the Totals items section. These items need to be calculated manually (and the code I sent does that).

This is how you run the code. (Put in the appropriate values for the directories of where the source file is and where Aspect is. Recall [[shared folders | Lesson-13#sage-notebook-shared-folders]].)

First, make the company table file. You only need to do this once.

In a Sage notebook:

```python
import sys

MY_DIR = ...
sys.path.append(MY_DIR)

import make_coy_table

make_coy_table.ASPECT_DIR  = ...
make_coy_table.ASPECT_YEAR = 2014

make_coy_table.main()
```

For your own understanding inspect the newly created AlexCoyTable.csv in the Aspect directory. If it's not self-explanatory, you may wish to read the SPPR Database manual (the company table); the layout is similar.

You should have received a file by email called `fill.py`. Copy this file and name it `fill_yourname.py`. I've named mine `fill_alex.py`. (You'll be changing the code, but you want to keep a copy of the original.)

You should also have a template excel file, which `fill_yourname.py` needs. It's a blank table with values to be filled in.

Then, in another workbook:
```python
import sys

MY_DIR = ...
sys.path.append(MY_DIR)

import fill_alex

fill_alex.MY_DIR     = MY_DIR
fill_alex.ASPECT_DIR = ...

fill_alex.main()
```

For me, it takes about 2 minutes to run.

## Misc.

To transpose a DataFrame `df` you can use `df.T`.

```python
df = pd.read_excel(MY_DIR + '/Template for Alex.xlsx')
df.T
```

Or `df.T.head()` to inspect only the first 5 rows.