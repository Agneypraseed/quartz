---
title: Practical Linear Algebra for Data Science
tags:
  - linear-algebra
  - numpy
---

Vectors in NumPy

```python

s = 2
a = [3,4,5] # list
b = np.array(a) # np array
print(a*s) #  overloaded 
print(b*s) # element-wise multiplication

>> [ 3, 4, 5, 3, 4, 5 ]
>> [ 6 8 10 ]
```

Orientation in [[notes/Python/Numpy|NumPy]] is given by brackets: the outermost brackets group all of the numbers together into one object. Then, each additional set of brackets indicates a row

```python
asList  = [1,2,3]
asArray = np.array([1,2,3]) # 1D array
rowVec  = np.array([ [1,2,3] ]) # row
colVec  = np.array([ [1],[2],[3] ]) # column

# Shape 
asList: (3,)
asArray: (3,)
rowVec: (1, 3)
colVec: (3, 1)
```

>In Linear algebra the convention is to assume that vectors are in column orientation. Row vectors are written as $\mathbf{w}^{\top}$

---
Dimensionality : The number of numbers in the vector
Orientation : Whether the vector is in column or row orientation 

$$
\mathbf{a} =
\begin{bmatrix}
1\\
2\\
3
\end{bmatrix}
\quad (3 \times 1)
$$

$$
\mathbf{b} =
\begin{bmatrix}
4 & 5 & 6
\end{bmatrix}
\quad (1 \times 3)
$$

Use `.size` to count components, `.ndim` to count axes, and `.shape` to inspect the axes. `len(v)` reads the first axis.

---
Vector Addition
- Vector addition pairs corresponding components of vectors with matching lengths and orientations
- Two vectors can be added together only if they have the same dimensionality and the same orientation.

To add two vectors geometrically, place the vectors such that the tail of one vector is at the head of the other vector.

![[Pasted image 20261108172119.png|311]]

To Subtract vectors geometrically line up the two vectors such that their tails are at the same coordinate. The difference vector is the line that goes from the head of the “negative” vector to the head of the “positive” vector.

![[Pasted image 20261108172209.png|316]]

---

A _scalar_ is a number on its own, not embedded in a vector or matrix.
Adding a scalar to a vector is not formally defined in linear algebra, they are two separate kinds of mathematical objects and cannot be combined. 

Scalar multiplication changes the vector's magnitude by $|c|$.

Even when a negative scalar flips the vector, Scalars do not change the direction of the vector. The “rotated” vector still points along the same infinite line and thus the negative scalar does not change the direction. This line is called a one-dimensional subspace.

---
Transpose
The transpose operation converts column vectors into row vectors, and vice versa. 

---
NumPy broadcasting
*Broadcasting is a NumPy feature, not a standard mathematical rule for vector addition.*

NumPy broadcasting can expand axes of size 1. Adding a column of shape `(m, 1)` to a row of shape `(1, n)` gives an `(m, n)` array of pairwise sums.

```python 
v = np.array([[1,2,3]]).T # col vector
w = np.array([[10,20]])   # row vector

v + w # addition with broadcasting
```

$$
\begin{aligned}
[1 \quad 1] + [10 \quad 20] \\
[2 \quad 2] + [10 \quad 20] \\
[3 \quad 3] + [10 \quad 20]
\end{aligned}
$$

```python


>> array([[11, 21],
          [12, 22],
          [13, 23]])

```


---
Vector Magnitude (Norm)

The magnitude of a vector also called the geometric length or the norm is the distance from tail to head of a vector, and is computed using the standard Euclidean distance formula
$$  
|\mathbf{v}| = \sqrt{\sum_{i=1}^{n} v_i^2}  
$$

- **Dimensionality:** Number of elements in a vector.
- **Magnitude (norm):** Geometric length of a vector.

$\mathbf{v} = [3,4]$

- `len(v)` = 2
- `np.linalg.norm(v)` = 5

Creating a unit vector

$$  
\hat{\mathbf{v}} = \frac{1}{|\mathbf{v}|}\mathbf{v}  
$$

A unit vector has norm 1. For $\mathbf v\ne\mathbf 0$, normalizing keeps the direction, and multiplying the resulting unit vector by $L>0$ gives any desired positive magnitude. With $L=0$, the result is the zero vector, which has no direction. The unit vectors lie on the unit circle in 2D and the unit sphere in 3D

---
#### Vector Dot Product

- The dot product multiplies matching entries of two real vectors of equal length and sums those products to a scalar. 
- A single number that encodes the relationship between two vectors of the same dimensionality, and is computed as element-wise multiplication and sum.
- Its sign tells you whether the angle between two nonzero vectors is acute, right, or obtuse. In particular
- A zero dot product is the test for orthogonality.

