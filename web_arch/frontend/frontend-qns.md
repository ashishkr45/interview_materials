# Frontend Technical Interview Questions: A Comprehensive, Sourced Question Bank

## TL;DR

- Frontend interviews reward **depth over breadth on a predictable core**: closures/scope, the event loop, `this`/prototypes, debounce/throttle, event delegation, the box model/flexbox/grid, CSS specificity, storage differences, and the critical rendering path recur across GreatFrontEnd, the Front End Interview Handbook, company guides, and real Blind/Reddit/Glassdoor reports.

- The single highest-frequency, "must-know cold" cluster: **closures, event loop (micro/macrotasks), debounce & throttle implementation, event delegation, `this` binding, prototypal inheritance, cookie vs localStorage vs sessionStorage, box model + `box-sizing`, flexbox vs grid, and CSS specificity** — each appears in 4+ independent sources.

- Company signal: **Meta** asks 2 timed JS/UI coding questions (Event Emitter, classnames, DOM node-finding) and does not retire leaked questions; **Google** blends DSA-in-JavaScript with DOM/CSS/browser depth and small UI builds; **LinkedIn/Amazon** may reuse the general SWE LeetCode loop — always confirm the format with your recruiter.

  

## Key Findings

- Frontend interviews are less algorithm-heavy than general SWE loops but test **domain knowledge applied to real scenarios** (HTML/CSS/JS/browser/performance/accessibility).

- The same ~30 questions dominate. I have organized them into Easy / Medium / Hard with full answers, topic tags, and subtopic breakdowns, plus a **special-attention checklist** of the most-repeated questions.

- Sources cluster into three tiers: (1) structured question banks (GreatFrontEnd, Front End Interview Handbook, BigFrontEnd.dev, InterviewBit), (2) explainer/experience posts (Medium, Dev.to, ExplainThis, HelloJavaScript.info), and (3) raw experience reports (Blind, Reddit r/frontend, Glassdoor, LeetCode Discuss). Corroboration across all three raises confidence.

  

---

  

## Details

  

### A. EASY QUESTIONS (fundamentals, expected to answer cold)

  

**E1. What is the difference between `var`, `let`, and `const`?** *(Topic: JavaScript / scope)*

`var` is function-scoped, can be redeclared and reassigned, and is hoisted and initialized as `undefined`. `let` and `const` are block-scoped and hoisted into a "Temporal Dead Zone" (accessing before declaration throws a `ReferenceError`). `let` can be reassigned; `const` cannot be reassigned (though object contents remain mutable).

- Subtopics: *Scope* (where a variable is accessible); *Hoisting* (declarations processed before execution); *TDZ* (the window before a `let`/`const` is initialized).

- Sources: Medium (Raman Kumawat), InterviewBit, foundit, frontendinterviewhandbook. **High frequency.**

  

**E2. Explain the CSS box model.** *(Topic: CSS / layout)*

Every element is a box composed of four layers from inside out: content, padding, border, and margin. By default (`content-box`), `width`/`height` apply only to the content; padding and border add to the rendered size. `box-sizing: border-box` makes width/height include padding and border, which is far easier to reason about.

- Subtopics: *content-box vs border-box*; *margin collapse*; the common global reset `* { box-sizing: border-box; }`.

- Sources: GreatFrontEnd CSS quiz, frontendinterviewhandbook, Codecademy, FinalRoundAI. **High frequency.**

  

**E3. What does `* { box-sizing: border-box; }` do and why use it?** *(Topic: CSS)*

It makes an element's declared `width`/`height` include its padding and border rather than adding to them, so a `width: 200px` box stays 200px wide regardless of padding. Most teams set it globally because it maps to how designers think about boxes in grids.

- Sources: frontendinterviewhandbook, GreatFrontEnd.

  

**E4. Difference between block, inline, and inline-block elements.** *(Topic: HTML/CSS)*

Block elements (`<div>`, `<p>`, `<h1>`) start on a new line and take full available width, accepting width/height/margins on all sides. Inline elements (`<span>`, `<a>`) stay on the same line, size to content, and ignore width/height and top/bottom margins. Inline-block flows inline but accepts width/height and full box properties.

