# EIGENVALUES-AND-EIGENVECTORS
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
1. Start the program and import the NumPy library.

2. Set the environment variable OPENBLAS_NUM_THREADS to 1 to limit the number of OpenBLAS threads.

3. Create a 3×3 matrix a with the given elements and calculate its eigenvalues and eigenvectors using np.linalg.eig(a). Store them in values and vectors.

4. Display the eigenvalues and eigenvectors using the format() function and Stop.

## Program:
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a= np.array([[4,2],[2,4]])
values,vectors=np.linalg.eig(a)
print('Eigen values are {} and Eigen Vectors are {} '.format(values,vectors))
```

## Output:
<img width="1917" height="987" alt="image" src="https://github.com/user-attachments/assets/f4371db3-2820-4946-b704-6000c38639ec" />

## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
