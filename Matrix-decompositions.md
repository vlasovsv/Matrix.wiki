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