- Sources: GreatFrontEnd quiz, GeeksforGeeks, SamanthaMing, FrontendAtlas. **High frequency.**

  

**E5. Difference between `<div>` and `<span>`; between `id` and `class`.** *(Topic: HTML)*

`<div>` is a block-level generic container for layout/sections; `<span>` is an inline generic container for styling a chunk of text. `id` is unique per page (CSS `#`, higher specificity); `class` is reusable across many elements (CSS `.`).

- Sources: GeeksforGeeks, CSS-Tricks, Dev.to, InterviewBit. **High frequency.**

  

**E6. What are semantic HTML elements and why do they matter?** *(Topic: HTML / accessibility / SEO)*

Semantic elements (`<header>`, `<nav>`, `<article>`, `<section>`, `<main>`, `<aside>`, `<footer>`) describe their meaning rather than being generic containers. They improve accessibility (screen readers navigate landmarks), SEO (search engines understand structure), and code readability. A `<button>` is not a styled `<div>` — the native element brings keyboard operability and a correct role for free.

- Sources: GeeksforGeeks, frontendinterviewhandbook, TestMu/LambdaTest, foundit. **High frequency.**

  

**E7. What does `<!DOCTYPE html>` do?** *(Topic: HTML / browser)*

It tells the browser which HTML version the document follows. A recognized DOCTYPE triggers standards ("no-quirks") mode for consistent rendering; a missing/unrecognized one triggers quirks mode. `<!DOCTYPE html>` is the simplified HTML5 declaration and must be the first line. As the Front End Interview Handbook puts it: *"Once a user agent has recognized a correct DOCTYPE, it will trigger the no-quirks mode matching this DOCTYPE... If a user agent doesn't recognize a correct DOCTYPE, it will trigger the quirks mode."*

- Sources: frontendinterviewhandbook, GeeksforGeeks, InterviewBit. **High frequency.**

  

**E8. What does the viewport meta tag do?** *(Topic: HTML / responsive)*

`<meta name="viewport" content="width=device-width, initial-scale=1">` makes pages responsive by matching the layout width to the device screen width and setting initial zoom to 1x. Without it, mobile browsers render at ~980px and scale down. Disabling user scaling (`user-scalable=no`) is a WCAG accessibility violation.

- Sources: W3Schools, GeeksforGeeks, MDN. **High frequency.**

  

**E9. Difference between cookies, localStorage, and sessionStorage.** *(Topic: Browser / storage)*

All store data client-side. **Cookies** (4KB per cookie, ~20 cookies per domain per W3C/GWT HTML5 storage docs) are sent with every HTTP request, can be set by the server, support expiry and `HttpOnly`/`Secure` flags — best for auth tokens/session IDs. **localStorage** persists until cleared and is not sent to the server — best for non-sensitive preferences (themes). **sessionStorage** is cleared when the tab closes and is per-tab — best for temporary form state. Per MDN's "Storage quotas and eviction criteria": *"Browsers can store up to 5 MiB of local storage, and 5 MiB of session storage per origin,"* with Web Storage limited to 10 MiB maximum; exceeding it throws `QuotaExceededError`.

- Subtopics: *storage limits*; *lifespan*; *HTTP transmission*; *`HttpOnly`/`Secure`/`SameSite`*.

- Sources: GreatFrontEnd, ExplainThis, GeeksforGeeks, MDN, W3C/GWT. **High frequency.**

  

**E10. Explain `==` vs `===`.** *(Topic: JavaScript)*

`==` compares after type coercion (`5 == '5'` is `true`); `===` is strict equality with no coercion (`5 === '5'` is `false`). Prefer `===` for predictable comparisons.

- Sources: Medium (Raman Kumawat), Built In. **High frequency.**

  

**E11. What are `map`, `filter`, and `reduce`?** *(Topic: JavaScript / arrays)*

`map` returns a new array transforming each element; `filter` returns a new array of elements passing a test; `reduce` accumulates the array into a single value via a callback and accumulator. All are non-mutating (except via side effects).

- Sources: Medium (Analytics Vidhya), HelloIntern, webreference. **High frequency.**

  

**E12. Key ES6+ features.** *(Topic: JavaScript)*