$$  
\mathbf{a}^T\mathbf{b} = \sum_{i=1}^{n} a_i b_i  
$$

- Both vectors must have the **same dimensionality**.
- Common notations: $\mathbf{a}^T\mathbf{b}$, $\mathbf{a}\cdot\mathbf{b}$, $\langle\mathbf{a},\mathbf{b}\rangle$

  
The raw dot product depends on both the magnitude and orientation of the vectors.  

Normalize the dot product by dividing by the product of the vector norms to remove the influence of magnitude.  

Geometric definition of the vector dot product : The product of the magnitudes of the two vectors, scaled by the cosine of the angle between them


$$  
\mathbf{u}^\top\mathbf{v}  
=\sum_i u_i v_i  
=\|\mathbf{u}\|_2\|\mathbf{v}\|_2\cos\theta  
$$

 Vector magnitudes are strictly positive quantities, so the sign of the dot product is determined entirely by the geometric relationship between the two vectors
$$  
\cos\theta=  
\frac{\mathbf{u}^\top\mathbf{v}}  
{\|\mathbf{u}\|_2\|\mathbf{v}\|_2}  
$$  
![[Pasted image 20261216110817.png]]

  
Mean-Centering  
Subtract each variable's own mean from its elements.  
  
$$  
\mathbf{u}_c=\mathbf{u}-\bar{u},  
\qquad  
\mathbf{v}_c=\mathbf{v}-\bar{v}  
$$  
  
- Shifts both variables to have zero mean without changing their variance.  

Compute cosine similarity on the mean-centered vectors gives Pearson Correlation  
  
$$  
r=  
\frac{\mathbf{u}_c^\top\mathbf{v}_c}  
{\|\mathbf{u}_c\|_2\|\mathbf{v}_c\|_2}  
$$
  
- $r=1$: Perfect positive linear relationship.  
- $r=0$: No linear correlation.  
- $r=-1$: Perfect negative linear relationship.  

`np.dot()` behaves differently depending on the dimensions of its inputs.

`np.dot()` with 1D arrays

For two 1D arrays, `np.dot(v, w)` computes the vector dot product: it multiplies corresponding elements and sums the results. 
- NumPy does not transpose either array

```python
np.dot(v, w) == np.sum(v * w)
```

```python
v = np.array([1, 2, 3, 4])
w = np.array([5, 6, 7, 8])

np.dot(v, w)
# 70
```

For two 2D arrays, it performs matrix multiplication.

```python
A = np.array([[1, 2, 3],
              [4, 5, 6]])   # shape (2, 3)

B = np.array([[10, 20],
              [30, 40],
              [50, 60]])    # shape (3, 2)

np.dot(A, B)
# array([[220, 280],
#        [490, 640]])        shape (2, 2)
```
		
---
Element-wise multiplication (Hadamard Multiplication)
- Is defined only for two vectors of equal dimensionality.

```python
a = np.array([5,4,8])
b = np.array([1,0,.5])
a*b

>> array([5., 0., 4.])
```

`*` is element-wise multiplication. Broadcasting expands the two shapes so it produces the same pairwise products:

---
#### Outer Product

To create a matrix from a column vector and a row vector (column-by-row multiplication)

![[Pasted image 20261216124038.png]]

 - Each row in the outer product matrix is the row vector scalar multiplied by the corresponding element in the column vector. 
 - Each column in the product matrix is the column vector scalar multiplied by the corresponding element in the row vector.
- The two vectors in an outer product can have different dimensionalities

The outer product is indicated as $\mathbf{v}\mathbf{w}^{\top}$ (assume vectors are in column orientation)

NumPy can compute the outer product via the function `np.outer()` or the function `np.dot()` if the two input vectors are in, respectively, column and row orientation.

```python
u = np.array([1, 2, 3])
v = np.array([4, 5])
np.outer(u,v)

>>[[ 4 5]
>> [ 8 10]
>> [12 15]]

u = np.array([1, 2, 3]).reshape(3, 1)
v = np.array([4, 5]).reshape(1, 2)
np.dot(u, v)

`u` has shape `(3, 1)` and `v` has shape `(1, 2)`. So `np.dot(u, v)` multiplies a column by a row, which is an **outer product**.

>>array([[ 4,  5],
       [ 8, 10],
       [12, 15]])

```


---
 #### Orthogonal Vector Projection (Projecting $\mathbf{b}$ onto $\mathbf{a}$)
We have two vectors $\mathbf{a}$ and $\mathbf{b}$ in standard position, and our goal is find the point on $\mathbf{a}$ that is as close as possible to the head of $\mathbf{b}$. 

