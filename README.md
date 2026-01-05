# append-a-list-of-elements
L1 = list(map(int, input("Enter list 1 elements separated by space: ").split()))
L2 = list(map(int, input("Enter list 2 elements separated by space: ").split()))

L3 = []

for i in range(len(L1)):
    L3.append(L1[i] + L2[i])

print(L3)


