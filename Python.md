
<!--
page_title: Python
Directory: ./Languages/
Tags: DataTypes, python
-->

# Table of Contents

* [DataTypes](#DataTypes)
  * [DataTypes Overview](#DataTypes-Overview)
  * [Rules for Data Types](#Rules-for-Data-Types)
  * [Getting the Data Type](#Getting-the-Data-Type)
  * [Setting the specific Data Type to a variable](#Setting-the-specific-Data-Type-to-a-variable)
  * [str](#str)
  * [int](#int)
  * [float](#float)
  * [complex](#complex)
  * [list](#list)
  * [tuple](#tuple)
  * [range](#range)
  * [dict](#dict)
  * [set](#set)
  * [frozenset](#frozenset)
  * [bool](#bool)
  * [bytes](#bytes)
  * [bytearray](#bytearray)
  * [memoryview](#memoryview)
  * [NoneType](#NoneType)
* [Sources](#Sources)

---

<a name="DataTypes"></a>  
# DataTypes

<a name="DataTypes-Overview"></a>  
## DataTypes Overview

- text -> `str`
- Numeric types -> `int`, `float`, `complex`
- Sequence types -> `list`, `tuple`, `range`
- Mapping types -> `dict`
- Set Types -> `set`, `frozenset`
- Boolean type -> `bool`
- Binary types -> `bytes`, `bytearray`, `memoryview`
- None type -> `NoneType`

<a name="Rules-for-Data-Types"></a>  
## Rules for Data Types
- (1) The Data Type is set when a value is assigned to the variable.
- (2) Datatypes cannot be assign any value. For example, an `int` cannot accept a floating number whereas a `float` can accept an integer number. To understand if you can assign a value to a specific data type, review the sub section for the specific data type. 

<a name="Getting-the-Data-Type"></a>  
## Getting the Data Type
Use the type(), passing the variable in question as a param.
```
x = 5
print(type(x))
```

<a name="Setting-the-specific-Data-Type-to-a-variable"></a>  
## Setting the specific Data Type to a variable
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


<a name="str"></a>  
## str

<a name="int"></a>  
## int

<a name="float"></a>  
## float

<a name="complex"></a>  
## complex

<a name="list"></a>  
## list 

<a name="tuple"></a>  
## tuple

<a name="range"></a>  
## range

<a name="dict"></a>  
## dict

<a name="set"></a>  
## set

<a name="frozenset"></a>  
## frozenset

<a name="bool"></a>  
## bool

<a name="bytes"></a>  
## bytes

<a name="bytearray"></a> 
## bytearray

<a name="memoryview"></a>  
## memoryview

<a name="NoneType"></a>  
## NoneType

<a name="Sources"></a>  
# Sources
* [w3schools](https://www.w3schools.com/python/python_datatypes.asp)

