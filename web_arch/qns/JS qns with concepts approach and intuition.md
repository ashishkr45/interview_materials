# 2632. Curry
## Problem Description

This problem asks you to implement a **curry** function that transforms a regular function into a curried version.

**What is currying?** Currying is a technique where a function that takes multiple arguments is transformed into a sequence of functions, each taking a single argument (or partial arguments).

**Requirements:**
- Given a function `fn`, return a curried version of it
- The curried function should accept fewer than or equal to the number of parameters as the original function
- If enough arguments are provided, it should return the final result
- If not enough arguments are provided, it should return another function waiting for the remaining arguments.
**Example behavior:** If you have an original function `sum(a, b, c)` that takes 3 arguments, after currying it to `csum`, you can call it in multiple ways:

- `csum(1)(2)(3)` - one argument at a time
- `csum(1)(2, 3)` - one argument, then two arguments
- `csum(1, 2)(3)` - two arguments, then one argument
- `csum(1, 2, 3)` - all three arguments at once

All these different calling patterns should produce the same result as calling the original 
`sum(1, 2, 3)`.

### Intuition:
This problem is part of the **functional Programming** design pattern.
##### *functional Programming* 
a **declarative software development** approach that constructs programs by composing **pure functions**
* __declarative software development__*: a programming paradigm where you define _what_ the application should accomplish rather than _how_ to do it step-by-step.
* *__Pure Function__*: a block of code that consistently returns the same output for the same arguments

What we want to achieve is that we want to make a separate function call for every single parameter without changing the end result. *something like below*
```JS
function add(a, b) { return a + b }

add(1, 2, 3) // we don't want this
add(1)(2)(3) // we need to achieve this 
add(1, 2)(3) // or even this
add(1)(2, 3)
```

`add(1)(2)` what's happening here is that when we call this `add(1)` this return another function which takes `(2)` as the parameter and return the result and this goes on.

A **Curried function** is similar to **Higher order function** the difference is that is that the parameter doesn't  have to be another function but the return value is a function.
* ***Curried Function***: functional programming technique that transforms a function with multiple parameters into a sequence of nested functions, each taking a single argument
* ***Higher Order Function***: function that either **accepts one or more functions as arguments**, **returns a function as its result**, or both. 

# 2715. Timeout Cancellation

Given a function `fn`, an array of arguments `args`, and a timeout `t` in milliseconds, return a cancel function `cancelFn`.

After a delay of `cancelTimeMs`, the returned cancel function `cancelFn` will be invoked.

`setTimeout(cancelFn, cancelTimeMs)`

Initially, the execution of the function `fn` should be delayed by `t` milliseconds.

If, before the delay of `t` milliseconds, the function `cancelFn` is invoked, it should cancel the delayed execution of `fn`. Otherwise, if `cancelFn` is not invoked within the specified delay `t`, `fn` should be executed with the provided `args` as arguments.

**Example 2:**

**Input:**` fn = (x) => x**2, args = [2], t = 100`
**Output:**` []`
**Explanation:** 
```JS
const cancelTimeMs = 50;
const cancelFn = cancellable((x) => x**2, [2], 100);
setTimeout(cancelFn, cancelTimeMs);
```

The cancellation was scheduled to occur after a delay of `cancelTimeMs (50ms)`, which happened before the execution of fn(2) at 100ms, resulting in fn(2) never being called.

## what I get from this question:
- We want to make a function cancellable that executes a given function (`fn`) after a specific delay (`t` milliseconds). *this is the normal flow of the execution*.
- Cancel function, `const cancelFn = cancellable((x) => x**2, [2], 100)` this is the function call this'll be executed after 100ms 
- if we don't wanna wait for 100ms and call `cancelFn` before that delay expires, the `cancelFn` should prevent the execution of the delayed function i.e. `(x) => x**2`
- `setTimeout(cancelFn, 20);` calling `cancelFn` before the delay is finished must cancel the execution of the given function.
## Solution:
```JS
var cancellable = function(fn, args, t) {
	let timer = setTimeout(() => {
		fn(...args);
	}, t);
	
	return function() { // returning an anonymous function
		clearTimeout(timer); 
		// we pass the reult of setTimeout i.e. is timerID
	};
};
```
- the result of calling `setTimeout` is a numeric value that represents the ==`timer ID`==.
- We can use this ID to cancel the timer later.
- `clearTimeout`, which is another built-in function that can cancel a timer created by `setTimeout`
- The argument of `clearTimeout` is the ==`timer ID`== that we want to cancel.
- ==`timerId`== is stored in the variable where the `setTimeout` is defined
## Concepts regarding this qns
#### Closures:
-  a closure is a combination of a function and the lexical environment within which that function was declared
- The lexical environment consists of the variables, functions, and scopes available at the time of the closure's creation
  
	****_Working_****:
	- When a function is defined inside another function, a closure is created. The inner function retains a reference to the variables and scope of its outer function.
	- When the outer function finishes executing and returns, the closure is still intact with its captured variables and scope chain.
	- closure allows the inner function to access and manipulate the variables of its outer function, even if the outer function's execution has been completed
	- This behavior is possible because the closure maintains a reference to its outer function's variables and scope chain, preventing them from being garbage collected
