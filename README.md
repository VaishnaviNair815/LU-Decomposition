# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm

## Algorithm
1. **Start** the program.
2. **Configure** the system environment variable (`OPENBLAS_NUM_THREADS = "1"`) to limit thread execution.
3. **Import** the `numpy` library along with the `lu`, `lu_factor`, and `lu_solve` functions from `scipy.linalg`.
4. **Read** the coefficient matrix `A` from the user and store it as a NumPy array.
5. **Decompose** matrix `A` into permutation matrix `P`, lower triangular matrix `L`, and upper triangular matrix `U` using `lu(A)`.
6. **Display** the `L` and `U` matrices.
7. **Read** the constant vector `b` from the user as a NumPy array.
8. **Factorize** matrix `A` to obtain the combined LU matrix and pivot indices (`piv`) using `lu_factor(A)`.
9. **Solve** the system of equations `AX = b` for the unknown vector `X` using `lu_solve((lu, piv), b)`.
10. **Display** the final solution matrix `X`.
11. **Stop** the program.


## Program:
(i) To find the L and U matrix
```
'''Program to find L and U matrix using LU decomposition.
Developed by: Vaishnavi R Nair
RegisterNumber: 212224110058
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A=np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
```
(ii) To find the LU Decomposition of a matrix
```
'''Program to solve a matrix using LU decomposition.
Developed by: Vaishnavi R Nair
RegisterNumber: 212224110058
'''


# To print X matrix (solution to the equations)
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu_factor,lu_solve
A=np.array(eval(input()))
b=np.array(eval(input()))
lu,piv=lu_factor(A)
X=lu_solve((lu,piv),b)
print(X)

```

## Output:
<img width="1902" height="983" alt="image" src="https://github.com/user-attachments/assets/e01b2fc6-f6ec-4de5-bfe2-c79e56596adf" />

<img width="1706" height="923" alt="image" src="https://github.com/user-attachments/assets/522360a1-d6fd-4556-9a34-d1c2cbb5224b" />


## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.

