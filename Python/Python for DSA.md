### Variable declaration and array operations
- there's not proper type it's automatically figured out by python
- array are called list

```python
a = [1, "fub", "btb"]
b = a # dosn't make a diff list b refer to a

b.append("bsdk")
print(a) # 1, "fub", "btb", "bsdk"

b = a.copy() # this make a separate list
```

```python
n = int(input("Enter a intgeral value: ")) # reads only int
```

```python
res_float = 5 / 2 # 2.5, returns a float answer
res_int = 5 // 2 # 2, returns intgral value

abs(-10) # return: 10
```

```Python
x = 10
name = "Ash"
flag = True # 'T' is uppercase

x = None # eqivalent to null

a, b = "ashish", 11

arr = [10, 20, 30] # no {} here
arr[1] # 20
arr[-1] # 30 the last element
arr[-2] # 20 gives the second-to-last

arr[0] = 67 # updated array: [67, 20, 30]

len(arr) # returns the no. of items or elem of any std. data structure

arr.append(69) # adds at the last same as push_back(69);
arr.insert(1, 88) # adds a elem at idx 1 and also moves all the elem by one elem, time complexity: O(n)

arr.pop() # removes and return the last elem
arr.pop(0) # also removes index, takes O(n) 

arr.remove(20) # removes the first occ of 20, time complexity O(n)
```
### conditionals and loops
```
C++  Python 
&&    and 
||    or 
!     not
```

- `==` in python `is`
	`x is None`

```Python
arr = [4, 5, 67, 69, 88]

if 5 in arr # return a bool values take O(n)

for x in arr:
	print(x) # loops through all elem and prints
	
print(range(5)) # range(0, 5)
range(2, 6) # 2 3 4 5

for i in range(len(arr)):
	print(arr[i])
	
for i, x in enumerate(arr): # gives idx + value
  print(f"{i}: {x}")
```

### sort
- **`end` parameter controls what gets printed at the very end of a `print()`
```Python
arr1 = [4, 23, 0, 1, 45, 69]
print("og arr: ", arr1) # og arr:  [4, 23, 0, 1, 45, 69]
arr1.sort()

for i, x in enumerate(arr1):
  print(f"{i}: {x}", end=", "); # 0: 0, 1: 1, 2: 4, 3: 23, 4: 45, 5: 69,
  
# sort in descending
arr.sort(reverse=True)

sorted_Arr = sorted(arr) # unlike sort it resturns and new sorted arr 
dec_sorted_arr = sorted(arr, reverse=True)
```

### max, min and sum
- **`min(arr) `(O(N)` time**  
    Python starts at the first number and checks each subsequent number one by one to see if it is smaller than the current minimum.
- **`max(arr)` O(N) time**  
    Just like `min()`, Python scans the entire array from start to finish to keep track of the largest number.
- **`sum(arr)` O(N) time**  
    Python loops through every element in the array and adds it to a running total.

## String
- indexing works same as the array and loop too
- string are *`immutable`* in python
- to conversion btw lowercase and uppercase, `s.lower()` and `s.upper()`.
```Python
s = "hello" # indexing works same as the array and loop too

for x in s:
	print(x)
	
charS = list(s) # turns string into a list of chat
print(charS) # ['h', 'e', 'l', 'l', 'o']

s_new = "".join(charS) # opposit of list, convert list to str

hello_world_war_3 = " ".join(["there", "should", "be", "a", "war"])
print(hello_world_war_3) # there should be a war

split_world = hello_world_war_3.split()
print(split_world) # ["there", "should", "be", "a", "war"]
```

## Dictionaries
- these are hashmap, of python
```Python
freq = {}
freq["apple"] = 5 # key: apple, value: 5

freq.get("apple", 0) # give value of apple, if dosen't exist give me 0

freq.keys() # returns all the keys
freq.values() # returns all the values
```
- how to do this, "Get the current count of `x`; if there isn't one, use 0; then increase it by 1."
```Python
freq["a"] = freq.get("a", 0) + 1
```
- printing the key and value
```Python
for key, value in freq.items():
	print(f"{key}: {value}")
```
- dose this exist?
```python
if x in freq:
	count++
```
- deleting a key: `del freq["a"]`
## Set
```python
seen = set()

# adding keys in the set
seen.add(5)
seen.add(67)
seen.add(56)

# checking if it exits
if x in seen:
	print(x)
	
if x not in seen:
    print(f"{x} does not exist in the set")
```
- `set.remove()` vs `set.discard()`
```python
seen.remove(x)
```
throws an error if `x` doesn't exist.
```python
seen.discard(x)
```
does nothing if `x` doesn't exist.

## tuple
- a fixed collection which cannot be modified
```python
pair = (10, 20)
```

## Lambda fn
```python
lambda x: x[0] # a function that takes x and returns x[0]

arr.sort(key = lamdba x: x[0]) # Sort `arr` using the first elem of each item.

```