# INVERSE-OF-A-MATRIX
## Aim:
To write a python program to find the inverse of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 : 
Import the numpy module to use the build in function in calculation.
### Step 2: 
Prepare the lists from each linrar equation and assign in np.array()
### Step 3: 
Using the np.linalg.matrix_rank(), we can find the rank of the given matrix.
### Step 4: 
Step 4: End the program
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