`let`/`const`, arrow functions (concise syntax, lexical `this`), template literals, destructuring, default parameters, rest/spread (`...`), classes, modules (`import`/`export`), promises, `Symbol`, and `for...of`.

- Subtopics: *arrow vs regular functions* (arrows have no own `this`, no `arguments`, cannot be constructors); *spread expands, rest collects*.

- Sources: Medium (Carlos Rojas, Shital Pimpale), Hirist, foundit. **High frequency.**

  

**E13. Why is `alt` text important on images?** *(Topic: HTML / accessibility)*

It describes the image for screen-reader users, serves as fallback text if the image fails to load, and aids SEO. Decorative images should use empty `alt=""` so screen readers skip them.

- Sources: GeeksforGeeks, InterviewBit.

  

**E14. `<label>` vs `placeholder`.** *(Topic: HTML / accessibility)*

A `<label>` (linked via `for`/`id`) is a persistent, programmatically-associated description; clicking it focuses the input and screen readers announce it. A `placeholder` is a temporary in-field hint that disappears on typing and is NOT a substitute for a label.

- Sources: MDN, WebAIM, GeeksforGeeks.

  

**E15. What is event bubbling (and capturing)?** *(Topic: DOM / events)*

When an event fires, it goes through three phases: capturing (root → target), target, then bubbling (target → root). By default handlers run on the target and bubbling phases; pass `true`/`{capture:true}` to `addEventListener` for the capturing phase. `stopPropagation()` halts further travel.

- Sources: GreatFrontEnd, Dev.to (Sanjeev Sharma), ExplainThis, HelloJavaScript.info. **High frequency.**

  

### B. MEDIUM QUESTIONS

  

**M1. What is a closure? Give a use case.** *(Topic: JavaScript)*

A closure is a function that retains access to variables from its outer (lexical) scope even after the outer function has returned — like a "backpack" of variables it carries. Uses: data privacy/encapsulation, factory functions, and maintaining state (e.g., a counter or the timer variable inside `debounce`).

- Subtopics: *lexical scope*; *encapsulation/data privacy*; classic loop-with-`var` bug fixed by closures/`let`.

- Sources: GreatFrontEnd, frontendinterviewhandbook, Medium (typeofNaN), plainenglish. **Very high frequency.**

  

**M2. Explain the event loop, microtasks, and macrotasks.** *(Topic: Async / browser)*

JavaScript is single-threaded. Synchronous code runs on the call stack first. Then the event loop drains the **entire microtask queue** (Promise `.then/catch/finally`, `queueMicrotask`, MutationObserver) before taking **one macrotask** (`setTimeout`, `setInterval`, DOM events, I/O). This is why a resolved Promise callback runs before a `setTimeout(…, 0)`. Long microtask chains can starve rendering.

- Subtopics: *call stack*; *task vs microtask queue*; *priority ordering*; *rendering starvation*.

- Sources: GreatFrontEnd, frontendatlas, HelloJavaScript.info, Dev.to (jackma). **Very high frequency.**

  

**M3. Implement debounce. How does it differ from throttle?** *(Topic: JavaScript / performance)*

**Debounce**: delays invocation until a quiet period of `delay` ms has elapsed since the last call (resets the timer on each call) — ideal for search-input/autocomplete and resize. **Throttle**: guarantees the function runs at most once per interval regardless of call frequency — ideal for scroll and mousemove.

```js

function debounce(fn, delay) {

  let timer;

  return function (...args) {

    clearTimeout(timer);

    timer = setTimeout(() => fn.apply(this, args), delay);

  };

}

function throttle(fn, limit) {

  let inThrottle;

  return function (...args) {

    if (!inThrottle) {

      fn.apply(this, args);

      inThrottle = true;

      setTimeout(() => (inThrottle = false), limit);

    }

  };

}

```

- Subtopics: *closures + timers*; *`this`/`apply`*; leading/trailing edges and `maxWait` (Lodash); Meta's "sticky ad on scroll" prefers throttle.

- Sources: GreatFrontEnd, Frontend Masters, Medium (Coding Diaries, Ankit Nayak). **Very high frequency.**

  

**M4. Explain event delegation.** *(Topic: DOM / events / performance)*

