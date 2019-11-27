LU Decomposition or LU Factorization factors a non singular matrix A as the product of a lower triangular matrix L, and an upper triangular matrix U such that *A = LU*. <br>
The product may also involve a permutation matrix P, in which case it is *PA = LU* <br>
LU factorization is mainly used for solving systems of linear equations. It is also used for computing the inverse or the determinant of a matrix.
The key reason for using LU decomposition is that linear systems having triangular coefficients matrices are very easy to solve. <br>


LU decomposition essentially records the steps used in Gaussian elimination on a matrix A.

For instance, consider the process of Gaussian Elimination for the matrix 
```
A = [[ 1  -2  3]
     [ 2  -5  12]
     [ 0   2 -10]]
```
First, we substract 2 times the first row from the second row. We indicate this by a (2).
```
[[ 1  -2  3]
 [(2) -1  6]
 [ 0   2 -10]]
```
Then, in the third row, we don't need to do any thing to eliminate the first element. This is denoted by a (0)
```
[[ 1  -2  3]
 [(2) -5  12]
 [(0)  2 -10]]
```
Followed by subtraction of -2 times the second row from the third
```
[[ 1   -2  3]
 [(2)  -5  12]
 [(0) (-2) 2]]
```
Then, U is the resultant matrix, and L is the matrix representing the operations performed, with ones along the diagonals.
```
L = [[ 1  0  0]            U = [[ 1 -2  3]]
     [ 2  1  0]                 [ 0 -1  6]
     [ 0 -2  1]]                [ 0  0  2]
```
and
```
     [[ 1  0  0]    [[ 1 -2  3]]   [[ 1  -2  3]
LU =  [ 2  1  0]  x  [ 0 -1  6]  =  [ 2  -5  12]  = A
      [ 0 -2  1]]    [ 0  0  2]     [ 0   2 -10]]
```


But, every matrix does not necessarily have an LU decomposition. Some times we need to perform row exchange operations on the matrix A for it to be decomposable in the product LU. In such cases, A is pre multiplied by P, which is a pivot matrix. <br>
This gives us the equation *PA = LU*

This is how to perform LU decomposition in core.matrix
```clojure
(let [{:keys [L U P]} (lu A)] ....)
; => returns all three matrices
(let [{:keys [L]} (lu A (:return [:L]))] ....)
; => returns just L
```

### Solving Ax=b
To solve a system of linear equations Ax=b, <br>
we first multiply both sides by P, the pivot matrix <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
PAx = Pb <br>
this is same as <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
LUx = d&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(d = Pb) <br>
This leaves us with two triangular system problems, first substitute Ux with y and solve<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Ly = d <br>
and then solve <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Ux = y

### Computing inverse of a matrix
If we want to compute the inverse of a square matrix A of size n, We simply compute the solution for Ax<sub>i</sub>=b<sub>i</sub> for i=1. . .n, where b<sub>i</sub> is the i<sup>th</sup> coulmn of I<sub>n</sub>, an identity matrix of size n. <br>
We get x<sub>1</sub>, . . .,x<sub>n</sub> which are the columns of A<sup>-1</sup>, the inverse of A.

core.matrix specially supports this to make inverting easier. If you only pass the parameter ```A``` when calling the solve function, it'll automatically solve for every column of I<sub>n</sub> and return the inverse of A.
```clojure
(let [X (solve A)] ....)
; => X is inverse of A
```

### Determinant of a matrix
If we have the LU decomposition of a matrix A, its determinant can be very easily computed using the knowledge that the determinant of a triangular matrix is the product of its diagonal elements.

det(A) = det(P<sup>-1</sup>LU) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
= det(P<sup>-1</sup>)det(L)det(U) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
= (-1)<sup>s</sup>(∏<sup>n</sup><sub>i=1</sub>u<sub>ii</sub>) 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
where s is the number of row exchanges.

```clojure
(let [{:keys [L U P]} (li/lu c)] 
  (* (det P) 
     (reduce * 1 (diagonal U)) 
     (reduce * 1 (diagonal L))))
```