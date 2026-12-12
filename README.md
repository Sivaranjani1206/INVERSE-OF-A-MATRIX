# INVERSE-OF-A-MATRIX
## Aim:
To write a python program to find the inverse of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step 1: Import the NumPy module to use the built-in functions for matrix calculations.

### Step 2: Create a matrix using np.array() and assign it to a variable.

### Step 3: Using the np.linalg.inv() function, find the inverse of the given matrix and store it in a variable.

### Step 4: Display the inverse matrix using the print() statement.

### Step 5: End the program.
## Program:
```
#Program to find the inverse of a matrix.
#Developed by: SIVARANJANI M
#RegisterNumber: 212225220099

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array([[2,1,1],[1,1,1],[1,-1,2]])
b=np.linalg.inv(a)
print(b)
```
## Output:

<img width="1332" height="861" alt="Screenshot 2026-11-01 154629" src="https://github.com/user-attachments/assets/aed90332-c4c2-40c7-8f6a-add6e23929b9" />

## Result:
Thus the inverse of given matrix is successfully solved using python program

