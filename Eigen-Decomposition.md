If there is a square *(n x n)* matrix A, and if there exist a non zero vector v of dimension N and a scalar λ such that <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Av = λv <br>
then v is said to be an **eigenvector** of the matrix A, and λ is termed as the **eigenvalue** of A corresponding to v. The eigenvectors can be thought of as vectors being elongated or shrunk by the linear transformation A, and their corresponding eigenvalues denote the extent or degree of shrinking/elongation. <br>
Some basic algebraic manipulation gives us <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Av = λv <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Av = λIv <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Av-λIv = 0 <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
(A-λI)v = 0 <br>
Since v is a non zero vector, this means <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A-λI must be singular <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
p(λ) := det(A-λI) = 0 <br>
this is the **characteristic equation** for eigenvalues. It will have N<sub>λ</sub> solutions where 1 ≤ N<sub>λ</sub> ≤ N. Any multiple of an eigenvector is also an eigenvector with the same corresponding eigenvalue.

### Eigen Decomposition
If A is a diagonalizable square matrix of size *n x n* with N linearly independent eigenvectors, q<sub>1</sub>,. . .,q<sub>N</sub>, then A can be decomposed into a product of three matrices as: <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A = QΛQ<sup>-1</sup> <br>
where Q is an *n x n* matrix whose i<sup>th</sup> column is q<sub>i</sub>, the i<sup>th</sup> eigen vector of A. and Λ is a diagonal matrix whose diagonal elements are the eigenvalues corresponding to A's eigen vectors. i.e. Λ<sub>ii</sub> = q<sub>i</sub>. <br>
Generally when a matrix is factorized in this way, the eigenvectors are normalized.

you can use the ```linear/eigen``` function in core.matrix to perform eigen decomposition on a Matrix. <br>
```clojure
(let [{:keys [Q rA iA]} (eigen M)] ....)
(let [{:keys [Q rA]} (eigen M {:return [:Q :rA]})] ....)
```

#### Inverting a matrix
If we have the eigen decomposition of a matrix A as A = QΛQ<sup>-1</sup>, <br>
if any of the eigen values are 0, then A is singular and hence doesn't have an inverse, otherwise the inverse of A is: <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A = QΛQ<sup>-1</sup> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A<sup>-1</sup> = (QΛQ<sup>-1</sup>)<sup>-1</sup> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A<sup>-1</sup> = (Q<sup>-1</sup>)<sup>-1</sup>Λ<sup>-1</sup>Q<sup>-1</sup> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A<sup>-1</sup> = QΛ<sup>-1</sup>Q<sup>-1</sup> <br>
And since Λ is a diagonal matrix, its inverse can be computed easily: <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Λ<sup>-1</sup>]<sub>ii</sub> = λ<sup>-1</sup><sub>i</sub>

#### Exponent of a matrix
To compute the n<sup>th</sup> power of a matrix, we can use eigen decomposition. <br>
If A is eigendecomposed as A = QΛQ<sup>-1</sup> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A<sup>2</sup> = (QΛQ<sup>-1</sup>)<sup>2</sup> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A<sup>2</sup> = QΛQ<sup>-1</sup>QΛQ<sup>-1</sup> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A<sup>2</sup> = QΛΛQ<sup>-1</sup> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A<sup>2</sup> = QΛ<sup>2</sup>Q<sup>-1</sup> <br>
and similarly, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A<sup>n</sup> = QΛ<sup>n-1</sup>Q<sup>-1</sup>QΛQ<sup>-1</sup> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A<sup>n</sup> = QΛ<sup>n-1</sup>ΛQ<sup>-1</sup> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A<sup>n</sup> = QΛ<sup>n</sup>Q<sup>-1</sup> <br>

#### Some properties of eigen decomposition
* ![](http://latex.codecogs.com/gif.latex?det%28A%29%20%3D%20%5Cprod_%7Bi%3D1%7D%5E%7Bn%7D%5Clambda_i) i.e. Determinant of A is the same as the product of eigen values of A.
* ![](http://latex.codecogs.com/gif.latex?tr%28A%29%20%3D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Clambda_i) i.e. Trace of A is the same as the sum of eigen values of A.
* Eigen values of A<sup>-1</sup> are λ<sup>-1</sup><sub>i</sub>.
* Eigen values of A<sup>n</sup> are λ<sup>n</sup><sub>i</sub>.
* Eigen vectors of A<sup>-1</sup> are same as eigen vectors of A.
* A is invertible if an only if all of its eigen values are non zero.

### Eigen decomposition for real symmetric matrices
If the square matrix A being decomposed is symmetric, the eigenvectors can be made to be such that they are real, orthogonal to each other and have norm equal to 1. So the factorization of A as A = QΛQ<sup>T</sup>, where Q is an orthogonal matrix.

With core.matrix, a user can use an optimized algorithm for symmetric matrices which is master that the general purpose eigen decomposition algorithm. This can be done by by passing a ```:symmetric``` symbol in the options map.

```clojure
(let [{:keys [Q rA iA]} (eigen M {:symmetric true)] ....)
``` 