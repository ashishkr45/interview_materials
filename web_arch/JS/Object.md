1. **JavaScript Object**

- An **Object** is a collection of **key-value pairs** used to store structured data and complex entities.
- Keys are **strings or Symbols** (numeric keys are converted to strings internally).
- Objects can be created using **object literals `{}`**, `new Object()`, or `Object.create()`.
- **Mutates original data structure:** Depends on the operation.
- **Return value:** N/A (Object is a data type, not a function).
- **Interview point:** Objects are **reference types**, so assigning one object to another copies the reference, not the object.

```
const user = {
  name: "Ash",
  age: 21
};

console.log(user);

// { name: "Ash", age: 21 }
```

---

2. **Objects are Reference Types (Very Common Interview Question)**

- Variables store a **reference (memory address)** to the object, not the object itself.
- Copying an object variable copies only the reference.
- **Mutates original object:** ✅ Yes (through any reference pointing to it).
- **Interview point:** One of the most frequently asked JavaScript interview questions.

```
const obj1 = { a: 1 };
const obj2 = obj1;

obj2.a = 100;

console.log(obj1.a); // 100
console.log(obj2.a); // 100
```

---

3. **Property Access**

- Properties can be accessed using:
    - Dot notation (`obj.name`)
    - Bracket notation (`obj["name"]`)
- Use bracket notation when:
    - Property name is dynamic.
    - Property contains spaces or special characters.
- **Interview point:** Bracket notation accepts any expression.

```
const user = {
  name: "Ash"
};

const key = "name";

console.log(user.name);    // Ash
console.log(user[key]);    // Ash
```

---

4. **Adding, Updating & Deleting Properties**

- Objects are mutable.
- Properties can be added, updated, or removed at runtime.
- `delete` removes a property.
- **Mutates original object:** ✅ Yes.
- **Return value:** `delete` returns `true` if deletion succeeds.

```
const user = {
  name: "Ash"
};

user.age = 21;
user.name = "Ashish";

delete user.age;

console.log(user);

// { name: "Ashish" }
```

---

5. **Object Creation Methods**

- `{}` → Fastest and most commonly used.
- `new Object()` → Constructor syntax (rarely used).
- `Object.create(proto)` → Creates an object with the specified prototype.
- `Object.create(null)` → Creates a **null-prototype object** with no inherited properties.
- **Interview point:** `Object.create(null)` is commonly used for hash maps to avoid prototype pollution.

```
const obj1 = {};
const obj2 = new Object();
const obj3 = Object.create(null);

console.log(obj1);
console.log(obj2);
console.log(obj3);
```

---

6. **Prototype Chain**

- Nearly every JavaScript object inherits from `Object.prototype`.
- Property lookup follows the prototype chain until the property is found or reaches `null`.
- **Interview point:** Prototype inheritance is one of JavaScript's core concepts.
- **Edge case:** Objects created with `Object.create(null)` do **not** inherit from `Object.prototype`.

```
const obj = {
  name: "Ash"
};

console.log(obj.toString());

// "[object Object]"
```

---

7. **Own Properties vs Inherited Properties**

- **Own property:** Exists directly on the object.
- **Inherited property:** Comes from the prototype chain.
- Use `Object.hasOwn()` to check only own properties.
- **Interview point:** Prefer `Object.hasOwn()` over `hasOwnProperty()` because it works even if `hasOwnProperty` is overridden.

```
const parent = {
  country: "India"
};

const child = Object.create(parent);
child.name = "Ash";

console.log(Object.hasOwn(child, "name"));     // true
console.log(Object.hasOwn(child, "country"));  // false
```

---

8. **Enumerability**

- Only **enumerable** properties appear in:
    - `Object.keys()`
    - `Object.values()`
    - `Object.entries()`
    - `for...in`
- Non-enumerable properties are skipped.
- **Interview point:** Property descriptors control enumerability.

```
const obj = {};

Object.defineProperty(obj, "secret", {
  value: 123,
  enumerable: false
});

console.log(Object.keys(obj));

// []
```

---

9. **Object Equality (Most Asked Interview Question)**

- Objects are compared by **reference**, not by value.
- Even two identical objects are not equal unless they reference the same object.
- **Interview point:** `===` compares references for objects.

```
const obj1 = { a: 1 };
const obj2 = { a: 1 };
const obj3 = obj1;

console.log(obj1 === obj2); // false
console.log(obj1 === obj3); // true
```

---

10. **Shallow Copy**

- Common ways:
    - Spread operator (`...`)
    - `Object.assign()`
- Only the first level is copied.
- Nested objects still share references.
- **Mutates original object:** ❌ No (top level).
- **Interview point:** A favorite machine coding and LLD interview question.

