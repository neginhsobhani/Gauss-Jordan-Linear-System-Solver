# Linear System Solver with Gauss–Jordan Elimination

A Python and NumPy project for the **Linear Algebra** course at Amirkabir University of Technology. Given a system of equations $Ax=b$, the program builds the augmented matrix $[A \mid b]$ and shows how elementary row operations change both the matrix and the equations. It implements the elimination steps directly, so you can follow the calculation from the original system to its solution set.

## Run the solver

With Python 3 installed, run these commands from the directory containing `system-solution.py`.

```bash
python3 -m pip install numpy
python3 system-solution.py
```

Enter four lines at the prompts.

| Line | What to enter |
| --- | --- |
| 1 | Number of equations (rows of $A$) |
| 2 | Number of unknowns (columns of $A$, excluding the constants) |
| 3 | All coefficients on one line, row by row, separated by spaces. Include a zero for each missing variable. |
| 4 | Right-hand-side constants on one line, in equation order, separated by spaces. |

## Worked example

For the equations $x_1+x_2=5$ and $2x_1-x_2=1$, enter the following four lines.

```text
2
2
1 1 2 -1
5 1
```

The first elimination step subtracts twice the first row from the second. In equation form, the second equation becomes $-3x_2=-9$. After clearing the entry above that pivot and scaling the second row, the program displays the reduced matrix

$$
\begin{bmatrix}
1 & 0 & 2 \\
0 & 1 & 3
\end{bmatrix}.
$$

The last column gives $x_1=2$ and $x_2=3$. Both coefficient columns contain pivots, so the program reports a rank of 2 and a nullity of 0.

## Reading the output

**Exercise 1** traces the reduction to row echelon form and then to reduced row echelon form. The trace includes elementary matrices for row operations, intermediate augmented matrices, and the corresponding equations. The program checks for contradictions and identifies pivot and free variables to describe the solution set.

**Exercise 2** reports the rank and nullity of the coefficient matrix $A$. Rank counts pivot columns. Nullity counts free variables in the homogeneous system $Ax=0$. Their sum equals the number of unknowns.

## Try all three solution types

Use two rows and two columns for each example. The final two examples differ only in the last constant. Doubling the first equation forces its right-hand side to be 6, so changing it to 7 creates a contradiction.

| Coefficients (line 3) | Constants (line 4) | Solution set | Rank of $A$ | Nullity of $A$ |
| --- | --- | --- | --- | --- |
| `1 1 2 -1` | `5 1` | Unique solution $(2,3)$ | 2 | 0 |
| `1 2 2 4` | `3 6` | Infinitely many solutions $(3,0)+t(-2,1)$ for any real $t$ | 1 | 1 |
| `1 2 2 4` | `3 7` | No solution. The program prints `INCONSISTENT`. | 1 | 1 |

## Implementation limits

The script uses floating-point arithmetic, tests entries for exact equality with zero, and rounds pivots to one decimal place before scaling. Small pivots and roundoff can therefore affect the result. Some routines also assume that pivot rows line up with their column indices. Systems with skipped pivot columns or more equations than unknowns can produce incorrect output or an indexing or reshape error.
