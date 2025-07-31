
# Excercise 1
-  Simple Reverse string specify on python have negative index

Output: "ybab olleH"

# Code
```python
text = "Hello Baby"


reverseText = ""
for index in range(1,len(text)+1):
    reverseText += text[-index]
print(reverseText)
```
> Output: "ybab olleH"

# Excercise 2
- 2 Reverse this string
text = "Hello Baby"

Output: "ybab olleH"


```python
text = "Hello Baby"

lastIndex = len(text) - 1
reverseText = ""
for index in range(len(text)):
    reverseText += text[lastIndex - index]
print(reverseText)
# Output: "ybab olleH"
```
# Excercise 3
- 3 Find index of odd number
arr = [5,7,8,4,3]

 Output: [ 0 , 1 , 4]

# Code
```python
arr = [5,7,8,4,3]
indexOfOdd = []
for i in range(len(arr)):
    if arr[i] % 2 == 1:
        indexOfOdd.append(i)
print(indexOfOdd)
# Output: [ 0 , 1 , 4]
```
# Excercise 4
- 4 find average of array by using function
array = [5,7,8,4,3]

reaslt : 5.4
# Code
```python
arr = [5,7,8,4,3]
average = 0
sum = 0
for value in arr:
    sum += value
average = sum / len(arr)
print(average)
```
# Excercise 5
- 5 print name of array dictionary

result:
    # bopha
    # thida
    # kanha
```python    
arr = [
    {'name': 'bopha', 'age':18},
    {'name': 'thida', 'age':12},
    {'name': 'kanha', 'age':16},
] 
for dics in arr:
    print(dics['name'])
# result:
    # bopha
    # thida
    # kanha
  
```
# Excercise 6
- 6 find sum value of array
arr = [5,7,8,4,3]

Output:27
# Code
```python
arr = [5,7,8,4,3]
sum = 0
for value in arr:
    sum  += value
print(sum)

```
# Excercise 7
- 7 Find Even number this Array:
arr=[5,7,8,4,3]

Expect result is: 8, 4
# Code
```python
arr=[5,7,8,4,3]
for num in arr:
    if num% 2==0:
        print(num)
```
# Excercise 8
- 8 Find minimun number this Array

arr=[10,40,20,4,3]

Expect result is: 3
# Code
```python
arr=[10,40,20,4,3]
min = arr[0]
for num in arr:
    if num < min:
        min = num
print(min)
```
# Excercise 9
- 9 @Move one step to right
# Code
```python
arr = [0,0,1,0,0]
isFound = Flase
for i in range(len(arr)-1):
    if arr[i] == 1 and not isFound:
        arr[i] = 0
        arr[i+1]=1
        isFound = True
print(arr)
#Output: [0,0,0,1,0]
```
# Excercise 10
- 10 @Move one step to left
# Code
```python
arr = [0,0,1,0,0]
isFound = Flase
for i in range(len(arr)-1):
    if arr[i] == 1 and not isFound:
        arr[i] = 0
        arr[i-1]=1
        isFound = True
print(arr)
#Output: [0,1,0,0,0]
```
# Excercise 11
- 11 Find Maximam number
# Code
```python
arr = [10,40,20,4,3]
max = arr[0]
for value in arr:
    if value > max:
        max = value
print(max)
```
> Output:40


# Excercise 12
- 12 Sum value row in Array 2D
```python
arr2D = [
    [1,2,3],
    [4,5,6],
    [7,8,9],
]
sum = 0
arr = []
for row in range(len(arr2D)):
    for col in range(len(arr2D[row])):
        sum += arr2D[row][col]
    arr.append(sum)
    sum = 0
print(arr)
```
> Output:[6,15,24]


