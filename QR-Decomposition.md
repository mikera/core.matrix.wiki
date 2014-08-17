QR decomposition is the factorization of a matrix A into Q, which is an orthogonal matrix, and R which is an upper triangular matrix. <br>
If A is a square matrix, then A will always have a decomposition. <br>
In case of rectangular matrices, QR decomposition will exist only if for a matrix A of size *m x n*, m > n. Such a decomposition will produce an *m x m* orthogonal matrix and an *m x n* upper triangular matrix.


There are many ways of computing QR factorization of a matrix. A few being: 
* Gram-Schmidt process
* House transformations
* Givens rotations

This decomposition has several applications:

#### Solving a system of linear equations
If we have a matrix that can be decomposed as *A = QR* and we want to solve Ax = b, where b is a vector of size *m x 1*, <br>
```
      Ax = b
     QRx = b            (A = QR)
   Q*QRx = Q*b          (multiplying both sides by Q*, the transpose of Q)
      Rx = Q*b          (Q is orthogonal, so QQ* = I)
```
Because R is a triangular matrix, this final equation is very easy to solve using backward substitution.

##### QR v/s LU
Both QR decomposition and LU decomposition (and its variants) can be used for solving Ax = b.

Both of these methods take O(n<sup>3</sup>) time to run, but the coefficient before n<sup>3</sup> for QR is much higher than for LU. So QR is slower. <br> However, because QR uses orthogonal matrices, it is more numerically stable and is less sensitive to ill conditioned linear systems. <br>

#### Solving over determined systems
When we are trying to solve Ax = b where A is of size *m x n*, m > n, <br>
we want to minimize <br>
![](http://latex.codecogs.com/gif.latex?%5Cleft%20%5C%7C%20Ax%20-%20b%20%5Cright%20%5C%7C%5E2) <br>
since orthogonal matrices are isometric, multiplying a vector by an orthogonal matrix does not change its norm, so we multiply the equation by Q<sup>T</sup>. <br>
![](http://latex.codecogs.com/gif.latex?%5Cleft%20%5C%7C%20Q%5ET%28Ax%20-%20b%29%20%5Cright%20%5C%7C%5E2) <br>
= ![](http://latex.codecogs.com/gif.latex?%5Cleft%20%5C%7C%20Q%5ETAx%20-%20Q%5ETb%20%5Cright%20%5C%7C%5E2) <br>
= ![](http://latex.codecogs.com/gif.latex?%5Cleft%20%5C%7C%20Q%5ETQRx%20-%20Q%5ETb%20%5Cright%20%5C%7C%5E2) <br>
= ![](http://latex.codecogs.com/gif.latex?%5Cleft%20%5C%7C%20Rx%20-%20Q%5ETb%20%5Cright%20%5C%7C%5E2) <br>
We can represent this in block form as follows (by separating the first n rows from the rest): 

![](http://latex.codecogs.com/gif.latex?%5Cleft%20%5C%7C%20%5Cbegin%7Bbmatrix%7D%20R_1%5C%5C%200%20%5Cend%7Bbmatrix%7Dx%20-%20%5Cbegin%7Bbmatrix%7D%20Q%5ET_1b%5C%5C%20Q%5ET_2b%20%5Cend%7Bbmatrix%7D%20%5Cright%20%5C%7C%5E2) <br>
= ![](http://latex.codecogs.com/gif.latex?%5Cleft%20%5C%7C%20%5Cbegin%7Bbmatrix%7D%20R_1x-Q_1%5ETb%5C%5C%20Q_2%5ETb%20%5Cend%7Bbmatrix%7D%20%5Cright%20%5C%7C%5E2) <br>
= ![](http://latex.codecogs.com/gif.latex?%5Cleft%20%5C%7C%20%5Cbegin%7Bbmatrix%7D%20R_1%5C%5C%200%20%5Cend%7Bbmatrix%7Dx%20-%20%5Cbegin%7Bbmatrix%7D%20Q%5ET_1b%5C%5C%20Q%5ET_2b%20%5Cend%7Bbmatrix%7D%20%5Cright%20%5C%7C%5E2) 

The second term in this expression in irrelevant because it is independent of x, so we must minimize the first one.
If R is non singular (it is if A is), then the minimum norm is zero. The second term will be the residual of the least squares system.
We can solve the equation R<sub>1</sub>x = Q<sup>T</sup>b using back substitution since R<sub>1</sub> is triangular.

#### Solving under determined systems
Now we have a matrix A which has more rows than columns. <br>
So, we factorize A<sup>T</sup> as A<sup>T</sup> = QR, and therefore A = R<sup>T</sup>Q<sup>T</sup> <br>
So the equation can be written as: <br>
![](http://latex.codecogs.com/gif.latex?Ax%20%3D%20b%20%5C%5C%20%5CRightarrow%20%5Cbegin%7Bbmatrix%7D%20R_1%5ET%20%26%200%20%5Cend%7Bbmatrix%7D%20%5Cbegin%7Bbmatrix%7D%20Q_1%5ET%5C%5C%20Q_2%5ET%20%5Cend%7Bbmatrix%7Dx%20%3D%20b%20%5C%5C%20%5CRightarrow%20R_1%5ETQ_1%5ETx%20&plus;%200Q_2%5ETx%20%3D%20b)

As we can see, the second term in the LHS does not affect the result. To get the norm, we set it to zero, leading to the solution: <br>
![](http://latex.codecogs.com/gif.latex?x%20%3D%20Q%5Cbegin%7Bbmatrix%7D%20%28R_1%5ET%29%5E%7B-1%7Db%5C%5C%200%20%5Cend%7Bbmatrix%7D%20%3D%20Q_1%28R_1%5ET%29%5E%7B-1%7Db)