- In the context of the problem, ==closures are used to maintain a reference to the timer variable== even after the function that creates the closure has returned.
- This allows the `cancelFn` function to access and modify the timer variable, effectively canceling the execution of the delayed function.

 **Can you explain the concept of "debouncing" and how it relates to the cancellable function with a delay?**
- Debouncing is a programming practice used to ensure that time-consuming tasks do not fire so often, which can be especially valuable in situations such as the handling of user input events where an event might fire frequently and rapidly. The core concept of debouncing is setting a delay before executing the function and then resetting that delay every time the function is requested before the delay expires.
- While a cancellable function with a delay shares similarities with debouncing, as both involve a delayed function execution that can be prevented, they are not inherently linked. A cancellable function is better suited to scenarios where an action or computation can be made obsolete before it's executed. On the other hand, debouncing typically does not involve the explicit creation of a cancellable function; instead, it clears and resets the timer directly within the function.

# 2725. Interval Cancellation

Given a function `fn`, an array of arguments `args`, and an interval time `t`, return a cancel function `cancelFn`.
After a delay of `cancelTimeMs`, the returned cancel function `cancelFn` will be invoked.
`setTimeout(cancelFn, cancelTimeMs)`

The function `fn` should be called with `args` immediately and then called again every `t` milliseconds until `cancelFn` is called at `cancelTimeMs` ms.
**Example 1:**

**Input:** `fn = (x) => x * 2, args = [4], t = 35`
**Output:** 
```JSON
[
   {"time": 0, "returned": 8},
   {"time": 35, "returned": 8},
   {"time": 70, "returned": 8},
   {"time": 105, "returned": 8},
   {"time": 140, "returned": 8},
   {"time": 175, "returned": 8}
]
```
**Explanation:** 
```JS
const cancelTimeMs = 190;
const cancelFn = cancellable((x) => x * 2, [4], 35);
setTimeout(cancelFn, cancelTimeMs);
```

Every 35ms, fn(4) is called. Until t=190ms, then it is cancelled.
1st fn call is at 0ms. fn(4) returns 8.
2nd fn call is at 35ms. fn(4) returns 8.
3rd fn call is at 70ms. fn(4) returns 8.
4th fn call is at 105ms. fn(4) returns 8.
5th fn call is at 140ms. fn(4) returns 8.
6th fn call is at 175ms. fn(4) returns 8.
Cancelled at 190ms

### My Thought
- look similar to previous question solved called Timeout Cancellation the only change which i saw was that i needed to call the function ones immediately as soon as function is invoked
- and then again and again after a interval of `t`ms. 
- so the same logic of Closers can be used to the timer Id of the `setInterval` that'll be use to call the function repletely after a particular interval `t`. 
- return a function that calls `clearTimeout(timer)` ultimately stopping the `setInterval`

```JS
var cancellable = function(fn, args, t) {
    fn(...args);
    const timer = setInterval(() => {
        fn(...args)
    }, t);

    return function() {
        clearTimeout(timer);
    };
};
```

## Editorial of the Qns.
#### Overview:
- You are given a function `fn`, an array of arguments `args`, and an interval time `t` as parameters.  
- You need to implement a function `cancelFn` that calls `fn` immediately with `args` and then schedules subsequent calls to `fn` every `t` milliseconds until `cancelFn` is called.
#### Use Cases:
- **Auto-Saving in Editing Applications:**
	- When working with text editors, document processors, or other content creation tools, it's common to have an auto-save feature that periodically saves changes
	- You can use interval cancellation to schedule auto-saving at regular intervals
	- If the user explicitly saves the document or exits the application, you can cancel the interval to prevent unnecessary saving operations.
- **Animation and Slideshow Timings:**
	- During development, you may want to create animations or slideshows that automatically transition between different states or images
	- Interval cancellation can be used to control the timing of these transitions. If the user interacts with the animation or slideshow, you can cancel the interval to pause or stop the automatic progression.
	
	  Note: For more complex or performance-critical animations, it's recommended to use the `requestAnimationFrame` method instead of `setInterval`, as it provides better performance and efficiency.
- **Time-based Reminders:** 
	- Consider a task management application where users can set reminders for specific tasks. Interval cancellation can be used to trigger reminders at specified intervals
	- Once the user acknowledges the reminder or the task is completed, you can cancel the interval to stop further reminders.
