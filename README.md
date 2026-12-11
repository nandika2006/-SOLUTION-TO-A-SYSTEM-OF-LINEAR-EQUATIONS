# -SOLUTION-TO-A-SYSTEM-OF-LINEAR-EQUATIONS
## Aim:
To write a python program to find a solution to a system of linear equations.
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step 1: 
Import the numpy module to use the built-in functions for calculation
### Step 2: 
Prepare the lists from each linear equations and assign in np.array()
### Step 3: 
Using the np.linalg.solve(), we can find the solutions.
### Step 4: 
End the program
## Program:

```
#Program to find the solution for the given linear equations.
#Developed by: NANDIKA S
#RegisterNumber: 212224230175
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A = np.array([
    [5, -3, -10],
    [2, 2, -3],
    [-3, -1, 5]
])
B = np.array([-9, 4, -1])
solution = np.linalg.solve(A, B)
print(solution)
```

## Output:

<img width="1232" height="314" alt="Screenshot 2026-12-11 134740" src="https://github.com/user-attachments/assets/3a11699d-3ba9-4db7-9666-b64c213a2165" />


## Result: 
Thus the solutions for the linear equations are successfully solved using python program