Attach ONE listener to a common ancestor instead of many listeners on children; rely on bubbling and inspect `event.target` to handle the originating child. Benefits: fewer listeners (less memory), and it automatically handles dynamically-added children.

- Subtopics: *bubbling*; *`event.target` vs `currentTarget`*; React's synthetic events use delegation at the root.

- Sources: GreatFrontEnd, ExplainThis, Turing, HelloJavaScript.info. **Very high frequency.**

  

**M5. How does `this` work in JavaScript?** *(Topic: JavaScript)*

`this` is determined by how a function is called: global/`undefined` (strict) for plain calls; the object before the dot for method calls; the `new` instance for constructors; and explicitly set via `call`/`apply`/`bind`. Arrow functions have no own `this` — they inherit it lexically from the enclosing scope.

- Subtopics: *call-site binding rules*; *`call`/`apply`/`bind`*; *arrow lexical `this`*.

- Sources: LinkedIn (Svekis), Medium (Profolio Hub), Modern Web. **High frequency.**

  

**M6. Explain prototypal inheritance and the prototype chain.** *(Topic: JavaScript / OOP)*

Every object has a hidden `[[Prototype]]` (`__proto__`) linking to another object. When a property isn't found on an object, the engine walks up the chain until it finds it or reaches the end (`null`). Set up via constructor functions + `new`, `Object.create()`, or ES6 `class`. It is delegation rather than copying.

- Subtopics: *`__proto__` vs `prototype`*; *`Object.create`*; *`class` as syntactic sugar*.

- Sources: GreatFrontEnd, ExplainThis, Medium (typeofNaN). **High frequency.**

  

**M7. Differentiate `Promise.all`, `race`, `allSettled`, and `any`.** *(Topic: Async)*

`all` resolves with an array when all fulfill, rejects on the first rejection. `race` settles as soon as the first promise settles (fulfill or reject). `allSettled` waits for all and returns each outcome (`{status, value/reason}`), never short-circuiting. `any` resolves on the first fulfillment, rejects only if all reject (`AggregateError`).

- Subtopics: *parallel vs sequential*; *fail-fast vs settle-all*; race conditions.

- Sources: Medium (Kataram Shalini, Rakesh Kumar), Testbook, GreatFrontEnd. **High frequency.**

  

**M8. What is CSS specificity and how is it calculated?** *(Topic: CSS)*

Specificity is a 4-part tuple `(inline, IDs, classes/attributes/pseudo-classes, elements/pseudo-elements)` compared left to right; ties are broken by source order (later wins). `!important` overrides normal declarations; modern `@layer` reorders without inflating selectors. Keep specificity low for maintainability.

- Sources: frontendinterviewhandbook, GreatFrontEnd, Smashing Magazine. **High frequency.**

  

**M9. When would you use Flexbox vs Grid?** *(Topic: CSS / layout)*

Flexbox is one-dimensional (a single row OR column) — best for components and single-axis distribution/alignment. Grid is two-dimensional (rows AND columns simultaneously) — best for page-level layouts. Senior rounds expect fluency in both and the judgment to choose.

- Sources: GreatFrontEnd blog + quiz, Medium (CP Gupta), Codecademy. **High frequency.**

  

**M10. Difference between `static`, `relative`, `absolute`, `fixed`, and `sticky` positioning.** *(Topic: CSS)*

`static` = normal flow (default). `relative` = offset from its own normal position, leaving its space. `absolute` = removed from flow, positioned to nearest positioned ancestor. `fixed` = positioned to the viewport, stays on scroll. `sticky` = relative until a scroll threshold, then fixed.

- Subtopics: *stacking context + `z-index`*; positioned ancestor.

- Sources: frontendinterviewhandbook, GeeksforGeeks, foundit. **High frequency.**

  

**M11. Reflow vs repaint, and how to minimize them.** *(Topic: Browser / performance)*

Reflow (layout) recomputes element geometry and cascades — triggered by changing width/height/font/adding/removing DOM. Repaint redraws pixels without geometry change (color, visibility). Reflow is more expensive and always triggers a repaint. Minimize by batching DOM reads/writes, animating `transform`/`opacity` (compositor-only), and using `requestAnimationFrame`.

