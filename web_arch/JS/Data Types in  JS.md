###### In JavaScript, data types are split in two categories. We have **primitive data types** and **reference data types**.
### Primitive data types
- These data types are pretty simple, and are sometimes treated as the lowest level of implementation of a programming language
- These are not objects and don't have any methods.
- change a primitive variable, you are not modifying the original data in memory. You are creating a completely new piece of data and changing where the variable points

#### How are primitive data types treated in JavaScript?
- When we declare a primitive data types in JS, it's stored on a stack.
- these data types is identified by the variables names we used for declaration in the our programs. With each new primitive data type we create it's added to the stack.
#### example
`numTwo` does **not** change when `numOne` is updated, because `numTwo = numOne` copies the value, not the reference.

```JS
let numOne = 50;
let numTwo = numOne;
numOne = 100;
```
After this:
- `numOne` is `100`
- `numTwo` stays `50`
So both variables are independent.

#### How Primitives Work in Memory (Stack)
Primitives are stored as fixed, unchanging values in the system's Stack memory

```JS
let name = "Alex";
name = "John";
```

##### Here is exactly what happens under the hood:
1. JavaScript allocates a spot in memory and stores the string `"Alex"`. The variable `name` points to it.
2. When you change it to `"John"`, JavaScript **does not** erase `"Alex"` and type `"John"` over it.
3. Instead, it creates a brand new string `"John"` in a new memory slot and updates `name` to point there.
4. The original `"Alex"` remains unchanged until the system cleans it up (Garbage Collection)
---
### Reference data types
- These data types unlike primitive data types, are dynamic i.e. they don't have a fixed size.
- Most of these are considered as object and therefore have methods.
#### difference between primitive and reference data types?
- difference comes in when we store a reference data type, it's not directly stored in the stack like primitives.
- When we create a object(*a object is a reference data type*), The object itself is stored on a heap, and its pointer is stored on a stack
- The pointer is identified by the object's variable name, and points to that object.

#### example
`object2` **does** change when `object1` is updated, because `object2 = object1` copies the **reference**, not the object.

Example:
```JS
let object1 = {
  name: "Bingeh",
  age: 18
};

let object2 = object1;
object1.age = 20;
```

After this:
- `object1.age` is `20`
- `object2.age` is also `20`

So both variables reference the **same object**, and changes through one are visible through the other.

---
### Core Differences

| Feature        | Primitive Types                    | Non-Primitive Types(Reference data types) |
| -------------- | ---------------------------------- | ----------------------------------------- |
| **Mutability** | **Immutable** (cannot be modified) | **Mutable** (can be modified)             |
| **Storage**    | Stored **by value** in the Stack   | Stored **by reference** in the Heap       |
| **Copying**    | Creates an **independent copy**    | Copies the **memory address** pointer     |
| **Properties** | No methods or properties           | Can contain properties and methods        |
### Primitive Data Types
Primitive data types represent a single value at the lowest level of the language.
- **Number**: Handles integers and decimals up to 2⁵³ - 1. Includes special values like `NaN` and `Infinity`.
- **String**: Textual data wrapped in single quotes, double quotes, or backticks.
- **Boolean**: Represents a logical entity with only two choices: `true` or `false`.
- **Undefined**: Assigned automatically to variables that are declared but not initialized.
- **Null**: Represents an intentional, explicit absence of any object value.
- **`BigInt`**: Handles whole numbers larger than the safe integer limit of the `Number` type (written with an `n` suffix).
- **Symbol**: Generates a completely unique, anonymous identifier, often used for secure object keys

```javascript
let count = 42;          // Number
let name = "Alex";       // String
let isActive = true;     // Boolean
let unassigned;          // Undefined
let emptyValue = null;   // Null
let bigNum = 900719n;    // BigInt
let id = Symbol("id");   // Symbol
```
---
### Non-Primitive Data Types
Non-primitive data types are all categorized under the overarching **Object** type.
- **Object**: A collection of key-value pairs used to group related data.
- **Array**: An ordered, index-based list used to store collections of multiple elements.
- **Function**: A callable block of code that is treated as a first-class object in JavaScript.
- **Specialized Objects**: Built-in structures such as `Date`, `RegExp`, `Map`, and `Set`
```javascript
// Object
let user = { name: "Alex", age: 30 }; 

// Array 
let colors = ["red", "green", "blue"]; 

// Function
function greet() { return "Hello!"; } 
```
---
# `var`
1. **`var` declaration**

