This class took 2 hours.

## Check Pandas version

(This section added during Lesson 16.)

(This will only work in the Sage Notebook. The standard interpreter does not include pandas.)

```python
import pandas as pd

print pd.__version__
```

Should be 16.2. That means that when you look up [[documentation for pandas | http://pandas.pydata.org/pandas-docs/version/0.16.2/]] online, make sure you are looking at version 16.2.

In this course everyone installed the same thing at the same time, so we all should have version 16.2. But if you install again in a few months or years, the version may change, so be aware.


## Pandas basics

(Review how to use the [[Sage Notebook | Lesson-6#normal-usage]]. Remember the stuff about [[using shared folders from the Sage Notebook | Lesson-13#sage-notebook-shared-folders]].)

```python
sage: # This is for being able to import your source file from 
sage: # your shared directory where you keep your code.
sage: # We don't import a source file here, but get used to having this at
sage: # the top of every worksheet. Any non-trivial work,
sage: # rather than playing around,
sage: # should go into a source file that you import into the notebook.
sage: import sys
sage: # For you, this will be '/media/<something>'
sage: # Note trailing '/'
sage: MY_DIR = '/home/alexey/python-2015/aspect-demo-1/'
sage: sys.path.append(MY_DIR)

sage: # This is the directory where Aspect is kept
sage: # (from the perspective of the VM).
sage: # For you, it will be '/media/<something>/'
sage: ASPECT_DIR = '/home/alexey/Aspect 2014/AspectFullFeed_20140630/'

sage: # Making Pandas functionality available
sage: import pandas as pd

sage: # If some directory stuff doesn't work, you can use os.listdir
sage: # to list all the files and directories in a path
sage: # as the VM sees them.
saeg: # Here, I'm listing the Aspect directory.
sage: import os
sage: os.listdir(ASPECT_DIR)

['.~lock.DataItemUnits.csv#',
 'AccountingClass.csv',
 'DataItems.csv',
 'AspectASXFinancials_interim.csv',
 'MasterCompanyincRegistry.csv',
 'tblCountryMap.csv',
 'AspectASXFinancials.head.csv',
 'TotalsItems_Definitions.csv',
 'ASXCodeChanges.csv',
 'DataItemUnits.csv',
 'DataGroup.csv',
 'AspectASXFinancials.csv',
 'TotalsItems_Mapping.csv']

sage: # Read an Aspect CSV file into pandas DataFrame.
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

sage: type(df)

<class 'pandas.core.frame.DataFrame'>

sage: # Getting a Series (column) object within the DataFrame.
sage: # In the output,
sage: # the numbers on the left are the indices of the values,
sage: # and on the right are the values of the Series.
sage: df['Itemid']

0              0
1              7
2             55
3             57
4             85
5             90
6             91
7             93
8            100
9            107
10           301
11           380
12           400
13           403
14           700
15           717
16           733
17           734
18           803
19           820
20           900
21           901
22           910
23           920
24           950
25           960
26           975
27          1043
28          1085
29          1140
           ...  
8207896     9170
8207897     9175
8207898     9180
8207899     9200
8207900     9205
8207901     9210
8207902     9215
8207903     9217
8207904     9220
8207905     9300
8207906     9350
8207907     9355
8207908     9360
8207909     9365
8207910     9370
8207911     9500
8207912     9510
8207913     9520
8207914     9530
8207915     9540
8207916    13010
8207917    13020
8207918    13030
8207919    13040
8207920    13050
8207921    13130
8207922    13140
8207923    13150
8207924    13160
8207925    13170
Name: Itemid, dtype: int64

sage: # Another example of accessing a Series.
sage: df['ASXCode'] 

0          AAA
1          AAA
2          AAA
3          AAA
4          AAA
5          AAA
6          AAA
7          AAA
8          AAA
9          AAA
10         AAA
11         AAA
12         AAA
13         AAA
14         AAA
15         AAA
16         AAA
17         AAA
18         AAA
19         AAA
20         AAA
21         AAA
22         AAA
23         AAA
24         AAA
25         AAA
26         AAA
27         AAA
28         AAA
29         AAA
          ... 
8207896    ZYL
8207897    ZYL
8207898    ZYL
8207899    ZYL
8207900    ZYL
8207901    ZYL
8207902    ZYL
8207903    ZYL
8207904    ZYL
8207905    ZYL
8207906    ZYL
8207907    ZYL
8207908    ZYL
8207909    ZYL
8207910    ZYL
8207911    ZYL
8207912    ZYL
8207913    ZYL
8207914    ZYL
8207915    ZYL
8207916    ZYL
8207917    ZYL
8207918    ZYL
8207919    ZYL
8207920    ZYL
8207921    ZYL
8207922    ZYL
8207923    ZYL
8207924    ZYL
8207925    ZYL
Name: ASXCode, dtype: object

sage: type(df['ASXCode'])

<class 'pandas.core.series.Series'>

sage: # Creating a Series of bool (True/False) values.
sage: df['Itemid'] == 400

0          False
1          False
2          False
3          False
4          False
5          False
6          False
7          False
8          False
9          False
10         False
11         False
12          True
13         False
14         False
15         False
16         False
17         False
18         False
19         False
20         False
21         False
22         False
23         False
24         False
25         False
26         False
27         False
28         False
29         False
           ...  
8207896    False
8207897    False
8207898    False
8207899    False
8207900    False
8207901    False
8207902    False
8207903    False
8207904    False
8207905    False
8207906    False
8207907    False
8207908    False
8207909    False
8207910    False
8207911    False
8207912    False
8207913    False
8207914    False
8207915    False
8207916    False
8207917    False
8207918    False
8207919    False
8207920    False
8207921    False
8207922    False
8207923    False
8207924    False
8207925    False
Name: Itemid, dtype: bool

sage: # Assigning the Series of bool to a variable
sage: filter_series = df['Itemid'] == 400
sage: filter_series

0          False
1          False
2          False
3          False
4          False
5          False
6          False
7          False
8          False
9          False
10         False
11         False
12          True
13         False
14         False
15         False
16         False
17         False
18         False
19         False
20         False
21         False
22         False
23         False
24         False
25         False
26         False
27         False
28         False
29         False
           ...  
8207896    False
8207897    False
8207898    False
8207899    False
8207900    False
8207901    False
8207902    False
8207903    False
8207904    False
8207905    False
8207906    False
8207907    False
8207908    False
8207909    False
8207910    False
8207911    False
8207912    False
8207913    False
8207914    False
8207915    False
8207916    False
8207917    False
8207918    False
8207919    False
8207920    False
8207921    False
8207922    False
8207923    False
8207924    False
8207925    False
Name: Itemid, dtype: bool

sage: # Filtering the DataFrame by a Series of bool.
sage: # Note in the output: All the Itemid values are 400
sage: # (where filter_series is True).
sage: # Note the indices of the rows on the left indicate row placement
sage: # in the original dataset.
sage: df[filter_series]

        ASXCode                Date  Itemid     Value Prelim
12          AAA  30/06/2012 0:00:00     400  34549000     no
165        AAA1  30/12/1993 0:00:00     400    315000     no
367        AAA1  30/12/1994 0:00:00     400    110000     no
577        AAA1  30/12/1995 0:00:00     400    473000     no
786        AAA1  30/12/1996 0:00:00     400   6997000     no
998        AAA1  30/12/1997 0:00:00     400  14442000     no
1213       AAA1  30/12/1998 0:00:00     400   5872000     no
1410        AAB  30/06/2003 0:00:00     400     17564     no
1562        AAB  30/06/2004 0:00:00     400    206000     no
1728        AAC  30/03/2013 0:00:00     400   7414000     no
1956        AAC  30/03/2014 0:00:00     400  16778000     no
2351        AAC  30/06/2002 0:00:00     400  18038000     no
2571        AAC  30/06/2003 0:00:00     400   3418000     no
2823        AAC  30/06/2004 0:00:00     400  13200000     no
2944        AAC  30/12/2004 0:00:00     400   1662000     no
3186        AAC  30/12/2005 0:00:00     400   8082000     no
3430        AAC  30/12/2006 0:00:00     400   6435000     no
3674        AAC  30/12/2007 0:00:00     400   8411000     no
3922        AAC  30/12/2008 0:00:00     400  14369000     no
4165        AAC  30/12/2009 0:00:00     400   1686000     no
4402        AAC  30/12/2010 0:00:00     400  15208000     no
4639        AAC  30/12/2011 0:00:00     400   8457000     no
4875        AAC  30/12/2012 0:00:00     400  12380000     no
5087        AAD  30/06/1998 0:00:00     400  17399000     no
5402        AAD  30/06/2000 0:00:00     400   1025000     no
5569        AAD  30/06/2001 0:00:00     400   1268000     no
5735        AAD  30/06/2002 0:00:00     400    104000     no
5909        AAD  30/06/2003 0:00:00     400   1029000     no
6099        AAD  30/06/2004 0:00:00     400   8180000     no
6306        AAD  30/06/2005 0:00:00     400  11433000     no
...         ...                 ...     ...       ...    ...
8201777     ZTL  30/06/2001 0:00:00     400   3126000     no
8201973     ZTL  30/06/2002 0:00:00     400   1571000     no
8202170     ZTL  30/06/2003 0:00:00     400   8928000     no
8202384     ZTL  30/06/2004 0:00:00     400   2303000     no
8202590     ZTL  30/06/2005 0:00:00     400   2152000     no
8202797     ZTL  30/06/2006 0:00:00     400    204000    yes
8202995     ZYL  30/06/2007 0:00:00     400    534484     no
8203199     ZYL  30/06/2008 0:00:00     400   1288198     no
8203412     ZYL  30/06/2009 0:00:00     400    147842     no
8203625     ZYL  30/06/2010 0:00:00     400     10580     no
8203824     ZYL  30/06/2011 0:00:00     400     66323     no
8204022     ZYL  30/06/2012 0:00:00     400    150171     no
8204235     ZYL  30/12/1989 0:00:00     400    270000     no
8204448     ZYL  30/12/1990 0:00:00     400    375000     no
8204661     ZYL  30/12/1991 0:00:00     400    328000     no
8204874     ZYL  30/12/1992 0:00:00     400    202000     no
8205093     ZYL  30/12/1993 0:00:00     400   1519000     no
8205312     ZYL  30/12/1994 0:00:00     400   3436000     no
8205528     ZYL  30/12/1995 0:00:00     400    458000     no
8205744     ZYL  30/12/1996 0:00:00     400    835842     no
8205961     ZYL  30/12/1997 0:00:00     400     40562     no
8206169     ZYL  30/12/1998 0:00:00     400    600774     no
8206355     ZYL  30/12/1999 0:00:00     400   1731116     no
8206534     ZYL  30/12/2000 0:00:00     400   1426477     no
8206717     ZYL  30/12/2001 0:00:00     400    699265     no
8206914     ZYL  30/12/2002 0:00:00     400    206745     no
8207114     ZYL  30/12/2003 0:00:00     400    196870     no
8207324     ZYL  30/12/2004 0:00:00     400   1400404     no
8207532     ZYL  30/12/2005 0:00:00     400   1999671     no
8207742     ZYL  30/12/2006 0:00:00     400     90565     no

sage: # Doing it "in one go".
sage: df[df['Itemid'] == 400]

        ASXCode                Date  Itemid      Value Prelim
0           AAA  30/06/2012 0:00:00       0   20120630     no
1           AAA  30/06/2012 0:00:00       7     255000     no
2           AAA  30/06/2012 0:00:00      55     -10000     no
3           AAA  30/06/2012 0:00:00      57      -5250     no
4           AAA  30/06/2012 0:00:00      85     245000     no
5           AAA  30/06/2012 0:00:00      90     245000     no
6           AAA  30/06/2012 0:00:00      91          0     no
7           AAA  30/06/2012 0:00:00      93     -10000     no
8           AAA  30/06/2012 0:00:00     100     245000     no
9           AAA  30/06/2012 0:00:00     107    -270000     no
10          AAA  30/06/2012 0:00:00     301     135000     no
11          AAA  30/06/2012 0:00:00     380   34535000     no
134        AAA1  30/12/1993 0:00:00       0   19931231     no
135        AAA1  30/12/1993 0:00:00       1   67512000     no
136        AAA1  30/12/1993 0:00:00       8    4204000     no
137        AAA1  30/12/1993 0:00:00      14     156000     no
138        AAA1  30/12/1993 0:00:00      51    -309000     no
139        AAA1  30/12/1993 0:00:00      54   -1743000     no
140        AAA1  30/12/1993 0:00:00      57     -13000     no
141        AAA1  30/12/1993 0:00:00      63   -5973000     no
142        AAA1  30/12/1993 0:00:00      64   -4916000     no
143        AAA1  30/12/1993 0:00:00      65          0     no
144        AAA1  30/12/1993 0:00:00      85   30326000     no
145        AAA1  30/12/1993 0:00:00      90   30326000     no
146        AAA1  30/12/1993 0:00:00      91  -27421000     no
147        AAA1  30/12/1993 0:00:00     100    2905000     no
148        AAA1  30/12/1993 0:00:00     107  -60000000     no
149        AAA1  30/12/1993 0:00:00     116  108935000     no
150        AAA1  30/12/1993 0:00:00     117          0     no
151        AAA1  30/12/1993 0:00:00     118   51840000     no
...         ...                 ...     ...        ...    ...
8207527     ZYL  30/12/2005 0:00:00     257   -6370093     no
8207528     ZYL  30/12/2005 0:00:00     301     289490     no
8207529     ZYL  30/12/2005 0:00:00     321      88500     no
8207530     ZYL  30/12/2005 0:00:00     325      10000     no
8207531     ZYL  30/12/2005 0:00:00     367      69430     no
8207717     ZYL  30/12/2006 0:00:00       0   20061231     no
8207718     ZYL  30/12/2006 0:00:00       1     427569     no
8207719     ZYL  30/12/2006 0:00:00       7      94154     no
8207720     ZYL  30/12/2006 0:00:00      50    -390283     no
8207721     ZYL  30/12/2006 0:00:00      53    -148174     no
8207722     ZYL  30/12/2006 0:00:00      54    -456257     no
8207723     ZYL  30/12/2006 0:00:00      57     -30500     no
8207724     ZYL  30/12/2006 0:00:00      58    -215776     no
8207725     ZYL  30/12/2006 0:00:00      59     -28927     no
8207726     ZYL  30/12/2006 0:00:00      61     -40217     no
8207727     ZYL  30/12/2006 0:00:00      62      10000     no
8207728     ZYL  30/12/2006 0:00:00      63     -17699     no
8207729     ZYL  30/12/2006 0:00:00      64          0     no
8207730     ZYL  30/12/2006 0:00:00      85   -2294056     no
8207731     ZYL  30/12/2006 0:00:00      90   -2294056     no
8207732     ZYL  30/12/2006 0:00:00      91     166530     no
8207733     ZYL  30/12/2006 0:00:00      93   -3014387     no
8207734     ZYL  30/12/2006 0:00:00     100   -2127526     no
8207735     ZYL  30/12/2006 0:00:00     200    9789429     no
8207736     ZYL  30/12/2006 0:00:00     257   -8497619     no
8207737     ZYL  30/12/2006 0:00:00     301     313687     no
8207738     ZYL  30/12/2006 0:00:00     321      62583     no
8207739     ZYL  30/12/2006 0:00:00     325      10000     no
8207740     ZYL  30/12/2006 0:00:00     349      15515     no
8207741     ZYL  30/12/2006 0:00:00     367      51850     no

[1176810 rows x 5 columns]

sage: fl_i400 = df['Itemid']  == 400
sage: fl_AAA  = df['ASXCode'] == 'AAA'
sage: # Combining conditions using & for and
sage: df[fl_i400 & fl_AAA]

   ASXCode                Date  Itemid     Value Prelim
12     AAA  30/06/2012 0:00:00     400  34549000     no

sage: # Combining condition using | for or
sage: df[fl_i400 | fl_AAA]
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
8201777     ZTL  30/06/2001 0:00:00     400   3126000.0000     no
8201973     ZTL  30/06/2002 0:00:00     400   1571000.0000     no
8202170     ZTL  30/06/2003 0:00:00     400   8928000.0000     no
8202384     ZTL  30/06/2004 0:00:00     400   2303000.0000     no
8202590     ZTL  30/06/2005 0:00:00     400   2152000.0000     no
8202797     ZTL  30/06/2006 0:00:00     400    204000.0000    yes
8202995     ZYL  30/06/2007 0:00:00     400    534484.0000     no
8203199     ZYL  30/06/2008 0:00:00     400   1288198.0000     no
8203412     ZYL  30/06/2009 0:00:00     400    147842.0000     no
8203625     ZYL  30/06/2010 0:00:00     400     10580.0000     no
8203824     ZYL  30/06/2011 0:00:00     400     66323.0000     no
8204022     ZYL  30/06/2012 0:00:00     400    150171.0000     no
8204235     ZYL  30/12/1989 0:00:00     400    270000.0000     no
8204448     ZYL  30/12/1990 0:00:00     400    375000.0000     no
8204661     ZYL  30/12/1991 0:00:00     400    328000.0000     no
8204874     ZYL  30/12/1992 0:00:00     400    202000.0000     no
8205093     ZYL  30/12/1993 0:00:00     400   1519000.0000     no
8205312     ZYL  30/12/1994 0:00:00     400   3436000.0000     no
8205528     ZYL  30/12/1995 0:00:00     400    458000.0000     no
8205744     ZYL  30/12/1996 0:00:00     400    835842.0000     no
8205961     ZYL  30/12/1997 0:00:00     400     40562.0000     no
8206169     ZYL  30/12/1998 0:00:00     400    600774.0000     no
8206355     ZYL  30/12/1999 0:00:00     400   1731116.0000     no
8206534     ZYL  30/12/2000 0:00:00     400   1426477.0000     no
8206717     ZYL  30/12/2001 0:00:00     400    699265.0000     no
8206914     ZYL  30/12/2002 0:00:00     400    206745.0000     no
8207114     ZYL  30/12/2003 0:00:00     400    196870.0000     no
8207324     ZYL  30/12/2004 0:00:00     400   1400404.0000     no
8207532     ZYL  30/12/2005 0:00:00     400   1999671.0000     no
8207742     ZYL  30/12/2006 0:00:00     400     90565.0000     no

[38438 rows x 5 columns]

sage: # Note the reason the above works is because expressions like
sage: # fl_i400 & fl_AAA
sage: # evaluate to a single bool Series, that then gets put into
sage: # square brackets of the DataFrame.
sage: fl_i400 & fl_AAA

0          False
1          False
2          False
3          False
4          False
5          False
6          False
7          False
8          False
9          False
10         False
11         False
12          True
13         False
14         False
15         False
16         False
17         False
18         False
19         False
20         False
21         False
22         False
23         False
24         False
25         False
26         False
27         False
28         False
29         False
           ...  
8207896    False
8207897    False
8207898    False
8207899    False
8207900    False
8207901    False
8207902    False
8207903    False
8207904    False
8207905    False
8207906    False
8207907    False
8207908    False
8207909    False
8207910    False
8207911    False
8207912    False
8207913    False
8207914    False
8207915    False
8207916    False
8207917    False
8207918    False
8207919    False
8207920    False
8207921    False
8207922    False
8207923    False
8207924    False
8207925    False
dtype: bool

sage: # If you do complex combinig filters with & or |, use brackets!
sage: df[(df['ASXCode'] == 'AAA') & (df['Itemid'] == 400)]

   ASXCode                Date  Itemid     Value Prelim
12     AAA  30/06/2012 0:00:00     400  34549000     no

sage: # Without the brackets, bad things happen,
sage: # because Python interprets its own brackets into the wrong places
sage: # df[df['ASXCode'] == ('AAA' & df['Itemid']) == 400]
sage: df[df['ASXCode'] == 'AAA' & df['Itemid'] == 400]

Traceback (most recent call last):
...
TypeError: cannot compare a dtyped [int64] array with a scalar of type [bool]

sage: # You don't have to use ==.
sage: # Can also use <, <=, >, >=.
sage: df[(df['ASXCode'] == 'AAA') & (df['Itemid'] < 400)]

   ASXCode                Date  Itemid     Value Prelim
0      AAA  30/06/2012 0:00:00       0  20120630     no
1      AAA  30/06/2012 0:00:00       7    255000     no
2      AAA  30/06/2012 0:00:00      55    -10000     no
3      AAA  30/06/2012 0:00:00      57     -5250     no
4      AAA  30/06/2012 0:00:00      85    245000     no
5      AAA  30/06/2012 0:00:00      90    245000     no
6      AAA  30/06/2012 0:00:00      91         0     no
7      AAA  30/06/2012 0:00:00      93    -10000     no
8      AAA  30/06/2012 0:00:00     100    245000     no
9      AAA  30/06/2012 0:00:00     107   -270000     no
10     AAA  30/06/2012 0:00:00     301    135000     no
11     AAA  30/06/2012 0:00:00     380  34535000     no
```

## Homework

* Review and add to the wiki

* I want your comma Fibonacci exercise output to be perfect. Number, comma, space, number, comma, space, ... no comma space at the end. E.g.:

  ```
  1, 1, 2, 3, 5, 8
  ```

  * ### New:

    There are at least 3 different ways of solving this problem. For an extra challenge, see if you can figure them all out.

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