- Sources: codinginterview.com, Medium (Vardaan Bhatia), HireMe AI. **High frequency.**

  

**M12. What is the critical rendering path?** *(Topic: Browser / performance)*

The sequence to turn HTML/CSS/JS into pixels: parse HTML → DOM, parse CSS → CSSOM, combine into the render tree, layout (geometry), paint, composite. CSS and synchronous JS are render-blocking. Optimize by minimizing/deferring blocking resources, inlining critical CSS, and prioritizing above-the-fold content.

- Sources: MDN, GreatFrontEnd blog, Medium (Vardaan Bhatia). **High frequency.**

  

**M13. `<script>` vs `async` vs `defer`.** *(Topic: HTML / performance)*

Plain `<script>` blocks HTML parsing while fetching and executing. `async` fetches in parallel and executes as soon as ready (order not guaranteed) — good for independent analytics. `defer` fetches in parallel but executes after parsing completes, in document order — good when the DOM must be ready.

- Sources: frontendinterviewhandbook, growingwiththeweb. **High frequency.**

  

**M14. Explain debounced search + code splitting / lazy loading for performance.** *(Topic: Performance)*

Lazy loading defers non-critical resources (below-the-fold images via `loading="lazy"`/IntersectionObserver, route-level components) until needed. Code splitting breaks the bundle into chunks loaded on demand (dynamic `import()`, `React.lazy` + `Suspense`, route-based splitting). Route-based splitting usually gives the biggest initial-JS win; don't over-split into many tiny chunks.

- Sources: GreatFrontEnd blog, codinginterview.com, igmguru, clientside.dev. **High frequency.**

  

**M15. What are the Core Web Vitals and their thresholds?** *(Topic: Performance)*

Per web.dev's "Web Vitals": *"LCP should occur within 2.5 seconds of when the page first starts loading. Interaction to Next Paint (INP)... pages should have an INP of 200 milliseconds or less. Cumulative Layout Shift (CLS)... maintain a CLS of 0.1 or less."* INP officially replaced FID on **March 12, 2024** — per Google's web.dev announcement (Jan 31, 2024): *"INP will officially become a Core Web Vital and replace FID on March 12 of this year, and that FID will be deprecated in this transition."* Judge at the 75th percentile of page loads, segmented across mobile and desktop; overall performance is graded on CrUX field data over a 28-day rolling window, not a single Lighthouse/lab run.

- Sources: web.dev (Web Vitals; INP announcement), GreatFrontEnd blog, MDN. **High frequency; note INP replaced FID.**

  

**M16. What is ARIA and when should you use it?** *(Topic: Accessibility)*

ARIA (Accessible Rich Internet Applications) provides roles, states, and properties that tell assistive tech about custom UI when native HTML semantics aren't enough. First rule of ARIA: don't use ARIA if a native element works — "no ARIA is better than bad ARIA." Pair with keyboard support and focus management.

- Subtopics: *`aria-hidden`*, *`aria-live` (polite/assertive)*, *`role="presentation"`*, *the accessibility tree*, *WCAG contrast 4.5:1 text*.

- Sources: Neha Sharma, a11ytips.dev, Dev.to (Nehha), GreatFrontEnd. **High frequency in a11y rounds.**

  

### C. HARD QUESTIONS (coding implementations & deep reasoning)

  

**H1. Implement `Promise.all` from scratch.** *(Topic: Async / polyfills)*

Return a new Promise; iterate inputs, resolving each with `Promise.resolve`, store each result at its original index, track a counter, and resolve with the results array when the counter equals the input length; reject immediately on any rejection. Handle the empty-array case (resolve immediately).

- Sources: GreatFrontEnd, BigFrontEnd.dev. **High frequency at Meta/senior.**

  

**H2. Implement a curry function.** *(Topic: JavaScript / functional)*

```js

function curry(fn) {

  return function curried(...args) {

    if (args.length >= fn.length) return fn.apply(this, args);

    return (...next) => curried.apply(this, args.concat(next));

  };

}

```

Supports `sum(2)(3)(4)` style partial application by collecting args until enough are gathered.

- Sources: GreatFrontEnd playbook, frontendinterviews.dev, devtonics. **High frequency.**

  