![[Pasted image 20261216130334.png]]

Any point on that line can be written as $\beta\mathbf{a}$. 
The line from $\mathbf{b}$ to $\beta\mathbf{a}$, length of the projection vector (is given by vector subtraction $(\mathbf{b} - \beta\mathbf{a})$)
To project a point at the head of $\mathbf{b}$ onto a vector $\mathbf{a}$ with minimum distance, we need a formula to compute $\beta$ such that the length of the projection vector $(\mathbf{b} - \beta\mathbf{a})$ is minimized
We have to choose $\beta$ to minimize the residual distance:
$$
\beta^* = \arg\min_{\beta}\left\|\mathbf{b}-\beta\mathbf{a}\right\|_2
$$

At the closest point, the residual $\mathbf{b}-\beta^*\mathbf{a}$ is perpendicular to $\mathbf{a}$. Therefore, for $\mathbf{a}\ne\mathbf{0}$:

$$
\mathbf{a}^\top(\mathbf{b}-\beta^*\mathbf{a})=0
\qquad\Longrightarrow\qquad
\beta^*=\frac{\mathbf{a}^\top\mathbf{b}}{\mathbf{a}^\top\mathbf{a}}
$$

The projected vector is:

$$
\operatorname{proj}_{\mathbf{a}}(\mathbf{b})
=
\beta^*\mathbf{a}
=
\frac{\mathbf{a}^\top\mathbf{b}}{\mathbf{a}^\top\mathbf{a}}\mathbf{a}
$$

---
#### Orthogonal vector decomposition

Given two vectors, the “target vector” and the “reference vector" the goal is to decompose the target vector into two other vectors such that (1) those two vectors sum to the target vector, and (2) one vector is orthogonal to the reference vector while the other is parallel to the reference vector.

![[Pasted image 20261216130528.png]]

$$
\mathbf{t}_{\parallel r}
=
\mathbf{r}\frac{\mathbf{t}^{\top}\mathbf{r}}{\mathbf{r}^{\top}\mathbf{r}}
$$

$$
\mathbf{t} = \mathbf{t}_{\perp r} + \mathbf{t}_{\parallel r}
$$

$$
\mathbf{t}_{\perp r} = \mathbf{t} - \mathbf{t}_{\parallel r}
$$

```python
import numpy as np

target = np.array([3.0, 4.0])
reference = np.array([2.0, 0.0])

beta = (reference @ target) / (reference @ reference)
parallel = beta * reference
perpendicular = target - parallel
```

---
Set of Vectors

$$
V = \{\mathbf{v}_1,\ldots,\mathbf{v}_n\}
$$
Linear Weighted Combination is

$$
\mathbf{w} = \lambda_1\mathbf{v}_1 + \lambda_2\mathbf{v}_2 + \cdots + \lambda_n\mathbf{v}_n
$$
For Linear Dependence

$$
\mathbf{0} = \lambda_1\mathbf{v}_1 + \lambda_2\mathbf{v}_2 + \cdots + \lambda_n\mathbf{v}_n,
\qquad \lambda_i \in \mathbb{R}
$$

A set of vectors is **linearly dependent** if there exists a set of coefficients $\lambda_1,\lambda_2,\ldots,\lambda_n$, where at least one coefficient is **nonzero** ( $\lambda \neq 0$) , such that their linear combination equals the zero vector.
$$
\mathbf{0} = \mathbf{v}_1 + \cdots + \frac{\lambda_n}{\lambda_1}\mathbf{v}_n,
\qquad \lambda \in \mathbb{R}, \quad \lambda_1 \neq 0
$$
- If a nontrivial solution exists, the set is linearly dependent.
- Any vector set that includes the zeros vector is automatically a linearly dependent set. As any scalar multiple of the zeros vector is still the zeros vector, so the definition of linear dependence is always satisfied. 
$$
\lambda_0\mathbf{0} = 0\mathbf{v}_1 + 0\mathbf{v}_2 + 0\mathbf{v}_n
$$

As long as $\lambda_0 \neq 0$, we have a nontrivial solution, and the set fits with the definition of linear dependence.

_example:_

![[Pasted image 20261216175531.png]]

The first two vectors are linearly independent. But adding the zero vector makes the **entire set linearly dependent**.

The zero vector is represented by the red dot because it has zero length.

$$
\lambda_1\begin{bmatrix}1\\0\end{bmatrix}
+
\lambda_2\begin{bmatrix}0\\1\end{bmatrix}
+
\lambda_3\begin{bmatrix}0\\0\end{bmatrix}
=
\begin{bmatrix}0\\0\end{bmatrix}
$$

