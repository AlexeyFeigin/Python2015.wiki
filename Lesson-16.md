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

* Writing CSV files
  (`df.to_csv('foo.csv')`)

* Creating your own variables: maths operations on a Series.
* `str.split`
* `Series.apply`
* Converting to datetime: `pandas.to_datetime(string or array of strings, format='%d/%m/%Y')`
  * http://strftime.org/
* `merge(left, right, how='outer', left_on=['Col1'], right_on=['Col2'], sort=False)`
