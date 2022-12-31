![image](https://user-images.githubusercontent.com/79677919/210123199-f4a3bf86-5269-4651-abf5-6c9fd7ae7a52.png)
```html
import random
import numpy as np
def Cnk(A, k):
    chooses = []
    Cnkfuction(A, A[-1], k, chooses,k) 
def Cnkfuction(A, n, k, chooses, k2): #
    if len(chooses)==k2:
        print(chooses)
        return
    if n <= 0: return
    Cnkfuction(A,n-1,k,chooses,k2)

    chooses.append(A[n-1])
    Cnkfuction(A,n-1,k-1,chooses,k2)
    chooses.pop()

randomnum=random.randint(1,20)  
arr = np.arange(1,randomnum+1,1)
choose=random.randint(1,arr[-1])

print("C",randomnum,"choose",choose)

Cnk(arr,choose)
```
# first time
```html
C 16 choose 1
[1]
[2]
[3]
[4]
[5]
[6]
[7]
[8]
[9]
[10]
[11]
[12]
[13]
[14]
[15]
[16]
```
# second time
```html
C 6 choose 6
[6, 5, 4, 3, 2, 1]
```
# third time
```html
C 10 choose 9
[9, 8, 7, 6, 5, 4, 3, 2, 1]
[10, 8, 7, 6, 5, 4, 3, 2, 1]
[10, 9, 7, 6, 5, 4, 3, 2, 1]
[10, 9, 8, 6, 5, 4, 3, 2, 1]
[10, 9, 8, 7, 5, 4, 3, 2, 1]
[10, 9, 8, 7, 6, 4, 3, 2, 1]
[10, 9, 8, 7, 6, 5, 3, 2, 1]
[10, 9, 8, 7, 6, 5, 4, 2, 1]
[10, 9, 8, 7, 6, 5, 4, 3, 1]
[10, 9, 8, 7, 6, 5, 4, 3, 2]
​```