---
	  
## concepts: `setInterval` and `clearInterval`.

##### 1. **`setInterval`:**  
- The `setInterval` function is used to repeatedly execute a function or a code snippet with a fixed time delay between each call. 
- It takes two arguments: the function or code snippet to be executed and the time delay specified in milliseconds.

```javascript
setInterval(function, delay);
```

- The `function` parameter represents the function or code snippet that will be executed at each interval.
- The `delay` parameter specifies the time delay in milliseconds between each execution of the function.

- When `setInterval` is called, it schedules the first execution of the specified function after the initial delay. 
- Subsequent executions will occur repeatedly based on the specified delay.  
- ==`setInterval` returns an interval ID==, which is a unique numeric value. 
- This ID can be used later to identify and control the interval schedule. Also, note that `setInterval` is not totally precise.

##### 2. **`clearInterval`:**  
- The `clearInterval` function is used to cancel a timed, repeating action that was previously established by a call to `setInterval`. 
- It takes the interval ID returned by `setInterval` as an argument.

```javascript
clearInterval(intervalID);
```

- The `intervalID` parameter represents the unique ID returned by the `setInterval` function when the interval was created.  
- By calling `clearInterval` with the appropriate interval ID, you can effectively stop the subsequent executions of the function specified in `setInterval`. 
- It cancels the scheduled interval and prevents any further calls to the specified function.
---
## 2637. Promise Time Limit

Given an asynchronous function `fn` and a time `t` in milliseconds, return a new **time limited** version of the input function. `fn` takes arguments provided to the **time limited** function.

The **time limited** function should follow these rules:

- If the `fn` completes within the time limit of `t` milliseconds, the **time limited** function should resolve with the result.
- If the execution of the `fn` exceeds the time limit, the **time limited** function should reject with the string `"Time Limit Exceeded"`.

**Example 1:**

**Input:** 
```JS
fn = async (n) => { 
  await new Promise(res => setTimeout(res, 100)); 
  return n * n; 
}
```
`inputs = [5]`
`t = 50`
**Output:** 
`{"rejected":"Time Limit Exceeded","time":50}`
**Explanation:**
```JS
const limited = timeLimit(fn, t)
const start = performance.now()
let result;
try {
   const res = await limited(...inputs)
   result = {"resolved": res, "time": Math.floor(performance.now() - start)};
} catch (err) {
   result = {"rejected": err, "time": Math.floor(performance.now() - start)};
}
console.log(result) // Output
```

The provided function is set to resolve after 100ms. However, the time limit is set to 50ms. It rejects at t=50ms because the time limit was reached.

```Ts
type Fn = (...params: any[]) => Promise<any>;

function timeLimit(fn: Fn, t: number): Fn {

    return async function(...args) {

    }
};
```

### My Thoughts
- If the provided function `fn` is resolved under the time `t` we return the value or else we'll return the `TLE`
- with my limited understanding of Promises i came up with this solution
```TS
type Fn = (...params: any[]) => Promise<any>;

	function timeLimit(fn: Fn, t: number): Fn {
	    const rejectPromise = new Promise((resolve, reject) => {
	        setTimeout(reject, t);
	    })
	    
	    return async function(...args) {
	        return Promise.race([fn(...args), rejectPromise])
	            .then((value) => ( return value; })
	            .catch(() => return "Time Limit Exceeded" )
	        );
	    }
};
```
- i got the logic right but some vague syntax can be seen here

## Solution
```Ts
type Fn = (...params: any[]) => Promise<any>;

function timeLimit(fn: Fn, t: number): Fn {
    const rejectPromise = new Promise((resolve, reject) => {
        setTimeout(() => reject('Time Limit Exceeded'), t);
    })
    return async function(...args) {
        return Promise.race([fn(...args), rejectPromise]);
    }
};
```

#### Intuition
* need to limit the execution time of an asynchronous function, we're essentially creating a competition between two events
* the completion of the original function and the expiration of a timer. This naturally leads us to think about racing promises against each other.
* The key insight is that JavaScript's `Promise.race()` method perfectly fits this scenario
*  It takes an array of promises and returns a new promise that resolves or rejects as soon as the first promise in the array settles
### `Promise.race()`
- one of the ==promise concurrency== methods. It's useful when you want the first async task to complete, but do not care about its eventual state (i.e., it can either succeed or fail).
- If the iterable contains one or more non-promise values and/or an already settled promise, then `Promise.race()` will settle to the first of these values found in the iterable.

