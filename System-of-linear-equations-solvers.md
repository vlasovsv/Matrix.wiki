This library supports several solvers to solve systems of linear equations:
* Solver based on LUP decomposition
* Cholesky solver

# Solver based on LUP decomposition
Let's assume that you have this system of linear equations:

x<sub>1</sub> + x<sub>2</sub> + x<sub>3</sub> = 1

4x<sub>1</sub> + 3x<sub>2</sub> - x<sub>3</sub> = 6

3x<sub>1</sub> + 5x<sub>2</sub> + 3x<sub>3</sub> = 4

This SLE can be represented by a coefficient matrix A and a vector b. In such a manner we can rewrite our SLE in matrix form as Ax=b.

```csharp
var a = new Matrix(3, 3, new double[,] { {1, 1, 1 }, { 4, 3, -1 }, { 3, 5, 3 } });

A = 3 x 3
1  1  1 
4  3  -1
3  5  3

var b = new Vector(3, new double[] { 1, 6, 4 });
Items: 3
[ 1 6 4 ]
```

In order to solve this SLE you need to perform next actions:
```csharp

// Creates a new solver
var solver = new LupSolver();

// Calls solve method
var x = solver.Solve(a, b);

As a result you will get a vector x - roots of current SLE.

Items: 3
[ 1 0,5 -0,5 ]
```

## Cholesky solver
Cholesky solver can be applied only to SLE that have symmetric positive-definite coefficient matrices.
Let's assume that you have this system of linear equations:

81x<sub>1</sub> - 45x<sub>2</sub> + 45x<sub>3</sub> = 531

-45x<sub>1</sub> + 50x<sub>2</sub> - 15x<sub>3</sub> = -460

45x<sub>1</sub> - 15x<sub>2</sub> + 38x<sub>3</sub> = 193

As has been noted above this SLE can be rewrited to matrix form:
```csharp
var a = new Matrix(3, 3, new double[,] { { 81, -45, 45 }, { -45, 50, 5 }, { 45, -15, 38 } });

A = 3 x 3
81   -45  45 
-45  50   -15
45   -15  38

var b = new Vector(3, new double[] { 531, -460, 193 });
Items: 3
[ 531 -460 193 ]
```
In order to solve this SLE you need to perform next actions:
```csharp

// Creates a new solver
var solver = new CholeskySolver();

// Calls solve method
var x = solver.Solve(a, b);

As a result you will get a vector x - roots of current SLE.

Items: 3
[ 6 -5 -4 ]
```
