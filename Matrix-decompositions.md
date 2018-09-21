This library supports some decomposition algorithms that can be useful:
* LU decomposition ([wiki](https://en.wikipedia.org/wiki/LU_decomposition#Definitions))
* LUP decomposition ([wiki](https://en.wikipedia.org/wiki/LU_decomposition#LU_factorization_with_partial_pivoting))
* Cholesky decomposition ([wiki](https://en.wikipedia.org/wiki/Cholesky_decomposition))

## LU decomposition
> LU decomposition (where "LU" stands for "lower–upper", and also called LU factorization) factors a matrix as the product of a lower triangular matrix and an upper triangular matrix.

Wikipedia

In order to use this decomposition algorithms you need to create an instance of **LUDecomposition** class and use method **CalculateLUMatrices** to perform decomposition:

```csharp
var matrix = new Matrix(2, 2, new double[,] { { 4, 3 }, { 6, 3 } });

X = 2 x 2
4  3
6  3

var luDecomposition = new LUDecomposition();
luDecomposition.CalculateLUMatrices(matrix, out Matrix l, out Matrix u);

L = 2 x 2
1    0
1,5  1

U = 2 x 2
4  3   
0  -1,5

A = L*U
A = 2 x 2
4  3
6  3
```

## LUP decomposition
> The LU factorization with partial pivoting (LUP) refers often to the LU factorization with row permutations only:
*PA=LU*,
where L and U are again lower and upper triangular matrices, and P is a permutation matrix, which, when left-multiplied to A, reorders the rows of A. It turns out that all square matrices can be factorized in this form, and the factorization is numerically stable in practice.This makes LUP decomposition a useful technique in practice.

Wikipedia

In order to use this decomposition algorithms you need to create an instance of **LupDecomposition** class and use method **CalculateLUPMatrices** to perform decomposition:

```csharp
var matrix = new Matrix(4, 4, new double[,] { { 2, 1, 1, 0 }, { 4, 3, 3, 1 }, { 8, 7, 9, 5 }, { 6, 7, 9, 8 } });

X = 4 x 4
2  1  1  0
4  3  3  1
8  7  9  5
6  7  9  8

var lupDecomposition = new LupDecomposition();
lupDecomposition.CalculateLUPMatrices(matrix, out Matrix c, out Matrix p);

C = 4 x 4
8     7                   9                   5                 
0,75  1,75                2,25                4,25              
0,5   -0,285714285714286  -0,857142857142857  -0,285714285714286
0,25  -0,428571428571429  0,333333333333333   0,666666666666667 

P = 4 x 4
0  0  1  0
0  0  0  1
0  1  0  0
1  0  0  0

C = L + U - E
```

## Cholesky decomposition
> In linear algebra, the Cholesky decomposition or Cholesky factorization (pronounced /ʃ-/) is a decomposition of a Hermitian, positive-definite matrix into the product of a lower triangular matrix and its conjugate transpose, which is useful for efficient numerical solutions, e.g. Monte Carlo simulations. It was discovered by André-Louis Cholesky for real matrices. When it is applicable, the Cholesky decomposition is roughly twice as efficient as the LU decomposition for solving systems of linear equations.

Wikipedia

In order to use this kind of decomposition you need to create an instance of **CholeskyDecomposition** class and use method **CalculateLLtMatrices** to perform decomposition:

```csharp
var matrix = new Matrix(3, 3, new double[,] { { 81, -45, 45 }, { -45, 50, -15 }, { 45, -15, 38 } });

X = 3 x 3
81   -45  45 
-45  50   -15
45   -15  38 

var choleskyDecomposition = new CholeskyDecomposition();
choleskyDecomposition.CalculateLLtMatrices(matrix, out Matrix l, out Matrix lt);

L = 3 x 3
9   0  0
-5  5  0
5   2  3

Lt = 3 x 3
9  -5  5
0  5   2
0  0   3

A = L*Lt
A = 3 x 3
81   -45  45 
-45  50   -15
45   -15  38 

```