<!--- 
Notes  

Single Letter Vector: Use $\vec{v}$  

Multiple Letter Vector: Use $\overrightarrow{AB}$  

Greek Letters: Use $\vec{\pi}$ or $\vec{\Gamma}$ 

-->  

# Table of Contents  

* [Introduction](#introduction)  
* [Installing](#installing)  
* [numpy.ndarray](#numpyndarray)  
  * [Creating an ndarray](#creating-an-ndarray) 
  * [Properties of Ndarrays](#properties-of-ndarrays)
  * [Fields of Ndarrays](#fields-of-ndarrays) 
  * [Methods of Ndarrays](#methods-of-ndarrays)  
* [numpy.linspace](#numpylinspace)   
* [@ vs * in numpy](#-vs--in-numpy)
* [Sources](#sources)  

# Introduction  
Numpy is a python package that provides ndarray objects and methods for very fast numerical operations. 

# Installing  
Numpy is not part of the Python standard library. So you need to install it and import it in code.   
``` 
pip3 install numpy  
```   
``` # in code  
import numpy as np  
```
# numpy.ndarray

` class numpy.ndarray(shape, dtype=float, buffer=None, offset=0, strides=None, order=None) `  
* shape => tuple of ints. Shape of created array.  
* dtype=float => data-type, optional parameter, default is np.float64.  
* buffer=None => object exposing buffer interface, optional, default is None. Used to fill the array with data.  
* offset=0 => int, optional, default value is 0. Offset of array data in buffer.
* strides=None => tuple of ints, optional, default is None. Strides of data in memory.  
* order=None => {‘C’, ‘F’}, optional, default is None. Row-major (C-style) or column-major (Fortran-style) order.  

## Creating an ndarray  

` ndarray ` from numpy is a type. Allows the user to create an N-Dimensional array.  

( 0 )  **Using the General Class Definition of Ndarray.**  
The ndarray class is defined as follows.  
 
Examples: 
```  
np.ndarray(shape=(2,2), dtype=float, order='F')
array([[0.0e+000, 0.0e+000], # random
       [     nan, 2.5e-323]])
```  
```  
np.ndarray((2,), buffer=np.array([1,2,3]),
           offset=np.int_().itemsize,
           dtype=int) # offset = 1*itemsize, i.e. skip first element  
```   

( 1 )  **From a ` list ` object.**  
` x = [1, 2, 3] `  
` nd_array = np.array(x) `  
Note that this isnt transforming the variable ` x ` to an ndarray type, but rather creating a new variable ` m ` of type ndarray and initializing the elements of that array with the elements of ` x ` .   

( 2 )  **Directly specifying values.**  
` x = np.array([[1,2,3],[4,5,6]], np.int32) `  
Note that this creates a 2D array because there's a nested list.    
Note that np.int32 is a parameter specifying what datatype each element will be.  

## Properties of Ndarrays.  

* Mutable => You can modify the ndarray object without having to create a copy. Elements can be directly modified.  
```  
 x = np.array([0, 0, 0])
 x += 5
 # This would do the operation += on all elements of x since x is mutable. 
```   
Think of the contrary example to understand this. Strings are immutable in Python. So you cannot have the following example:  
```  
 x = "Hello" 
 x[1] = "i"
 print(x) # hillo
```  
The above example will not be possible and will throw an error since a String cannot be mutated like that. The process of changing a single element is more complicated and involves creating copies.  
```  
 x = "Hello"  
 new_word = x[:1] + "i" + x[2:]
 print(new_word) # Hillo 
```  
In the above example, in order to modify the contents of the String, you would need to create a new String objects and extract what you want to keep, and do any modifications in the creation of the String object.  

* Variables are connected, not copied.  
This is somewhat confusing and this section might not explain completely. However, just note that ndarray are connected if done the right way. Here is an example: 
``` 
 x = np.array([0, 0, 0])
 y = x
 x += 5
 print(y)
 # [5 5 5] 
```  
In the example above, creating a variable y and instantiating it to x means that y is connected to x, not just a detached copy of x. Following down, when changing values in x, values in y are changed as well since y is pointing to x, not just a copied individual object.  

## Fields of Ndarrays  

For the context of this section, consider ` x = np.array([[2, 4, 6], [5, 3, 1]]) `   

( 0 ) => ` len(x) `  
Length of the first dimension of the ndarray.  

( 1 ) => ` x.ndim `  
Returns an int for the number of array dimensions.  

( 2 ) => ` x.shape `  
Returns the shape of the ndarray.  
Would be a tuple of format ` (D1, D2, ..., Dn) `  
Our example would return ` (2,3) ` for 2 rows and 3 columns.  

( 3 ) => ` x.dtype `  
Returns the data type of the elements for the ndarray.  
For our example, it would return ` int64 ` since we used int64 to create the ndarray.  

( 4 ) => ` x.T `  
This views the ndarray in the transposed way. Still an ndarray type.  
Recall that transposed array is the following:  
```  
 if x.shape returns (2,3) which means 2 rows and 3 columns,  
 then (x.T).shape would return (3,2) which means 3 rows and 2 columns.  
 The transpose view switches the order from i,j to j,i. so Xij = (Xji).T  
```  

( 5 ) => ` x.data `  
Returns a buffer type object that points to the start of the array's data.  

( 6 ) => ` x.flags `  
Returns a dict.  
How this array is stored in memory and what you’re allowed to do with it.  
For our given example, we would have:   
```  
 print(x.flags)
  C_CONTIGUOUS : True
  F_CONTIGUOUS : False
  OWNDATA : True
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False  
```  
* C_CONTIGUOUS : True  
The array is stored in C-order (row-major) memory layout.  
This means rows are stored one after the other in memory.  
It’s the default in NumPy and generally the fastest for most NumPy operations.  

* F_CONTIGUOUS : False  
The array is not stored in Fortran-order (column-major).  
In Fortran order, columns are stored contiguously instead of rows.  
If this were True, columns like [2,5], [4,3], [6,1] would be stored together.  

* OWNDATA : True  
The array owns its own memory.  
It’s not just a view or slice of another array.  
If you had done something like y = x[:, :2], y.OWNDATA would likely be False.  

* WRITEABLE : True  
You are allowed to modify the contents of the array.  

* ALIGNED : True  
The data is properly aligned in memory for the hardware.  
This matters for performance and low-level operations.  
Almost all normally-created NumPy arrays are aligned.  

* WRITEBACKIFCOPY : False  
This is a more advanced/internal flag.  
It means NumPy does not need to write changes back to another array when this one is deleted.  
This becomes True in rare cases where NumPy creates a temporary copy that should sync back to an original array.  

( 7 ) => ` x.size `  
Returns an int for the size of the array.  

( 8 ) => ` x.itemsize `  
Returns an int for the length of one array element in bytes.  

( 9 ) => ` x.nbytes `  
Returns an int for the total bytes consumed by the elements of the array.  

( 10 ) => ` x.strides `  
Returns a tuple of ints for the bytes representing a step in each dimension when traversing an array.  
This means that something like (32, 8) translates to "one step when going row to row moves 32 bytes in the array, and one step when going column to column moves 8 bytes in the array".  
This is related to the shape where the stride would be dependent on the shape and the size in bytes of each element.  

## Methods of Ndarrays  

( 0 ) => ` x.all([axis, out, keepdims, where]) `  
Returns True if all elements evaluate to True.  

( 1 ) => ` x.any([axis, out, keepdims, where]) `  
Returns True if any of the elements evaluate to True.  

( 2 ) => ` x.argmax([axis, out, keepdims]) `  
Return indices of the maximum values along the given axis.  

( 3 ) => ` x.argmin([axis, out, keepdims]) ` 
Return indices of the minimum values along the given axis.  

( 4 ) => ` x.argpartition(kth[, axis, kind, order]) `  
Returns the indices that would partition this array.  

( 5 ) => ` x.argsort([axis, kind, order, stable]) `  
Returns the indices that would sort this array.  

( 6 ) => ` x.astype(dtype[, order, casting, subok, copy]) `  
Copy of the array, cast to a specified type.  

( 7 ) => ` x.clip([min, max, out]) `  
Return an array whose values are limited to [min, max].  

( 8 ) => ` x.compress(condition[, axis, out]) `  
Return selected slices of this array along given axis.  

( 9 ) => ` x.conj() `  
Complex-conjugate all elements.  

( 10 ) => ` x.conjugate() `  
Return the complex conjugate, element-wise.  

( 11 ) => ` x.copy([order]) `  
Return a copy of the array.  

( 12 ) => ` x.cumprod([axis, dtype, out]) `  
Return the cumulative product of the elements along the given axis.  

( 13 ) => ` x.cumsum([axis, dtype, out]) `  
Return the cumulative sum of the elements along the given axis.  

( 14 ) => ` x.diagonal([offset, axis1, axis2]) `  
Return specified diagonals.  

( 15 ) => ` x.dump(file) `  
Dump a pickle of the array to the specified file.  

( 16 ) => ` x.fill(value) `  
Fill the array with a scalar value.  

( 17 ) => ` x.flatten([order]) `  
Return a copy of the array collapsed into one dimension.  

( 18 ) => ` x.getfield(dtype[, offset]) `  
Returns a field of the given array as a certain type.  

( 19 ) => ` x.item(*args) `  
Copy an element of an array to a standard Python scalar and return it.  

( 20 ) => ` x.max([axis, out, keepdims, initial, where]) `  
Return the maximum along a given axis.  

( 21 ) => ` x.min([axis, out, keepdims, initial, where]) `  
Return the minimum along a given axis.  

( 22 ) => ` x.nonzero() `  
Return the indices of the elements that are non-zero.  

( 23 ) => ` x.prod([axis, dtype, out, keepdims, initial, ...]) `   
Return the product of the array elements over the given axis.  

( 24 ) => ` x.reshape() `  
Returns an array containing the same data with a new shape.  

# numpy.linspace  

` numpy.linspace(start, stop, num=50, endpoint=True, retstep=False, dtype=None, axis=0, *, device=None) ` 

Returns a 1-D array of shape (1,) with evenly distributed values specified in the parameters passed.  

* start => Minimum value of the values. The start of the sequence. 
* stop => The maximum value of the values. The end of the sequence.
* num: int => The number of elements. This is not the step between values, but rather the total of elements in the returned object. The default is 50, so not specifying this parameter will return an array of shape (1,50). 
* endpoint: bool => If True, stop is the last sample. Otherwise, it is not included. Default is True.  
* retstep: bool => If True, return (samples, step), where step is the spacing between samples.  
* dtype: dtype => The type of the output array. If dtype is not given, the data type is inferred from start and stop. The inferred dtype will never be an integer; float is chosen even if the arguments would produce an array of integers.  
* axis: int => The axis in the result to store the samples. Relevant only if start or stop are array-like. By default (0), the samples will be along a new axis inserted at the beginning. Use -1 to get an axis at the end.  
* device: str => The device on which to place the created array. Default: None. For Array-API interoperability only, so must be "cpu" if passed.  

Here are a few examples:  
```  
 np.linspace(2.0, 3.0, num=5)  
 # array([2.  , 2.25, 2.5 , 2.75, 3.  ])  
  
 np.linspace(2.0, 3.0, num=5, endpoint=False)  
 array([2. ,  2.2,  2.4,  2.6,  2.8])  
```

# @ vs * in numpy  

Let X and w be 2 arrays. Then ` X @ w ` and ` X * w ` have two different meaning and are not two ways of writing the same thing. 

* ` X @ w `  => Matrix/vector multiplication  
This is linear algebra. This operation will follow the rules of matrix/vector multiplication as well as limitations and restrictions. It is not a one to one concept as normal scalar multiplication, so you should not have that expectation.  
Please see the linear algebra section to understand more about matrix/vector multiplication.  

* ` X * w ` => Element-wise multiplication  
This is somewhat closer to scalar multiplication in theory. Each element is multiplied with its corresponding element in the second array/matrix.  
Here are a few examples:  
```  
 X = np.array([1, 2, 3])  
 w = np.array([10, 20, 30])  
 y = X * w  
 print(y)  
 # [10 40 90]  

 X = np.array([[1, 2], [3, 4]])  
 y = X * 10  
 print(y)  
 # [[10 20] [30 40]]  

 X = np.array([[1, 2], [3, 4]])  
 w = np.array([10, 100])  
 y = X * w  
 print(y)  
 # [[10 200] [30 400]]  
```  
This is also called broadcasting. Broadcasting is NumPy’s rule system for how arrays of different shapes are automatically expanded so element-wise operations can happen without copying data.  
Core rules of broadcasting when doing ` A op B `, where ` op={ *, +, -, /} `:  
(1) NumPy compares shapes from right to left.  
(2) Two dimensions are compatible if they are equal, or one of them is 1.  
(3) If compatible, the dimension of size 1 is stretched (broadcast).  

# numpy.meshgrid  

NOT YET STARTED  

# numpy.arange  

NOT YET STARTED

# numpy.eye  

NOT YET STARTED  

## Sources

* https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray  
* https://numpy.org/doc/stable/reference/generated/numpy.linspace.html  



