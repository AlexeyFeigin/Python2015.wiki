This class took 2 hours.

## Increasing the memory of the virtual machine

In the future, if you ever get an error message saying you are out of memory when running python in the virtual machine, you can increase the amount of memory (RAM) available to the virtual machine.

1. Shut down the Sage virtual machine instance if it is not powered off already.
2. Select the Sage virtual machine.
3. Click Settings (yellow sprocket) -> System.
4. In the Motherboard tab there is slider called Base Memory. Move this slider higher to allocate more RAM to your VM.
  [[vm-memory1.png]]
5. Click OK. Now when you run your Sage VM, it will have more RAM.


## How to check your Pandas version

[[See here | Lesson-15#check-pandas-version]].


## Pandas

(Recall [[how to use the Sage Notebook | Lesson-6#normal-usage]].)

(Recall [[how we use shared folders | Lesson-13#sage-notebook-shared-folders]].)

```python
sage: import sys

sage: # Note trailing '/'
sage: MY_DIR = '/home/alexey/python-2015/aspect-demo-1/'
sage: sys.path.append(MY_DIR)

sage: ASPECT_DIR = '/home/alexey/Aspect 2014/AspectFullFeed_20140630/'

sage: import pandas as pd

sage: df = pd.read_csv(ASPECT_DIR + 'AspectASXFinancials.csv')
sage: df

        ASXCode                Date  Itemid          Value Prelim
0           AAA  30/06/2012 0:00:00       0  20120630.0000     no
1           AAA  30/06/2012 0:00:00       7    255000.0000     no
2           AAA  30/06/2012 0:00:00      55    -10000.0000     no
3           AAA  30/06/2012 0:00:00      57     -5250.0000     no
4           AAA  30/06/2012 0:00:00      85    245000.0000     no
5           AAA  30/06/2012 0:00:00      90    245000.0000     no
6           AAA  30/06/2012 0:00:00      91         0.0000     no
7           AAA  30/06/2012 0:00:00      93    -10000.0000     no
8           AAA  30/06/2012 0:00:00     100    245000.0000     no
9           AAA  30/06/2012 0:00:00     107   -270000.0000     no
10          AAA  30/06/2012 0:00:00     301    135000.0000     no
11          AAA  30/06/2012 0:00:00     380  34535000.0000     no
12          AAA  30/06/2012 0:00:00     400  34549000.0000     no
13          AAA  30/06/2012 0:00:00     403    121000.0000     no
14          AAA  30/06/2012 0:00:00     700        68.8339     no
15          AAA  30/06/2012 0:00:00     717    690000.0000     no
16          AAA  30/06/2012 0:00:00     733        35.5100     no
17          AAA  30/06/2012 0:00:00     734        35.5100     no
18          AAA  30/06/2012 0:00:00     803    135000.0000     no
19          AAA  30/06/2012 0:00:00     820    135000.0000     no
20          AAA  30/06/2012 0:00:00     900  59625000.0000     no
21          AAA  30/06/2012 0:00:00     901 -25065000.0000     no
22          AAA  30/06/2012 0:00:00     910   -146000.0000     no
23          AAA  30/06/2012 0:00:00     920  34414000.0000     no
24          AAA  30/06/2012 0:00:00     950  34549000.0000     no
25          AAA  30/06/2012 0:00:00     960  34549000.0000     no
26          AAA  30/06/2012 0:00:00     975  34549000.0000     no
27          AAA  30/06/2012 0:00:00    1043  20121003.0000     no
28          AAA  30/06/2012 0:00:00    1085        12.0000     no
29          AAA  30/06/2012 0:00:00    1140    690000.0000     no

...         ...                 ...     ...            ...    ...

8207896     ZYL  30/12/2006 0:00:00    9170         0.0000     no
8207897     ZYL  30/12/2006 0:00:00    9175         0.0000     no
8207898     ZYL  30/12/2006 0:00:00    9180         0.0000     no
8207899     ZYL  30/12/2006 0:00:00    9200     -6579.0000     no
8207900     ZYL  30/12/2006 0:00:00    9205    328626.0000     no
8207901     ZYL  30/12/2006 0:00:00    9210         0.0000     no
8207902     ZYL  30/12/2006 0:00:00    9215         0.0000     no
8207903     ZYL  30/12/2006 0:00:00    9217         0.0000     no
8207904     ZYL  30/12/2006 0:00:00    9220         0.0000     no
8207905     ZYL  30/12/2006 0:00:00    9300    328626.0000     no
8207906     ZYL  30/12/2006 0:00:00    9350  -1136762.0000     no
8207907     ZYL  30/12/2006 0:00:00    9355   1999671.0000     no
8207908     ZYL  30/12/2006 0:00:00    9360         0.0000     no
8207909     ZYL  30/12/2006 0:00:00    9365         0.0000     no
8207910     ZYL  30/12/2006 0:00:00    9370    862909.0000     no
8207911     ZYL  30/12/2006 0:00:00    9500  96902582.0000     no
8207912     ZYL  30/12/2006 0:00:00    9510  89041873.0000     no
8207913     ZYL  30/12/2006 0:00:00    9520  89041873.0000     no
8207914     ZYL  30/12/2006 0:00:00    9530         1.3300     no
8207915     ZYL  30/12/2006 0:00:00    9540         1.3331     no
8207916     ZYL  30/12/2006 0:00:00   13010        -3.7857     no
8207917     ZYL  30/12/2006 0:00:00   13020        -3.8140     no
8207918     ZYL  30/12/2006 0:00:00   13030        -3.3976     no
8207919     ZYL  30/12/2006 0:00:00   13040        -1.6469     no
8207920     ZYL  30/12/2006 0:00:00   13050        -1.2189     no
8207921     ZYL  30/12/2006 0:00:00   13130         1.0578     no
8207922     ZYL  30/12/2006 0:00:00   13140         0.3587     no
8207923     ZYL  30/12/2006 0:00:00   13150        -0.6680     no
8207924     ZYL  30/12/2006 0:00:00   13160        25.3649     no
8207925     ZYL  30/12/2006 0:00:00   13170         4.4730     no

[8207926 rows x 5 columns]

sage: # Get a shorter output (just the first 5 rows):
sage: df.head()

  ASXCode                Date  Itemid     Value Prelim
0     AAA  30/06/2012 0:00:00       0  20120630     no
1     AAA  30/06/2012 0:00:00       7    255000     no
2     AAA  30/06/2012 0:00:00      55    -10000     no
3     AAA  30/06/2012 0:00:00      57     -5250     no
4     AAA  30/06/2012 0:00:00      85    245000     no

sage: # Or pass an argument to head of how many rows you want:
sage: df.head(10)

  ASXCode                Date  Itemid     Value Prelim
0     AAA  30/06/2012 0:00:00       0  20120630     no
1     AAA  30/06/2012 0:00:00       7    255000     no
2     AAA  30/06/2012 0:00:00      55    -10000     no
3     AAA  30/06/2012 0:00:00      57     -5250     no
4     AAA  30/06/2012 0:00:00      85    245000     no
5     AAA  30/06/2012 0:00:00      90    245000     no
6     AAA  30/06/2012 0:00:00      91         0     no
7     AAA  30/06/2012 0:00:00      93    -10000     no
8     AAA  30/06/2012 0:00:00     100    245000     no
9     AAA  30/06/2012 0:00:00     107   -270000     no

sage: # We can also view only selected columns like this
sage: # <DataFrame>[<list of column names>]
sage: df[['ASXCode', 'Itemid']].head()

  ASXCode  Itemid
0     AAA       0
1     AAA       7
2     AAA      55
3     AAA      57
4     AAA      85

sage: # Saving a DataFrame to CSV.
sage: # Let's create a smaller DataFrame, and then save it.
sage: df_AAA = df[(df['ASXCode'] == 'AAA') & (df['Itemid'] < 100)]
sage: df_AAA

  ASXCode                Date  Itemid     Value Prelim
0     AAA  30/06/2012 0:00:00       0  20120630     no
1     AAA  30/06/2012 0:00:00       7    255000     no
2     AAA  30/06/2012 0:00:00      55    -10000     no
3     AAA  30/06/2012 0:00:00      57     -5250     no
4     AAA  30/06/2012 0:00:00      85    245000     no
5     AAA  30/06/2012 0:00:00      90    245000     no
6     AAA  30/06/2012 0:00:00      91         0     no
7     AAA  30/06/2012 0:00:00      93    -10000     no

sage: # Save your DataFrame as a CSV file:
sage: df_AAA.to_csv(MY_DIR + 'AspectFin_AAA_01.csv')
sage: # You can now open that file in Excel.
sage: # CAREFUL NOT TO ACCIDENTALLY OVERWRITE AN EXISTING FILE!
sage: # (Backup regularly.)

sage: # You can create your own columns like this
sage: # <DataFrame>[<new column name>] = <Series>
sage: series = df['Value']
sage: df['Value2'] = series
sage: df.head()

  ASXCode                Date  Itemid     Value Prelim    Value2
0     AAA  30/06/2012 0:00:00       0  20120630     no  20120630
1     AAA  30/06/2012 0:00:00       7    255000     no    255000
2     AAA  30/06/2012 0:00:00      55    -10000     no    -10000
3     AAA  30/06/2012 0:00:00      57     -5250     no     -5250
4     AAA  30/06/2012 0:00:00      85    245000     no    245000

sage: series.head()

0    20120630
1      255000
2      -10000
3       -5250
4      245000
Name: Value, dtype: float64

sage: # We can also perform add, subtract, multiply and divide
sage: # to a Series with a number.
sage: # This will give us a new Series with the operatin applied
sage: # to every element.
sage: series2 = series * 2
sage: series2.head()

0    40241260
1      510000
2      -20000
3      -10500
4      490000
Name: Value, dtype: float64

sage: # The old series is still available.
sage: series.head()

0    20120630
1      255000
2      -10000
3       -5250
4      245000
Name: Value, dtype: float64

sage: # We can overwrite a column buy assigning over it.
sage: df['Value2'] = series2
sage: df.head()

  ASXCode                Date  Itemid     Value Prelim    Value2
0     AAA  30/06/2012 0:00:00       0  20120630     no  40241260
1     AAA  30/06/2012 0:00:00       7    255000     no    510000
2     AAA  30/06/2012 0:00:00      55    -10000     no    -20000
3     AAA  30/06/2012 0:00:00      57     -5250     no    -10500
4     AAA  30/06/2012 0:00:00      85    245000     no    490000

sage: # (The old values of df['Value2'] were destroyed.)
sage: # We could have done that "in one go":
sage: df['Value2'] = df['Value'] * 2
sage: df.head()

  ASXCode                Date  Itemid     Value Prelim    Value2
0     AAA  30/06/2012 0:00:00       0  20120630     no  40241260
1     AAA  30/06/2012 0:00:00       7    255000     no    510000
2     AAA  30/06/2012 0:00:00      55    -10000     no    -20000
3     AAA  30/06/2012 0:00:00      57     -5250     no    -10500
4     AAA  30/06/2012 0:00:00      85    245000     no    490000

sage: # We can access individual elements of a Series by index,
sage: # like we can with a list.
sage: df['Value2'][0]

40241260.0

sage: # Right now df['Date'] is a Series of strings
sage: type(df['Date'])

<class 'pandas.core.series.Series'>

sage: type(df['Date'][0])

<type 'str'>

sage: # Let's convert it to pandas datetime objects, so that we can easily
sage: # make comparisons between dates.
sage: # While the dates are strings comparisons like < don't work the way
sage: # we want.
sage: (df['Date'][0], df['Date'][1000])

('30/06/2012 0:00:00', '30/12/1997 0:00:00')

sage: df['Date'][0] < df['Date'][1000]

True

sage: # Not what we want.

sage: # We want to convert them to datetime objects.
sage: # First, a bit about strings.
sage: # You can split a string on whitespace
sage: # <string>.split() -> list of strings
sage: 'Hello world!'.split()

['Hello', 'world!']

sage: 'a b    c'.split()

['a', 'b', 'c']

sage: '30/06/2012 0:00:00'.split()

['30/06/2012', '0:00:00']

sage: # We want that first part of the date.
sage: '30/06/2012 0:00:00'.split()[0]

'30/06/2012'

sage: # Now we want to do that to every date in the series.
sage: dates = df['Date'].copy()
sage: for i in range(len(dates)):
...       dates[i] = df['Date'][i].split()[0]
sage: dates.head()

???

sage: # That takes a really long time!
sage: # You can go to the top of the sheet and click "Interrupt" in the menu.
sage: # Or click on the cell and press Esc.
sage: # I did, after a minute or so.

sage: # There is a faster way of doing it.
sage: # First we want a function
sage: # that does the operation we want to one element.
sage: def f(str_date_time):
...       return str_date_time.split()[0]
...       
sage: f('30/06/2012 0:00:00')

'30/06/2012'

sage: # Then we use <Series>.apply(<function>) to apply this function to
sage: # every element in the Series (returning a new series).
sage: dates = df['Date'].apply(f)
sage: dates.head()

0    30/06/2012
1    30/06/2012
2    30/06/2012
3    30/06/2012
4    30/06/2012
Name: Date, dtype: object

sage: # Now convert them to pandas datetime objects.
sage: dates = pd.to_datetime(dates, format='%d/%m/%Y')
sage: dates.head()

0   2012-06-30
1   2012-06-30
2   2012-06-30
3   2012-06-30
4   2012-06-30
Name: Date, dtype: datetime64[ns]

sage: # This took about 30s for me...

sage: # Now replace the string dates in the DataFrame
sage: # with our datetime objects.
sage: df['Date'] = dates
sage: df.head()

  ASXCode       Date  Itemid     Value Prelim    Value2
0     AAA 2012-06-30       0  20120630     no  40241260
1     AAA 2012-06-30       7    255000     no    510000
2     AAA 2012-06-30      55    -10000     no    -20000
3     AAA 2012-06-30      57     -5250     no    -10500
4     AAA 2012-06-30      85    245000     no    490000

sage: # Date now can be compared properly. 
sage: (df['Date'][0], df['Date'][1000])

(Timestamp('2012-06-30 00:00:00'), Timestamp('1997-12-30 00:00:00'))

sage: df['Date'][0] < df['Date'][1000]

False

sage: # So that we don't have to do that date conversion every time,
sage: # we can save the DataFrame. Not in CSV format, but in
sage: # pandas format.

sage: # But first, let's get rid of that 'Value2' column.
sage: df.drop('Value2', axis=1, inplace=True)
sage: df.head()

  ASXCode       Date  Itemid     Value Prelim
0     AAA 2012-06-30       0  20120630     no
1     AAA 2012-06-30       7    255000     no
2     AAA 2012-06-30      55    -10000     no
3     AAA 2012-06-30      57     -5250     no
4     AAA 2012-06-30      85    245000     no

sage: # 'Value2' was the name of the column to be dropped,
sage: # axis=1 told pandas that we want to drop a column (not a row),
sage: # inplace=True told pandas to modify the DataFrame
sage: #     instead of creating a copy with the column dropped
sage: #     and returning it.

sage: # Now save our DateFrame:
sage: df.to_pickle(MY_DIR + 'AspectASXFinancials.df')
sage: # This saves the pandas object as it is in memory
sage: # (not in text, as with CSV).
sage: # We can later load it with
sage: # df = pd.read_pickle(MY_DIR + 'AspectASXFinancials.df')

sage: # Now we move on to merging two DataFrames
sage: df_items = pd.read_csv(ASPECT_DIR + 'DataItems.csv')
sage: df_items.head()

   Groupid  Classid  Itemid Unit                    ItemDescription  Indus  \
0        1        1     400    d                               Cash    NaN   
1        1        1     401    d                  Security Deposits    NaN   
2        1        1     402    d                Money at Short Call    NaN   
3        1        1     403    d          Trade Debtors/receivables    NaN   
4        1        1     404    d  Less Provision for Doubtful Debts    NaN   

   Bank  Insur  PropInvest  
0   NaN    NaN         NaN  
1   NaN    NaN         NaN  
2   NaN    NaN         NaN  
3   NaN    NaN         NaN  
4   NaN    NaN         NaN  

sage: # Recall the relationship between the tables
sage: # AspectASXFinancials and DataItems.
sage: # Suppose we wish to include the Unit column in the AspectASXFinancials
sage: # tables, so that it shows the correct unit depending on Itemid.
sage: df_merged = pd.merge(df, df_items[['Itemid', 'Unit']], how='left',
...                        on='Itemid', sort=False)
sage: df_merged.head()

  ASXCode       Date  Itemid     Value Prelim Unit
0     AAA 2012-06-30       0  20120630     no   da
1     AAA 2012-06-30       7    255000     no    d
2     AAA 2012-06-30      55    -10000     no    d
3     AAA 2012-06-30      57     -5250     no    d
4     AAA 2012-06-30      85    245000     no    d

sage: # Note the new 'Unit' column.
sage: # df was the left DataFrame,
sage: # df_items[['Itemid', 'Unit']] was the right DataFrame,
sage: # how='left' meant that we were going through each row on the left,
sage: #     and looking for a corresponding match in Itemid on the right,
sage: #     (so not all rows on the right necessarily have to be merged in,
sage: #      but all rows on the left have to be merged in;
sage: #      there are in fact Itemids in df_items that do no occur in df),
sage: # on='Itemid' meant that we are merging the two tables where rows
sage: #     have 'Itemid' equal,
sage: # sort='False' meant that should not subsequently sort the DataFrame
sage: #     by 'Itemid'.

sage: # We can see where 'Unit' in row 0 of df_merged (da) came from.
sage: # 'Itemid' there is equal to 0.
sage: df_items[df_items['Itemid'] == 0]

     Groupid  Classid  Itemid Unit        ItemDescription  Indus  Bank  Insur  \
326        6       11       0   da  Balance Date (actual)    NaN   NaN    NaN   

     PropInvest  
326         NaN  

sage: # We can see 'Unit' is da.

sage: # Similarly,
sage: # we can see where 'Unit' in row 1 of df_merged (d) came from.
sage: # 'Itemid' there is equal to 7.
sage: df_items[df_items['Itemid'] == 7]

     Groupid  Classid  Itemid Unit        ItemDescription  Indus  Bank  Insur  \
386        7       20       7    d  Gross Interest Income    NaN   NaN    NaN   

     PropInvest  
386         NaN  

sage: # We can see 'Unit' is d.
```

---

We are now on [[Hiatus | Hiatus-(September)]].

## Homework

* Review and add to the wiki

* I want your comma Fibonacci exercise output to be perfect. Number, comma, space, number, comma, space, ... no comma space at the end. E.g.:

  ```
  1, 1, 2, 3, 5, 8
  ```

  * There are at least 3 different ways of solving this problem. For an extra challenge, see if you can figure them all out.

* Write a function called `str_split_comma` that takes a string, breaks it up into pieces at commas (removing the commas), and returns a list of the pieces.

    ```
    str_split_comma('one,two,three') -> ['one', 'two', 'three']
    str_split_comma('a,bc')          -> ['a', 'bc']
    str_split_comma('Fred,,,Glenda') -> ['Fred', '', '', 'Glenda']
    str_split_comma(',')             -> ['', '']
    str_split_comma('')              -> ['']
    ```

* Play around with reading/writing text files.

* Write a function that compares if two text files have the same contents.

* Write a function that compares if two CSV files have the same contents.

* [[Commodities formatting task]].
    * This is possible without Chapter 5, but you might find things in Chapter 5 that make the solution easier.
    * [[Coding Bat 2|http://codingbat.com/python]] exercises may help if you get stuck.

* Tutorial sections 5.1 (before 5.1.1), 5.2, 5.3, 5.5 and 5.6 (5.7 and 5.8 are useful too)
    * Fred likes strawberry ice cream.<br>
      Sarah likes chocolate ice cream.<br>
      Jack likes vanilla ice cream.<br>
      Christine likes coconut ice cream.<br>
      Veronica likes mint ice cream.<br>

      Write a function called `favourite_ice_cream` that takes a string containing one of the above names and returns that person's favourite ice cream flavour.

    * Write a function called `freq_letters` that takes a string and returns a table of the letters of the alphabet in alphabetical order which occur in the string together with the number of times each letter occurs. Case should be ignored. For example, when given then string 'ThiS is String with Upper and lower case Letters', the function would return a string which when printed would look like this:

      ```
a  2
c  1
d  1
e  5
g  1
h  2
i  4
l  2
n  2
o  1
p  2
r  4
s  5
t  5
u  1
w  2
```

* Tutorial Chapter 7
    * Skip 7.2.2. "Saving structured data with json" and stop

### For those who want to go ahead with databases

* Read the [[Pandas 10 minute introduction | http://pandas.pydata.org/pandas-docs/version/0.16.2/10min.html]]. The learning curve is probably too steep, but get as far as you and ask questions.