**H3. Implement deep clone (handling nested objects/arrays).** *(Topic: JavaScript)*

Recursively copy: return primitives as-is; map arrays; for objects, clone each key. Robust versions handle `Date`, `Map`, `Set`, and circular references (via a `WeakMap`); `structuredClone()` is the modern built-in.

- Sources: GreatFrontEnd, Level Up (Sonika), summarynewspaper. **High frequency.**

  

**H4. Implement flatten for a nested array.** *(Topic: JavaScript / recursion)*

```js

function flatten(arr) {

  return arr.reduce(

    (acc, val) => Array.isArray(val) ? acc.concat(flatten(val)) : acc.concat(val),

    []

  );

}

```

Discuss recursion vs iterative stack, and depth parameter (like native `flat(depth)`).

- Sources: GeeksforGeeks, Medium (Poonam), frontendinterviews.dev. **High frequency.**

  

**H5. Implement an Event Emitter (pub/sub).** *(Topic: JavaScript / patterns)*

Class with `on(event, cb)`, `off(event, cb)`, `emit(event, ...args)`, storing listeners in a map of arrays. Explicitly flagged as a Meta favorite that surprises candidates expecting pure DSA.

- Sources: frontendinterviewhandbook (Meta guide), GreatFrontEnd, Medium (Aadil Siddiqui). **High frequency at Meta.**

  

**H6. Implement array method polyfills (`map`/`filter`/`reduce`) and DOM APIs (`getElementsByClassName`).** *(Topic: JavaScript / DOM)*

Add to `Array.prototype`, iterate with index, invoke the callback with `(element, index, array)`. Google explicitly lists implementing `Array.prototype` functions and DOM APIs as coding-round tasks.

- Sources: frontendinterviewhandbook (Google/intro), frontendinterviews.dev. **High frequency at Google.**

  

**H7. Find the corresponding DOM node in two identical trees.** *(Topic: DOM / algorithms)*

Walk up from the given node via `parentNode` recording the child-index path, then replay that path from the root of the second tree — more efficient than DFS/BFS over the whole tree. A known Meta question.

- Sources: frontendinterviewhandbook (Meta guide). **Meta-specific.**

  

**H8. How does the Virtual DOM work, and what are its trade-offs?** *(Topic: Framework concepts)*

The virtual DOM is an in-memory tree of plain JS objects describing the UI. On state/prop change, the framework builds a new tree and diffs it against the previous one (reconciliation), then applies the minimal set of real-DOM mutations in a commit phase. Benefit: a declarative model and batched updates. Downsides: memory/diffing overhead, and it is not automatically faster than surgical hand-written DOM updates. React keys help match list items; different element types throw away the old subtree.

- Subtopics: *reconciliation/diffing*; *keys*; *Fiber*; *declarative vs imperative*.

- Sources: GreatFrontEnd, Toptal, GitHub (yangshun/rohan-paul). **High frequency (React/generic).**

  

**H9. Explain CORS and how to handle it.** *(Topic: Browser / security)*

CORS (Cross-Origin Resource Sharing) is a browser security mechanism that blocks cross-origin requests unless the server opts in via `Access-Control-Allow-Origin` (and related) headers. Non-simple requests trigger a preflight `OPTIONS`. The fix is server-side header configuration (or a proxy) — not something the frontend alone can bypass. Google explicitly asks candidates to "securely handle CORS issues."

- Sources: FrontendLead (Google), general browser/security references.

  

**H10. Design a component (autocomplete / data table / news feed).** *(Topic: System design)*

Use the RADIO framework (Requirements, Architecture, Data model, Interface/API, Optimizations). Cover debounced input + request cancellation (AbortController) + caching for autocomplete; virtualization + sorting/pagination for a data table; feed ranking, pagination, and optimistic updates for a news feed.

- Sources: frontendinterviewhandbook (Meta guide), GreatFrontEnd system design. **High frequency at senior/staff.**

  

---

  

### D. Company & Source Signals (frequency and format)

  

