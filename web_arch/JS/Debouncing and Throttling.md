## Debouncing
- run the function only after the calls stop for a given delay
- debounced function fires after `wait` milliseconds have elapsed since the last call
- Best for **typing/search input, resize handlers, auto-save**, and any case where you only care about the **final** event after a pause
```Js
function debounce(fn, wait = 300) {
// arg1: initial function to call, arg2: delay for debounce
  let timer;
  return (...args) => { // agrs: args for fn
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), wait);
  };
}
```
## Throttling
- run the function at most once every `wait` milliseconds
- Best for **`scroll`, `mousemove`, `drag`, `progress updates`**, and any case where you want to keep a steady rate instead of waiting for the event stream to stop
```js
function throttle(fn, wait = 300) {
  let lastTime = 0;
  return (...args) => {
    const now = Date.now();
    if (now - lastTime >= wait) {
      lastTime = now;
      fn(...args);
    }
  };
}
```

```JS
function throttle(fn, delay = 300) {
    let timer = null;
    return function (...args) {
        if (timer) return;
        fn(...args);
        timer = setTimeout(() => {
            timer = null;
        }, delay);
    };
}
```
## Core difference
- **Debounce = pause-based**: wait until the event stops, then run once.
- **Throttle = rate-based**: keep running, but cap execution to once per interval
- `setTimeout()` runs a function once after a delay, and `clearTimeout()` cancels that pending timeout, which is why both techniques are commonly built with timers.
- Use **debounce** when only the **last action matters**.
- Use **throttle** when **continuous updates matter, but not every single event**.