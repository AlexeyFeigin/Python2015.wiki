About half an hour was spent doing homework.

This class took 2 hours.

Doing homework in class...

Checked in class:

* Review the [[prime_numbers program | Loops#complicated-example-of-a-for-statement]]. Download the trace of the program and continue the trace for at least another 25 steps. You do it either on paper, in the file or in whatever tool is convenient for you.


Added more to [[loops]] (`space2`, `list_indeces`, iterating over letters, incrementing, `double`).


## Homework

* Review and add to the wiki

* I want your comma Fibonacci exercise output to be perfect. Number, comma, space, number, comma, space, ... no comma space at the end. E.g.:

  ```
  1, 1, 2, 3, 5, 8
  ```

* Write a function called `str_concat` that takes a list of strings and returns all the strings in the list concatenated into one string.

  ```
  str_concat(['a', 'b', 'cd']) -> 'abcd'
  str_concat(['Hello'])        -> 'hello'
  str_concat([])               -> ''
  ```

* Write a function called `str_concat_comma` that takes a list of strings and returns a string of all the strings in the list concatenated into one string and connected by a comma.

  ```
  str_concat_comma(['a', 'b', 'cd']) -> 'a,b,cd'
  str_concat_comma(['Hello'])        -> 'hello'
  str_concat_comma([])               -> ''
  ```

* If you are having trouble with the above two problems:

  * Can you do any problem in [[Coding Bat Warmup-2|http://codingbat.com/python/Warmup-2]] except `string_times` and `front_times`? If not, try the following:
  * Write a function `exclaim` that takes a list of strings and returns a list of strings where each of the strings has an exclamation mark appended.
      
    ```
    exclaim(['some', 'strings', here']) -> ['some!', 'strings!', 'here!']
    ```

* ### New:
  Write a function called `str_split_comma` that takes a string, breaks it up into pieces at commas (removing the commas), and returns a list of the pieces.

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