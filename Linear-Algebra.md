Singular Value Decomposition
============================
For any matrix A ∈ ℝ<sup>m×n</sup> there exist orthogonal matrices U ∈ ℝ<sup>m×m</sup>, V ∈ ℝ<sup>n×n</sup> and a ’diagonal’ matrix Σ ∈ ℝ<sup>m×n</sup> with diagonal entries
<br>
σ<sub>1</sub> ≥ · · · ≥ σ<sub>r</sub> > σ<sub>r+1</sub> = · · · = σ<sub>min{m,n}</sub> = 0
<br>
such that **A = UΣV<sup>T</sup>**.

The decomposition A = UΣV<sup>T</sup> is called **Singular Value Decomposition(SVD)**. It has fundamental importance decomposition of a matrix and tells us a lot about its structure. It is very important in several linear algebra applications. <br>
The diagonal entries σ<sub>i</sub> of Σ are called the singular values of A. The
columns of U are called left singular vectors and the columns of V are called right singular vectors. <br>
Using the orthogonality of V we can write it in the form AV = UΣ. We can interpret it as follows: there exists a special orthonormal set of vectors (i.e. the columns of V ), that is mapped by the matrix A into an orthonormal set of vectors (i.e. the columns of U).

In core.matrix, the ```linear/svd``` function performs SVD and returns a map containing the key-value pairs [:U :V* :S], where :U and :V(V* is same as the transpose of V, i.e. V<sup>T</sup>) are the orthogonal matrices containing the left and right singular vectors and :S is a vector of all the singular values of A(generally in decreasing order). <br>
If you are only interested in a particular matrix and would like to avoid wastage of space and time, the API allows you to specify which matrices to return by passing a ```:return``` parameter in the options map.

Intended usage:
```clojure
(let [{:keys [U S V*]} (svd M)] ....)
; => returns a map containing all three results, U, V* and S
(let [{:keys [S]} (svd M {:return [:S]})] ....)
; => returns a map containing just S
```

Given an SVD decomposition A = UΣV<sup>T</sup>, σ<sub>1</sub> ≥ · · · ≥ σ<sub>r</sub> > σ<sub>r+1</sub> = · · · = σ<sub>min{m,n}</sub> = 0, if we denote columns of U as u<sub>1</sub>, ..., u<sub>m</sub> and columns of V as v<sub>1</sub>, . . ., v<sub>n</sub>, we have:
* rank(A) = r
* R(A) = R([u1, . . . , ur])
* N(A) = R([vr+1, . . . , vn])
* R(A<sup>T</sup>) = R([v1, . . . , vr])
* N(A<sup>T</sup>) = R([ur+1, . . . , um])

Also, if U<sub>r</sub> = [u<sub>1</sub>, . . . , u<sub>r</sub>], Σ<sub>r</sub> = diag(σ<sub>1</sub>, . . . , σ<sub>r</sub>), V<sub>r</sub> = [v<sub>1</sub>, . . . , v<sub>r</sub>],
then we have,<br>
**A = U<sub>r</sub>Σ<sub>r</sub>V<sup>T</sup><sub>r</sub> = Σ<sup>r</sup><sub>i=1</sub>(σ<sub>i</sub>u<sub>i</sub>v<sub>i</sub><sup>T</sup>)**. <br>
This is called the dyadic decomposition of A, decomposes the matrix A of rank r into sum of r matrices of rank 1.


Frobenius norm of a matrix can be easily computed from the SVD decomposition: <br>
**||A||<sub>F</sub> = Σ<sup>m</sup><sub>i=1</sub>Σ<sup>n</sup><sub>j=1</sub>a<sup>2</sup><sub>ij</sub> = sqrt(σ<sub>1</sub><sup>2</sup> + · · · + σ<sub>p</sub><sup>2</sup>), p = min {m, n}**


From the SVD decomposition of A, it also follows that
**A<sup>T</sup>A = VΣ<sup>T</sup>ΣV<sup>T</sup>** and **AA<sup>T</sup> = UΣ<sup>T</sup>ΣU<sup>T</sup>** <br>
Thus, σ<sup>2</sup><sub>i</sub>, i = 1, . . . , p are the eigenvalues of symmetric matrices A<sup>T</sup>A and AA<sup>T</sup> and v<sub>i</sub> and u<sub>i</sub> are the corresponding eigenvectors.


Another important application of SVD is solving the linear least squares problem. Given A<sup>m, n</sup> and b ∈ ℝ<sup>m</sup>, with *m ≥ n ≥ 1*. The problem to find x ∈ ℝ<sup>n</sup> that minimizes ||Ax-b||<sub>2</sub> is called the least squares problem. <br>
A minimizing vector x is called the least squares solution of Ax = b.<br>
let *A = UΣV<sup>T</sup>* be the SVD of *A ∈ ℝ<sup>m×n</sup>* <br>
||Ax-b||<sup>2</sup><sub>2</sub> = ||AVV<sup>T</sup>x-b||<sup>2</sup><sub>2</sub>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(VV<sup>T</sup> = I) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; = ||U<sup>T</sup>(AVV<sup>T</sup>x-b)||<sup>2</sup><sub>2</sub>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Orthogonal matrices are isometric) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; = ||ΣV<sup>T</sup>x-U<sup>T</sup>b||<sup>2</sup><sub>2</sub>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(A = UΣV<sup>T</sup>) <br>
let V<sup>T</sup>x be z <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; = Σ<sup>r</sup><sub>i=0</sub>(σ<sup>i</sup>z<sup>i</sup> - u<sup>T</sup><sup>i</sup>b)<sup>2</sup> + Σ<sup>m</sup><sub>i=r+1</sub>(u<sup>T</sup><sub>i</sub>b)<sup>2</sup>


Thus we need to find x that for which the following is minimum<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Σ<sup>r</sup><sub>i=0</sub>(σ<sup>i</sup>z<sup>i</sup> - u<sup>T</sup><sup>i</sup>b)<sup>2</sup> + Σ<sup>m</sup><sub>i=r+1</sub>(u<sup>T</sup><sub>i</sub>b)<sup>2</sup> <br>
Therefore, <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
z<sub>i</sub> = u<sub>i</sub><sup>T</sup>b/σ<sub>i</sub>, i=1,...r and <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
z<sub>i</sub> = artitrary, i=r+1,...n <br>
As a result, x is minimum when <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
||Ax-b||<sup>2</sup><sub>2</sub> = Σ<sup>m</sup><sub>i=r+1</sub>(u<sup>T</sup><sub>i</sub>b)<sup>2</sup>


Since z = V<sup>T</sup>x and V is orthogonal <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
||x||<sub>2</sub> = ||VV<sup>T</sup>x||<sub>2</sub> = ||V<sup>T</sup>x||2 = ||z||<sub>2</sub>


The minimum norm solution of the linear least squares problem is given by <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
z = V<sup>T</sup>x, <br>
i.e.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
x = Vz, <br>


Therefore, the minimum norm solution is <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
x = Σ<sup>r</sup><sub>i=0</sub>(u<sub>i</sub><sup>T</sup>bv<sub>i</sub>/σ<sup>i</sup>)
