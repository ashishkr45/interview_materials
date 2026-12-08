1. **`length`**  
    `length` is a property, not a method. It gives the number of elements in the array and is the fastest way to inspect array size.

```
let a = ["HTML", "CSS", "JS", "React"];
console.log(a.length); // 4
```

2. **`toString()`**  
    Converts the array into a string. It uses commas by default and does not mutate the original array; nested arrays are also converted recursively into a comma-separated string.

```
let a = ["HTML", "CSS", "JS", "React"];
let s = a.toString();
console.log(s); // "HTML,CSS,JS,React"
```

3. **`join()`**  
    Creates a string from all array elements using the separator you pass in. Unlike `toString()`, you control the delimiter, and it still does not mutate the original array.

```
let a = ["HTML", "CSS", "JS", "React"];
console.log(a.join("|")); // "HTML|CSS|JS|React"
```

4. **`delete` operator**  
    This is not an array method. It removes an object property, returns `true` on success, and does not directly free memory.

```
let emp = {
  firstName: "Riya",
  lastName: "Kaur",
  salary: 40000
};

console.log(delete emp.salary); // true
console.log(emp); // { firstName: "Riya", lastName: "Kaur" }
```

5. **`concat()`**  
    Merges two or more arrays into a new array. It does not mutate the original arrays, and the copy is shallow, so nested object references are preserved.

```
let a1 = [11, 12, 13];
let a2 = [14, 15, 16];
let a3 = [17, 18, 19];

let newArr = a1.concat(a2, a3);
console.log(newArr); // [11, 12, 13, 14, 15, 16, 17, 18, 19]
```

6. **`flat()`**  
    Creates a new array by removing nested array levels up to the depth you specify. It is also a copying method, and `flat(Infinity)` removes all nesting.

```
const a1 = [["1", "2"], ["3", "4", "5", ["6"], "7"]];
const a2 = a1.flat(Infinity);
console.log(a2); // ["1", "2", "3", "4", "5", "6", "7"]
```

7. **`push()`**  
    Adds one or more elements to the end of the array and returns the new length. This mutates the original array.

```
let a = [10, 20, 30, 40, 50];
a.push(60);
a.push(70, 80, 90);
console.log(a); // [10, 20, 30, 40, 50, 60, 70, 80, 90]
```

8. **`unshift()`**  
    Adds one or more elements to the beginning of the array and returns the new length. This mutates the original array and shifts existing indexes to the right.

```
let a = [20, 30, 40];
a.unshift(10, 20);
console.log(a); // [10, 20, 20, 30, 40]
```

9. **`pop()`**  
    Removes the last element and returns it. It mutates the array and shortens its length by one.

```
let a = [20, 30, 40, 50];
a.pop();
console.log(a); // [20, 30, 40]
```

10. **`shift()`**  
    Removes the first element and returns it. It mutates the array and shifts every remaining element left by one index.

```
let a = [20, 30, 40, 50];
a.shift();
console.log(a); // [30, 40, 50]
```

11. **`splice()`**  
    This is the in-place insert/delete method. It can remove, replace, or insert elements at any index, and it returns the deleted elements array.

```
let a = [20, 30, 40, 50];

a.splice(1, 3); // removes 30, 40, 50
console.log(a); // [20]

a.splice(1, 0, 3, 4, 5); // inserts without deleting
console.log(a); // [20, 3, 4, 5]
```

12. **`slice()`**  
    Returns a shallow copy of a portion of the array from `start` to `end - 1`. It does not mutate the original array.

```
const a = [1, 2, 3, 4, 5];
const res = a.slice(1, 4);
console.log(res); // [2, 3, 4]
console.log(a);   // [1, 2, 3, 4, 5]
```

13. **`some()`**  
    Returns `true` as soon as one element passes the test, otherwise `false`. It is short-circuiting, so it stops early on the first match and does not mutate the array.

```
const a = [1, 2, 3, 4, 5];
let res = a.some((val) => val > 4);
console.log(res); // true
```

14. **`map()`**  
    Creates a new array by transforming each element with a callback. It is the standard one-to-one transformation method, and it does not mutate the original array.

```
let a = [4, 9, 16, 25];
let sub = a.map(Math.sqrt);
console.log(sub); // [2, 3, 4, 5]
```

15. **`filter()`**  
    Creates a new array containing only the elements that pass the condition. It is used when you want to keep some items and discard the rest without changing the original array.

```
let a1 = [1, 2, 3, 4, 5];
let a2 = a1.filter((num) => num > 1);
console.log(a2); // [2, 3, 4, 5]
```

16. **`reduce()`**  
    Reduces the array to one final value by carrying an accumulator from left to right. Interviewers often ask about the optional initial value, because calling `reduce()` on an empty array without one throws an error.

```
let a = [88, 50, 25, 10];
let sub = a.reduce((tot, num) => tot - num);
console.log(sub); // 3
```

17. **`reverse()`**  
    Reverses the array in place and returns the same array reference. This mutates the original array, so use it only when in-place change is intended.

```
let a = [1, 2, 3, 4, 5];
a.reverse();
console.log(a); // [5, 4, 3, 2, 1]
```

18. **`values()`**  
    Returns an iterator over the array values, not a plain array. You usually consume it with `for...of`, spread syntax, or `Array.from()`.

```
const a = ["Apple", "Banana", "Cherry"];
const res = a.values();

for (const value of res) {
  console.log(value);
  // Apple
  // Banana
  // Cherry
}
```