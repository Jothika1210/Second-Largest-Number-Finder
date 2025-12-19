# Second-Largest-Number-Finder

a=[]
n=int(input("enter the number of elements:"))
for i in range(1,n+1):
    b=int(input("enter element:"))
    a.append(b)
a.sort()
print("second largest number is:",a[n-2])

OUTPUT

enter the number of elements:9
enter element:4
enter element:1
enter element:2
enter element:3
enter element:6
enter element:7
enter element:9
enter element:17
enter element:11
second largest number is: 11


