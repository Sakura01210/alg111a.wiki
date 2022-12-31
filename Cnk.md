![image](https://user-images.githubusercontent.com/79677919/210123172-57f44564-3ae7-4bc3-a0d7-92fdf199157e.png)
```html
def C(N,K,RN):
    if len(N) == K:
        print(N,RN)
        return 1
    if K == 0:
        print(RN)
        return 1
    T1 = RN.copy()
    T2 = RN.copy()
    T2.append(N[-1])
    return C(N[:len(N)-1],K,T1) + C(N[:len(N)-1],K-1,T2)

RN = []
print(C([1,2,3,4,5],2,RN))
```
```html
[1, 2] []
[1] [3]
[3, 2]
[1] [4]
[4, 2]
[4, 3]
[1] [5]
[5, 2]
[5, 3]
[5, 4]
10
```