- **Meta**: Frontend loop is FE-focused — ~2 coding questions in ~40 min (≈17.5 min each), plus behavioral and system design. Known questions: Event Emitter, classnames, async "Decryption" callback-queue, find-identical-DOM-node, sticky-ad-on-scroll (throttle). Meta does not delete leaked questions; grinding Meta-tagged questions pays off. (Source: frontendinterviewhandbook Meta guide, Blind.)

- **Google**: DSA-in-JavaScript plus web-platform depth (DOM/CSS/browser events/XHR/security/performance). Tasks include array transforms, debounce/throttle, DOM DFS, nested checkboxes, outline-view for a Google Doc, small UI components. Google retires leaked questions. (Source: frontendinterviewhandbook Google guide, GreatFrontEnd, FrontendLead.)

- **LinkedIn / Amazon**: May reuse the general SWE LeetCode loop; some candidates report all-JS/CSS/HTML phone screens. Confirm with the recruiter. (Source: Blind.)

- **Question banks**: GreatFrontEnd (GFE 75), Front End Interview Handbook, BigFrontEnd.dev, and InterviewBit are the most-cited structured banks; the "Front-end Developer Interview Questions" (h5bp) repo underpins the Handbook's trivia lists.

  

---

  

## Recommendations

  

**Stage 1 — Lock the high-frequency core (first, non-negotiable).** Master the special-attention checklist below cold. These recur in 4+ sources and across companies:

1. Closures (+ the `var` loop bug)

2. Event loop / microtasks vs macrotasks (be able to predict output ordering)

3. Debounce & throttle (implement both; know when to use each)

4. Event delegation (+ bubbling/capturing)

5. `this` binding rules (+ arrow lexical `this`, `call`/`apply`/`bind`)

6. Prototypal inheritance / prototype chain

7. `Promise.all`/`race`/`allSettled`/`any` (explain + implement `all`)

8. Box model + `box-sizing: border-box`

9. Flexbox vs Grid; CSS specificity

10. Cookie vs localStorage vs sessionStorage

11. `var`/`let`/`const` + hoisting/TDZ

12. Reflow vs repaint + critical rendering path

  

**Stage 2 — Coding fluency (weeks 2–3).** Implement without notes: curry, flatten, deep clone, Event Emitter, `map`/`filter`/`reduce` polyfills, and Promise combinators. Practice on GreatFrontEnd and BigFrontEnd.dev. Benchmark: solve a medium JS-utility question in ≤ 20 minutes (Meta's per-question budget).

  

**Stage 3 — Breadth + a11y/perf + system design (week 4).** Drill accessibility (ARIA rules, keyboard nav, WCAG contrast), Core Web Vitals (LCP/INP/CLS with thresholds — note INP replaced FID), lazy loading/code splitting, and one UI system-design question with the RADIO framework.

  

**Adjust based on recruiter signal (the threshold that changes your plan):** If the recruiter says the loop is standard DSA (common at Amazon/LinkedIn), shift ~50% of time to LeetCode-in-JavaScript. If it's an FE-specialized loop (Meta/Google FE), weight toward JS utilities, DOM, and UI machine-coding. Always ask the recruiter to confirm the format of each round.

  

## Caveats

- **Frequency signals are directional, not statistical.** "High frequency" reflects repetition across the sources I reviewed (question banks + experience posts), not a measured sample of real interviews. Individual loops vary by team, level, and interviewer.

- **Experience-report reliability varies.** Blind, Reddit, and Glassdoor posts are anonymous and sometimes conflate roles (general SWE vs FE). I weighted structured banks (GreatFrontEnd, Handbook) and primary references (MDN, web.dev) more heavily; treat single-post claims as lower-confidence.

- **The field moves.** Core Web Vitals changed (INP replaced FID on March 12, 2024); React now prefers "React elements/Fiber" over "virtual DOM." Verify metric names and framework terminology against current MDN/web.dev before an interview.

- **Answers here are interview-ready summaries, not exhaustive specs.** For coding questions, production-grade edge cases (leading/trailing debounce, circular refs in deep clone, empty-array in `Promise.all`) earn extra credit — mention them even if you don't fully implement them.

- Some sources are vendor/marketing pages (GreatFrontEnd, FrontendLead, HireMe AI) with an incentive to emphasize difficulty; their technical content matched primary references where I cross-checked, but treat difficulty framing with mild skepticism.