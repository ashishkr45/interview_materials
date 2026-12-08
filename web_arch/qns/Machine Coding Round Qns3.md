# Live Search Autocomplete

**Format:** Machine coding round, vanilla HTML/CSS/JS only. No libraries (no lodash `debounce`, write your own). **Suggested time box:** 45–60 minutes.

## Why this is a different pattern

Your last two problems were both about **data shape** — flat array vs. tree. This one has almost no interesting data shape at all (it's one flat array of strings). Instead it tests **timing and interaction**: debouncing, keyboard-driven UI state, and race conditions between async calls. This trips people up in a completely different way — the bugs here are about _order of events_, not about _finding the right node_.

---

## Setup

Hardcode a dataset, e.g.:

js

```js
const PRODUCTS = [
  "Wireless Mouse", "Mechanical Keyboard", "USB-C Hub", "Laptop Stand",
  "Noise Cancelling Headphones", "Webcam 1080p", "Monitor Arm", "Desk Lamp",
  // ...30-50 total, doesn't matter what domain
];
```

Write a fake async search function that **simulates a real API call** — it should not resolve instantly:

js

```js
function fakeSearch(query) {
  const delay = 200 + Math.random() * 600; // random latency, 200-800ms
  return new Promise(resolve => {
    setTimeout(() => {
      resolve(PRODUCTS.filter(p => p.toLowerCase().includes(query.toLowerCase())));
    }, delay);
  });
}
```

The random delay is intentional — it's what makes the race-condition edge case below actually possible to hit.

## Requirements

**Input + dropdown**

- A single text input. As the user types, a dropdown of matching results appears below it.
- Do **not** call `fakeSearch` on every keystroke — debounce it yourself (no libraries) so it only fires ~300ms after the user stops typing.
- While waiting for results, show some kind of loading indicator in the dropdown.
- If there are no matches, show a "No results" state instead of an empty dropdown.
- Matched substrings in each result should be visually highlighted (e.g. wrap the matching part in a `<mark>` or styled `<span>`) — this forces you to split a string around a match rather than just dumping `innerText`.

**Keyboard navigation**

- `ArrowDown` / `ArrowUp` move a highlighted "active" result up/down through the current list.
- `Enter` selects the currently active result: puts its full text into the input and closes the dropdown.
- `Escape` closes the dropdown without changing the input.
- Clicking a result with the mouse should behave the same as pressing Enter on it.

**Closing behavior**

- Clicking anywhere outside the input/dropdown closes the dropdown (without selecting anything).
- Clearing the input (or emptying it) closes the dropdown and should not fire a search at all.

## Constraints

- No frameworks, no debounce/throttle libraries — implement debounce yourself with `setTimeout`/`clearTimeout`.
- Data source and "API" are both in-memory/fake — no real network calls needed.
- Highlighting must be done by manipulating actual DOM nodes/text (not just wrapping the whole string in `<mark>`).

## Edge cases to explicitly handle

1. **Race condition (the main point of this exercise):** because each fake request has a _random_ delay, it's possible for an earlier request (for an earlier, now-stale query) to resolve _after_ a later request. If you don't guard against this, fast typers will occasionally see results for a query they've already changed away from. Think about how you'd tag or track "is this response still relevant?" before rendering it.
2. Typing, then deleting back to an empty string quickly — does a stale dropdown flash back open when an old request resolves?
3. Pressing `ArrowDown` when the dropdown is closed (should it open and select the first item, or do nothing? decide and be consistent).
4. Pressing `ArrowDown` past the last item, or `ArrowUp` past the first — clamp or wrap, but pick one behavior and apply it consistently both directions.
5. Moving the mouse over a result while a keyboard-selected item is already active — do the two highlight states conflict or fight each other?
6. Query that matches nothing vs. query that's cleared entirely — these should look different to the user, not both just "empty dropdown."

## Stretch goals (after the base version works)

- Simple cache: if the user retypes a query they've already searched this session, skip the fake delay and show cached results instantly.
- Scroll the active item into view via keyboard nav if the results list is taller than its visible area.
- Basic accessibility: `aria-expanded`, `aria-activedescendant`, or `role="listbox"`/`role="option"` on the relevant elements.

## Self-review checklist

- Did you write debounce yourself, and do you actually `clearTimeout` the previous pending call rather than just letting old ones stack up?
- Type a query, then immediately clear the input, then type a different query fast — trace through by hand which fake requests are in flight and whether your code correctly ignores the outdated one.
- Is your "active index" for keyboard nav reset whenever the results list changes (e.g., new search resolves), or can it end up pointing past the end of a shorter new list?

Build the debounce and the race-condition guard yourself before looking anything up — both are short (a few lines each) but easy to get subtly wrong, and getting them wrong is exactly the kind of thing a machine-coding interviewer will type-and-observe for. Paste it back when done and I'll review it the same way as the others.