
<!--
page_title: Python
Directory: ./Languages/
Tags: [DataTypes]
-->

## Table of Contents

- [DataTypes](#DataTypes)

# DataTypes

## DataTypes Overview

### Built-in available datatypes within python: 
- text -> `str`
- Numeric types -> `int`, `float`, `complex`
- Sequence types -> `list`, `tuple`, `range`
- Mapping types -> `dict`
- Set Types -> `set`, `frozenset`
- Boolean type -> `bool`
- Binary types -> `bytes`, `bytearray`, `memoryview`
- None type -> `NoneType`

### Rules for Data Types
- (1) The Data Type is set when a value is assigned to the variable.
- (2) Datatypes cannot be assign any value. For example, an `int` cannot accept a floating number whereas a `float` can accept an integer number. To understand if you can assign a value to a specific data type, review the sub section for the specific data type. 

### Getting the Data Type
Use the type(), passing the variable in question as a param.
```
x = 5
print(type(x))
```

### Setting the specific Data Type to a variable
You can explicitly define the datatype of a variable by treating the value assignment of the variable as a constructor of a the datatype class.  
``` x = str("Hello Word") ```  
``` x = int(20) ```  
``` x = float(20.5)x ```  
``` x = complex(1j) ```  
``` x = list(("apple", "banana", "cherry")) ```  
``` x = tuple(("apple", "banana", "cherry")) ```  
``` x = range(6) ```  
``` x = dict(name="John", age=36) ```  
``` x = set(("apple", "banana", "cherry")) ```  
``` x = frozenset(("apple", "banana", "cherry")) ```  
``` x = bool(5) ```  
``` x = bytes(5) ```  
``` x = bytearray(5) ```  
``` x = memoryview(bytes(5)) ```  

### str

### int

### float

### complex

### list 

### tuple

### range

### dict

### set

### frozenset

### bool

### bytes

### bytearray

### memoryview

### NoneType


## Sources
* [w3schools](https://www.w3schools.com/python/python_datatypes.asp)

