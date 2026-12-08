1. **JavaScript Type Conversion**

- Type coercion is the **automatic/implicit** conversion of a value from one type to another; type conversion may be **implicit or explicit**.
- **Return value:** depends on the expression being evaluated, not on the conversion rule itself.
- **Mutates original data structure:** no; conversion creates a new value/result.

2. **Implicit Conversion (Coercion)**

- JavaScript coerces values automatically in many expressions, especially arithmetic, comparison, and Boolean contexts.
- `+` with a string performs **string concatenation**; other arithmetic operators usually convert strings to numbers.
- `==` performs type conversion before comparing; `===` does **not**.
- **Interview edge case:** avoid relying on `==` in machine coding unless the coercion behavior is intentionally required.

```
console.log(5 + "5"); // "55"
console.log("37" - 7); // 30
console.log(5 == "5"); // true
console.log(5 === "5"); // false
```

3. **Boolean Coercion**

- In Boolean contexts, JavaScript converts values to truthy/falsy values automatically.
- Falsy values include `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`, and `document.all`.
- **Interview point:** `Boolean("0")` is `true` because non-empty strings are truthy.

```
console.log(Boolean(""));   // false
console.log(Boolean("0"));  // true
console.log(Boolean(0));    // false
```

4. **Explicit Conversion to String**

- Use `String(value)` or `value.toString()` to convert to a string; concatenating with `""` also converts in practice.
- **Interview edge case:** `toString()` can fail on `null`/`undefined`, while `String(value)` is safer for general conversion.

```
const n = 123;
console.log(String(n));   // "123"
console.log(n.toString()); // "123"
```

5. **Explicit Conversion to Number**

- Use `Number(value)` for general number conversion. `parseInt()` is for integers, `parseFloat()` is for decimal parsing.
- `Number("123")` becomes `123`; failed conversion gives `NaN`. `Number(true)` becomes `1`, `Number(false)` becomes `0`.
- **Interview edge case:** `parseInt()` should usually be given a **radix**.

```
console.log(Number("123"));     // 123
console.log(parseInt("12.34"));  // 12
console.log(parseFloat("12.34")); // 12.34
```

6. **Explicit Conversion to Boolean**

- Use `Boolean(value)` when you want a clear truthy/falsy conversion.
- **Interview point:** empty strings, `0`, `null`, `undefined`, and `NaN` become `false`; almost everything else becomes `true`.

```
console.log(Boolean("Hello")); // true
console.log(Boolean(""));      // false
console.log(Boolean(0));       // false
```

7. **High-Frequency Interview Traps**

- `==` compares after coercion; `===` compares without coercion.
- `Number("")` becomes `0`, which surprises many candidates.
- `Boolean("false")` is `true` because it is a non-empty string.
- `NaN` is the result of failed numeric conversion and is contagious in arithmetic.

```
console.log(Number(""));        // 0
console.log(Boolean("false"));   // true
console.log(Number("abc"));     // NaN
```