- Declares a **function-scoped** or **global-scoped** variable.
- Can be initialized immediately or left as `undefined`.
- **Return value:** `undefined` because `var` is a statement.
- **Mutates original data structure:** not applicable; it binds a name to a value.

```JS
var x = 1;
console.log(x); // 1
```

2. **Scope**

- `var` is scoped to the **nearest function body** or **static initialization block**.
- In scripts, top-level `var` becomes global scope; in modules/CommonJS, top-level `var` stays module-scoped.
- Blocks like `if`, `for`, `try...catch`, and `switch` **do not create block scope** for `var`.
- **Edge case:** a `var` inside a block is still visible outside that block.

```JS
if (true) {
  var a = 5;
}
console.log(a); // 5
```

3. **Hoisting**

- `var` declarations are **hoisted** to the top of their current scope.
- Only the **declaration** is hoisted, not the **assignment**.
- Before assignment, the value is `undefined`, not a `ReferenceError`.
- **Edge case:** hoisting applies only within the current script, not across separate `<script>` tags.

```JS
console.log(x); // undefined
var x = 3;
console.log(x); // 3
```

4. **Redeclaration**

- Re-declaring the same `var` variable in the same scope is allowed.
- A redeclaration without initializer does **not** reset the value.
- `var` can share scope with a function declaration.
- `var` cannot be in the same scope as `let`, `const`, `class`, or `import`.
- **Edge case:** `var` can reuse a function parameter name.

```JS
var a = 1;
var a = 2;
console.log(a); // 2
```

5. **Globals and assignment trap**

- In a script, top-level `var` creates a **non-configurable property** on `globalThis`.
- It cannot be deleted with `delete`.
- `var x = y = 1` is a common trap:
    - `x` is declared locally.
    - `y` becomes an **implicit global** in non-strict mode.
    - In strict mode, it throws a `ReferenceError`.
- **Return value:** still `undefined` for the declaration statement.

```Js
var x = y = 1;
console.log(x, y); // 1 1
```

6. **Multiple declarations and destructuring**

- `var` supports multiple bindings in one statement.
- Later initializers can refer to earlier bindings in the same list.
- `var` also supports **destructuring binding patterns**.

```JS
var a = 0, b = 0;
console.log(a, b); // 0 0
```

7. **Classic interview example**

- `var` does **not** respect block scope, so a value changed inside an `if` stays changed outside.
- **Edge case:** this is one of the main reasons `let` is preferred for block-scoped variables.

```JS
var x = 1;

if (x === 1) {
  var x = 2;
  console.log(x); // 2
}

console.log(x); // 2
```

# `let`
1. **`let` declaration**

- Declares a **re-assignable, block-scoped** local variable.
- Can be initialized immediately or left as `undefined`.
- **Return value:** `undefined` because `let` is a statement.
- **Mutates original data structure:** not applicable; it binds a name to a value.

```Js
let x = 1;
x = 2;
console.log(x); // 2
```

2. **Scope**

- `let` is scoped to the **nearest block, switch, try...catch, for header, function body, static block, module, or script**.
- Unlike `var`, it stays inside `{}` blocks.
- **Edge case:** inner block `let` shadows outer `let` without changing it.

```Js
let x = 1;

if (true) {
  let x = 2;
  console.log(x); // 2
}

console.log(x); // 1
```

3. **Temporal Dead Zone (TDZ)**

- A `let` binding exists from the start of its scope, but cannot be used until the declaration line is reached.
- Accessing it before initialization throws `ReferenceError`.
- `typeof` on a TDZ variable also throws `ReferenceError`.
- **Edge case:** `let` is often described as “not hoisted,” but the binding is created before execution reaches the line.

```Js
{
  console.log(a); // ReferenceError
  let a = 10;
}
```