#### `Promise Class`
* The `Promise` class offers four static methods to facilitate async task **concurrency**:
* what is **concurrency**: Concurrency in JavaScript means ==managing multiple asynchronous tasks so they happen in overlapping timeframes== 
* `Promise.all():` Fulfills when **all** of the promises fulfill; rejects when **any** of the promises rejects.
* `Promise.allSettled():`Fulfills when **all** promises settle.
* `Promise.any():`Fulfills when **any** of the promises fulfills; rejects when **all** of the promises reject.
* `Promise.race()`: Settles when **any** of the promises settles. In other words, fulfills when any of the promises fulfills; rejects when any of the promises rejects.

# 2677. Chunk Array
Given an array `arr` and a chunk size `size`, return a **chunked** array.
A **chunked** array contains the original elements in `arr`, but consists of subarrays each of length `size`. The length of the last subarray may be less than `size` if `arr.length` is not evenly divisible by `size`.
**Example 1:**

**Input:**` arr = [1,2,3,4,5], size = 1`
**Output:** `[[1],[2],[3],[4],[5]]`
**Explanation:** The `arr` has been split into subarrays each with 1 element.

**Example 2:**

**Input:** `arr = [1,9,6,3,2], size = 3`
**Output:** `[[1,9,6],[3,2]]`
**Explanation:** The `arr` has been split into subarrays with 3 elements. However, only two elements are left for the 2nd subarray.

#### My approach
- create a `ansArr` 
- start with loop from index, i 0 to size of `arr`
- create another `arr` for the add `elem` `const subArr = [];`
- now start a loop for j where `j = i` to `arr.length`
- add the `elem` in the `subArr`
- eventually push `subArr` to `ansArr`
```JS
var chunk = function(arr, size) {
    if(arr.length === 0) return [];
    if(size >= arr.length) return [arr]; 

    const ansArr = [];
    for(let i = 0; i < arr.length; i+=size) {
        const subArr = [];
        for(let j = i; j < i + size && j < arr.length; j++) {
            subArr.push(arr[j]);
        }
        ansArr.push(subArr);
    }
    return ansArr;
};
```

# 2636. Promise Pool
### Problem Description

This problem asks you to ==implement a **promise pool==** with a ==concurrency limit==. You're ==given an array of asynchronous functions and a pool limit `n`==, and you need to ==create a function `promisePool` that executes these functions with controlled concurrency==.

The key requirements are:

1. **Pool Limit**: At most `n` promises can be executing (pending) at any given time
2. **Sequential Order**: Functions must be started in order - `functions[0]`, then `functions[1]`, then `functions[2]`, and so on
3. **Dynamic Execution**: When one promise completes, immediately start the next available function (if any remain)
4. **Completion**: Return a promise that resolves only after ALL input functions have completed

For example:
- If `n = 1`: Only one function executes at a time. When it completes, the next one starts. This is serial execution.
- If `n = 2`: Two functions start immediately. When either completes, the third function starts (if available). There are always at most 2 functions running simultaneously.
- If `n = 5` and you have 3 functions: All 3 start immediately since the pool limit exceeds the number of functions.

### My thoughts:
- was initially thinking of using `Promise.all() but we need to maintain a concurrenct limit.

# 2627. Debounce
Given a function `fn` and a time in milliseconds `t`, return a **debounced** version of that function.

A **debounced** function is a function whose execution is delayed by `t` milliseconds and whose execution is cancelled if it is called again within that window of time. The debounced function should also receive the passed parameters.

For example, let's say `t = 50ms`, and the function was called at `30ms`, `60ms`, and `100ms`.

The first 2 function calls would be cancelled, and the 3rd function call would be executed at `150ms`.

If instead `t = 35ms`, The 1st call would be cancelled, the 2nd would be executed at `95ms`, and the 3rd would be executed at `135ms`.

### My thoughts:
- thinking of using closers, creating a variable `timerId`(initialized to 0, acts like `false`) inside the first function
- inside the returning child function the first thing we do is check if the `timerID` is true (if it's having some value then it'll be true) we clear the `setTimeout`
  ```Js
          if(timerID) return clearInterval(timerID);
  ```
- store the value of `setTimeout(() => fn(...args), t)` inside `timerId`.
- we'll this is what i thought which isn't working. Yay! I like this pain. :)
```JS
// My Initial halfBaked Sol
var debounce = function(fn, t) {
    let timerID = 0;
    return function(...args) {
        timerId = setTimeout(() => fn(...args), t);
    }
};
```
* fuck yeah my solution and thought were right but i wrote wrong.

```JS
var debounce = function(fn, t) {

    let timerId;

    return function(...args) {

        if(timerId) clearTimeout(timerId);

        timerId = setTimeout(() => fn(...args), t);

    }

};
```

  
# 2721. Execute Asynchronous Functions in Parallel

Medium

![premium lock icon](https://leetcode.com/_next/static/images/lock-a6627e2c7fa0ce8bc117c109fb4e567d.svg)Companies