```
const obj1 = {
  a: 1,
  b: {
    c: 2
  }
};

const obj2 = { ...obj1 };

obj2.b.c = 100;

console.log(obj1.b.c); // 100
```

---

11. **Deep Copy**

- Creates completely independent nested objects.
- Modern approach:
    - `structuredClone()`
- Older approaches:
    - `JSON.parse(JSON.stringify())` (has limitations).
- **Interview point:** `structuredClone()` preserves more built-in types and handles circular references better than the JSON approach.

```
const obj1 = {
  a: 1,
  b: {
    c: 2
  }
};

const obj2 = structuredClone(obj1);

obj2.b.c = 100;

console.log(obj1.b.c); // 2
```

---

12. **Common Static Object Methods (High Interview Frequency)**

- `Object.keys()` → Returns own enumerable keys.
- `Object.values()` → Returns own enumerable values.
- `Object.entries()` → Returns own enumerable `[key, value]` pairs.
- `Object.fromEntries()` → Converts key-value pairs into an object.
- `Object.assign()` → Shallow copy/merge.
- `Object.hasOwn()` → Checks own property.
- **Interview point:** These methods return **new arrays/objects** and do **not** mutate the original object (except `Object.assign(target, ...)`, which mutates the target).

```
const obj = {
  name: "Ash",
  age: 21
};

console.log(Object.keys(obj));    // ["name", "age"]
console.log(Object.values(obj));  // ["Ash", 21]
console.log(Object.entries(obj)); // [["name", "Ash"], ["age", 21]]
```

# Loop Through an Object
### 1. `for...in` Loop

- **Description:** Iterates over all enumerable string properties of an object, including inherited ones.
- **Technical Depth:** Core interview trap. It traverses the prototype chain. You must guard it using `Object.hasOwn(obj, key)` (modern) or `obj.hasOwnProperty(key)` to prevent processing inherited properties.
- **Returns:** `undefined` (used for control flow, not data extraction).
- **Mutation:** Does not mutate the original object.
- **Edge Cases:** Completely ignores `Symbol` keys. Vulnerable to prototype pollution if unguarded.

```JavaScript
const user = { name: "Alice" };
Object.prototype.hacked = "malicious"; // Prototype pollution

for (let key in user) {
  if (Object.hasOwn(user, key)) {
    console.log(key, user[key]); 
    // output: "name" "Alice"
  }
}
```

### 2. `Object.keys()`

- **Description:** Extracts an object's own enumerable string keys into an array.
- **Technical Depth:** The standard, safe way to loop objects. Does not traverse the prototype chain. Enables standard array methods (`.map()`, `.forEach()`, `.reduce()`). Keys are ordered chronologically for strings, but numerically for integer-like keys.
- **Returns:** A new array of strings.
- **Mutation:** Does not mutate the original object.
- **Edge Cases:** Silently ignores non-enumerable properties and `Symbol` keys.

```JavaScript
const scores = { math: 90, 1: 100 };
Object.defineProperty(scores, 'hidden', { value: 0, enumerable: false });

const keys = Object.keys(scores);
console.log(keys); 
// output: ["1", "math"] (Note: integer keys are sorted first)
```

### 3. `Object.values()`

- **Description:** Extracts an object's own enumerable string property values into an array.
- **Technical Depth:** Counterpart to `Object.keys()`. Best used when the keys don't matter, such as aggregating totals or finding max/min values in a dataset.
- **Returns:** A new array of values.
- **Mutation:** Does not mutate the original object.
- **Edge Cases:** Ignores values attached to `Symbol` keys or non-enumerable properties. Order matches `Object.keys()`.

```JavaScript
const population = { male: 4, female: 93, others: 10 };

const values = Object.values(population);
const total = values.reduce((sum, val) => sum + val, 0);

console.log(total); 
// output: 107
```
### 4. `Object.entries()`
- **Description:** Converts an object into an array of `[key, value]` pair arrays.
- **Technical Depth:** Extremely powerful for ES6 array destructuring within a `for...of` loop. It is also the exact format required to instantly convert a plain object into a `Map`.
- **Returns:** A new array of nested two-element arrays.
- **Mutation:** Does not mutate the original object.
- **Edge Cases:** Ignores inherited, non-enumerable, and `Symbol` keys.

```JavaScript
const roles = { admin: 1, user: 2 };

// 1. Iteration with destructuring
for (const [key, value] of Object.entries(roles)) {
  console.log(key, value); 
  // output: "admin" 1
  // output: "user" 2
}

// 2. Direct Map conversion
const roleMap = new Map(Object.entries(roles));
console.log(roleMap.get('admin')); 
// output: 1
```