4. **Redeclaration**

- `let` cannot be redeclared in the same scope.
- It cannot share the same scope with `var`, `const`, `class`, `import`, or another `let`. *here it mean there can't a same named variable*
- It also cannot reuse a function parameter name or catch binding name in the same scope.
- **Edge case:** `switch` has one block, so repeated `let` names across cases can conflict unless each case is wrapped in `{}`.

```Js
{
  let a = 1;
  let a = 2; // SyntaxError
}
```

5. **Global object behavior**

- Top-level `let` in a script does **not** create a property on `globalThis`.
- This differs from top-level `var`.
- **Return value:** still `undefined` for the declaration statement.

```Js
var x = "global";
let y = "global";

console.log(globalThis.x); // "global"
console.log(globalThis.y); // undefined
```

6. **Common interview example**

- `let` fixes the block-scope problem that `var` has.
- Same identifier inside a block creates a **new variable**, not the same one.
- **Edge case:** in `for...of` / `for...in`, the loop variable is block-scoped per iteration header.

```
let x = 1;

if (x === 1) {
  let x = 2;
  console.log(x); // 2
}

console.log(x); // 1
```

7. **Multiple bindings and destructuring**

- `let` supports comma-separated binding lists.
- Later initializers can refer to earlier bindings in the same declaration.
- It also supports `destructuring patterns`.
- **destructuring** syntax is a JavaScript syntax that makes it possible to unpack values from arrays, or properties from objects, into distinct variables.
```JS
const user = { name: 'Alice', age: 25, city: 'Punjab' }; 
// Basic pattern 
const { name, age } = user;
```
- **Edge case:** the commas are not comma operators.

```
let a = 1, b = a + 1;
console.log(a, b); // 1 2
```

# `const`

1. **`const` declaration**

- Declares a **block-scoped** local variable whose **binding cannot be reassigned** after initialization; the value is fixed by reference, not necessarily deeply immutable. **Return value:** `undefined`. **Mutates original data structure:** the binding does not mutate anything by itself.
- **Interview point:** `const` means the identifier cannot be pointed to a new value; for objects and arrays, their contents can still change.

```
const number = 42;

try {
  number = 99;
} catch (err) {
  console.log(err.message); 
  // TypeError: Assignment to constant variable.
}

console.log(number); // 42
```

2. **Block scope + TDZ**

- `const` is **block-scoped** like `let`, and it is subject to the **temporal dead zone** until execution reaches the declaration line. Access before initialization throws `ReferenceError`.
- **Interview point:** `const` is often treated as “not hoisted” in practice, but the binding exists before initialization and cannot be used early.

```
{
  // console.log(x); // ReferenceError
  const x = 10;
  console.log(x); // 10
}
```

3. **Initializer required**

- A `const` declaration **must** have an initializer in the same statement; `const x;` is a syntax error.
- **Interview point:** this is different from `let` and `var`, which can be declared without a value.

```
const FOO = 1;
console.log(FOO); // 1
```

4. **Redeclaration rules**

- `const` cannot be redeclared in the same scope, and it cannot share that scope with another `let`, `const`, `var`, `class`, `function`, or `import` declaration of the same name.
- **Interview point:** this is a lexical-scope rule, so block boundaries matter; a new block can reuse the same name.

```
const a = 1;

{
  const a = 2;
  console.log(a); // 2
}

console.log(a); // 1
```

5. **Objects and arrays**

- `const` protects the **binding**, not the object or array contents; you cannot reassign the variable, but you can still update properties or mutate array contents.
- **Interview point:** to make an object immutable, use `Object.freeze()`; `const` alone does not do that.

```
const user = { name: "Ash" };
user.name = "Ashish";

console.log(user.name); // Ashish
```

6. **Global object and destructuring**

- Top-level `const` in a script does **not** create a property on `globalThis`, unlike top-level `var`.
- `const` also supports **binding lists** and **destructuring**. Later initializers can refer to earlier bindings in the same declaration list.

```
const result = /(a+)(b+)(c+)/.exec("aaabcc");
const [, a, b, c] = result;

console.log(a, b, c); // aaa b cc
```