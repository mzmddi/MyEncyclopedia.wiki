<!--
Metadata
-->

# Table of Contents

## Some Notes about this Page

To be as clear as possible, here is the nomenclature system used:  

* Matrices or vectors will always have it's dimension in the subscript. If it does not, it is an error and please point it out in a PR. If the exact values of the dimensions are not known, two formats can be found instead.  
  * Writing the dimensions as an exponential number set. For example:  
    * $\mathbb{R}^2$ for a 2 dimensional matrix.  
    * $\mathbb{R}^3$ for a 3 dimensional matrix.  
    * $\mathbb{R}$ for a one dimension matrix. This one is ambiguous to if it's a column vector or a row vector. To be more precise, some notations can include a 1 where it is necessary, like in ($1,\mathbb{R}$) for a 1 row, N columns vector, or like in ($\mathbb{R},1$) for a N row, 1 column vector.  
  * Writing the dimensions as a product of two sets. For example:  
    * (N,M) would be a two dimensional matrix.  
    * (N,M,Y,P) would be a 4 dimensional matrix.   
  As you can see, with higher dimensions, it can quickly occupy more space than what its worth.   
  * Some Examples of this nomenclature:   
    * $M_{\mathbb{R}^2}$ would be a matrix called M that is two dimensional.   
    * $M_{\mathbb{R}^3}$ would be a matrix called M that is three dimensional.    
    * $M_{\mathbb{R}^{45}}$ would be a matrix called M that has 45 dimensions.   
    * $M_{\mathbb{R}}$ would be a vector called M that is either a column vector or a row vector.    
    * $M_{\mathbb{R},1}$ would be a row vector with many rows, and with only one column.    
    * $M_{1,\mathbb{R}}$ would be a column vector with many columns, but only one row.   

* For the context of this wiki page, vectors will also be called a matrix. In practice and in other manuals, vectors and matrices are two completely things and are writing and treated as two different things.  

*  Scalar variables will not have any special notation. So if you see a simple $a$, then it is simple a scalar.  

* $\times$ will be used for matrix-matrix multiplication, and $*$ (or simply nothing depending on the aesthetics) will be used for scalar multiplication.

## Matrix-Matrix Multiplication  

You cannot just multiply any two matrix willy nilly without having a care in the world about the matrices themselves. Here are the condition that you must meet in order to do to matrix-matrix multiplication: 
* The number of columns in the first matrix must be the same as the number of rows in the second matrix. Here's an example:  
  * If you wanted to do $M_{1,N} \times A_{N,Y}$ , you can since the columns in M is the same number of rows in A.  
  * If you wanted to do $M_{X,Y} \times A_{P,Q}$ , you cannot since the columns in M is NOT the same number of rows in A.  

Let's define two matrices for our example:  

$$
A_{M,N} =
\begin{bmatrix}
a_{11} & a_{12} & \cdots & a_{1n} \\
\vdots & \vdots & \ddots & \vdots \\
a_{m1} & a_{m2} & \cdots & a_{mn}
\end{bmatrix}
\quad
\quad
B_{N,P} =
\begin{bmatrix}
b_{11} & b_{12} & \cdots & b_{1p} \\
\vdots & \vdots & \ddots & \vdots \\
b_{n1} & b_{n2} & \cdots & b_{np}
\end{bmatrix}
$$

First, you should check if you even can multiply them. In this case, you can since the columns in A (N columns) is the same number as the rows in B (N rows).  

The general solution for any compatible matrix multiplication is the following:  

$C_{M,P} = A_{M,N} \times B_{N,P}$  

$c_{i,j} = \sum_{k=1}^{N} [ a_{i,k} * b_{k,j} ]$  

Where $c_{i,j}$ represents the element at position $i,j$ in the matrix C. As you can see, this is a element by element operation by hand. What I mean by that is that each element at position $i,j$ is an operation itself. 

Another way you can think about matrix-matrix multiplication is if you think about it as a dot product between the row i of the first matrix and the column j of the second matrix. Here's a visual example:  

![IMG_B7279F3A2DCF-1](https://github.com/user-attachments/assets/42ee9e8f-015c-4596-b01e-2205f8e698e8)  

The matrix created as a result of the matrix-matrix multiplication will always have a predictable shape: Same number of rows as the first matrix, and same number of columns as the second matrix. So in our example, since the shape of A and B are ($M,N$) and ($N,P$), C will be of shape ($M,P$).




 