$$
\begin{bmatrix}\lambda_1\\\lambda_2\end{bmatrix}
=
\begin{bmatrix}0\\0\end{bmatrix}
$$

$$
\lambda_1=0,\qquad\lambda_2=0
$$

$\lambda_3$ can be **any real number**, because multiplying the zero vector by anything still gives zero. This is a **nontrivial solution**.

---
#### Span

The **span** of a set of vectors is the set of all possible linear combinations of those vectors.

Given a vector set $V=\{\mathbf{v}_1,\ldots,\mathbf{v}_n\}$:

$$
\operatorname{span}(V)=
\left\{
\sum_{i=1}^{n}\lambda_i\mathbf{v}_i
\;\middle|\;
\lambda_i\in\mathbb{R}
\right\}
$$

---
#### Subspace

Vector subspace is a subset that is closed under addition and scalar multiplication, and includes the origin of the space.
- A vector subspace is created from all possible linear combinations of a set of vectors. 
- The infinite set of all possible linear weighted combinations of a set of vectors.

For the  vector [1, 3], the subspace would be the **entire infinite line** y=3x

![[Pasted image 20261216195703.png]]

A subset $W$ of a vector space is a subspace if:
- It contains the zero vector: $\mathbf{0}\in W$.
- It is closed under vector addition: if $\mathbf{u},\mathbf{v}\in W$, then $\mathbf{u}+\mathbf{v}\in W$.
- It is closed under scalar multiplication: if $\mathbf{v}\in W$ and $\lambda\in\mathbb{R}$, then $\lambda\mathbf{v}\in W$.

Span tells us how the space is generated. Subspace tells us what properties the space satisfies.

---
>The plane spanned by the vectors must pass through the origin.

Example : Take two vectors in $\mathbb{R}^3$

$$
\mathbf{v}_1=\begin{bmatrix}1\\0\\2\end{bmatrix},
\qquad
\mathbf{v}_2=\begin{bmatrix}-1\\1\\2\end{bmatrix}
$$

Their span consists of **all possible linear combinations**

$$
\operatorname{span}(V)=
\left\{
\alpha\mathbf{v}_1+\beta\mathbf{v}_2:
\alpha,\beta\in\mathbb{R}
\right\}
$$

$$
\alpha\begin{bmatrix}1\\0\\2\end{bmatrix}
+
\beta\begin{bmatrix}-1\\1\\2\end{bmatrix}
=
\begin{bmatrix}
\alpha-\beta\\
\beta\\
2\alpha+2\beta
\end{bmatrix}
$$

If 𝛼 =0 and 𝛽 =0

$$
0\mathbf{v}_1+0\mathbf{v}_2
=
\begin{bmatrix}0\\0\\0\end{bmatrix}
$$

Therefore, the origin is necessarily part of the span.

**Every linear subspace must contain the zero vector.** A plane that does not pass through the origin is not a linear subspace.

---
#### Basis

A set of vectors is a basis for a subspace if:

1. It spans that subspace.
2. It is a linearly independent set of vectors.

The Cartesian basis is called the **standard basis**.

$$
S_2=
\left\{
\begin{bmatrix}1\\0\end{bmatrix},
\begin{bmatrix}0\\1\end{bmatrix}
\right\}
$$

$$
S_3=
\left\{
\begin{bmatrix}1\\0\\0\end{bmatrix},
\begin{bmatrix}0\\1\\0\end{bmatrix},
\begin{bmatrix}0\\0\\1\end{bmatrix}
\right\}
$$

The standard basis vectors are mutually orthogonal and have unit length. These properties are not requirements for a general basis.

Linear independence guarantees that every vector in a subspace has **unique coordinates** with respect to a given basis.

Consider the vector set:

$$
U=
\left\{
\begin{bmatrix}1\\0\end{bmatrix},
\begin{bmatrix}2\\0\end{bmatrix},
\begin{bmatrix}0\\1\end{bmatrix}
\right\}
$$

The vector $\mathbf{p}=\begin{bmatrix}3\\1\end{bmatrix}$ can be expressed using different linear combinations:

$$
\mathbf{p}=3\mathbf{u}_1+0\mathbf{u}_2+\mathbf{u}_3
$$

$$
\mathbf{p}=0\mathbf{u}_1+1.5\mathbf{u}_2+\mathbf{u}_3
$$

Although $U$ spans $\mathbb{R}^2$, it is not a basis because its vectors are linearly dependent, resulting in nonunique coordinates.

A vector can have different coordinates in different bases, but **within a given basis, its coordinates are unique**.

