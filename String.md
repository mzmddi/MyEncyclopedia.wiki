<!--
title=String
parent=root/SOEN/Languages/Python
parentID=f10814278cae4eef85cd0351d1f68c3fd25a1ed9b9bfb831278363710b6d8261
depth=4
pageID=6d87a5d9167905aafb085af43e122abab91f80fb4cbb7f464eca2711aefd47a5
-->

## Table of Contents

(1) - [Core Concepts](#1-core-concepts)  
(2) - [Common Operations](#2-common-operations)  
(3) - [Methods for Strings](#3-methods-for-strings)  
(4) - [Formatted String Literals](#4-formatted-string-literals)

--- 

### 1. Core Concepts  
* Sequence of characters  
Since they are a sequence, we can use sequencing operations on strings like any other sequences. *(indexing, slicing, looping, len(), etc...)*  
* Creating a string  
```  
s1 = "double quotes can be used"  
s2 = 'single quotes can be used'
s3 = """  
When 3 quotes are used in each side of the string (start, end), then
the string can take up more than one line within the string itself, like this
example showcasing it at this moment. Anything in between two 3-quote marks will be a string, even if it spans over multiple lines. The new line characters are preserved in the string.
"""  
```
* Immutable  
Meaning that you cannot change components of the string. You have to change the entire string and reassign it to the same variable. If given a string `s="Hello"`, you cannot do `s[1] = "q"` to change the `"e"` at `index 1` to a `"q"`. It would return a `TypeError` since doing `s[index]` is a property of mutable objects only. In order to do an operation such as the example with `"q"`, you would need to reconstruct the string, which would look something like `s = "H" + "q" + s[2:]`, or `s = s[:1] + "q" + s[2:]`.

### 2. Common Operations  
* Concatenation
You can use `+` operator to join two strings into one.  
` s = "hello" + " " + "mister" `
* Repetition  
`"ha" * 3   # 'hahaha'`
* Membership
Returns True or False, so it serves as a boolean check.  
Can be used in `if` statements, perchance.  
`"a" in "cat"     # True`  
`"dog" in "cat"   # False`  

### 3. Methods for Strings  

s.strip()
s.lstrip()
s.rstrip()

*Case Handling*  
s.lower()
s.upper()
s.capitalize()
s.title()
s.swapcase()

*Splitting / Joining*  
s.split()
s.rsplit()
s.splitlines()
s.join()

*Searching / Finding*   
s.startswith(prefix)
s.endswith(suffix)
s.find(sub)
s.rfind(sub)
s.index(sub)  
s.rindex(sub)      
s.count(sub)
s.partition()     
s.rpartition()    

*Validation / Checks*  
s.isdigit()
s.isalpha()
s.isalnum()
s.isspace()
s.isupper()
s.islower()
s.isnumeric()
s.isdecimal()
s.isidentifier()     

*Replacement / Formatting*  
s.replace(old, new)
s.center(width)
s.ljust(width)
s.rjust(width)
s.zfill(width)
s.expandtabs(tabsize=8)

*Encoding / Decoding*  
s.encode()          
b.decode()   

### 4. Formatted String Literals  
* Variable insertion
Just a normal string, but adds the ability to inject values in the string with `{}`.  
`s = f"Hi {your_name}! My name is {my_name}."`   
If `your_name` and `my_name` have values and exist, when the string is used, python will inject those values in the string.  
* Expression inside braces  
Just like the bullet point above, instead of variables, you can do mathematical operations inside the brackets.  
`s = f"5 + 3 is {5 + 3}"`  
* Formatting  
The general template for formatted a literal string is the following.  
` f"{value:[fill][align][width][.precision][type]}" `   
All `[]` are optionals, but order matters.  
  -> value: The variable injected into the string.  
  *Don't forget the `:` directly to the right of the variable*  
  * fill: Single character used to fill extra space if width is larger than the value.  
  * align: controls the horizontal alignment of the string with respect with the padding.  
    * `<`: left-aligned `"22   "`  
    * `>`: right-aligned (default for numbers) `"   42"`  
    * `^`: center-aligned `"  42  "`  
  * width: Minimum amount of characters for the string. If variable is shorter than width specified, the fill is used to pad to reach that minimum width.   
  * precision: *Don't forget the `.` just before the word, stuck onto it*. Rounds a floating point number to that specified digit length after the decimal.
  * type: specify how to format the value.
    * `s` : string  
    * `d` : decimal number  
    * `f` : fixed-point float  
    * `b` : binary  
    * `x` : hexadecimal  
    * `o` : octal  
    * `%` : turns it into a percentage (so basically *100 and adds `%` to the end of the string)  
* Examples of formatting literal strings  
` f"{'hi':>5s}"        -> '   hi' `  
` f"{'hi':<5s}"        -> 'hi   ' `  
` f"{'hi':<5s}"        -> 'hi   ' `  
` f"{42:5d}"           -> '   42' `



