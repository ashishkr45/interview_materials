# Practice Problem: "Library Hold & Checkout Flow"

**Format:** Machine coding round, vanilla HTML/CSS/JS only. No libraries, no frameworks. **Suggested time box:** 45–60 minutes, then review your own code like an interviewer would.

This is deliberately structured like the GitHub flow question — three areas, items moving between states, a "revert" action — so you practice the same patterns (state modeling, render-from-scratch, array filtering) in a fresh context instead of recalling your old solution.

---

## Scenario

You're building a mini simulator for a library system. There's no backend, no persistence — everything lives in memory and re-renders on every change.

Three columns:

### Column 1: Available Books (Working Area)

- An input for a book title + an "Add" button.
- Adding creates a card with the title and two actions: **Reserve** and **Remove**.
- Clicking **Reserve** moves the book to Column 2.
- Clicking **Remove** deletes it entirely.

### Column 2: Reserved (Staging Area)

- An input for a **patron name** + a "Checkout" button.
- Each reserved book card has an **Unreserve** button (sends it back to Column 1).
- Clicking "Checkout":
    - Does nothing if there are zero reserved books, or the patron name is empty.
    - Otherwise, bundles _all currently reserved_ books into a single checkout record and moves them to Column 3, tagged with the patron's name.
    - Clears the reserved list and the input.

### Column 3: Checkout History (Commits)

- Each entry shows: patron name, and a list of book titles as chips (like your commit's file chips).
- Each entry has a **Return All** button:
    - Puts all books from that checkout record back into Column 2, marked as reserved.
    - Deletes the checkout record.

---

## Constraints

- No `<form>` tags, no external libraries.
- Single in-memory `render()` function that clears and rebuilds all three containers from your state arrays — same pattern as your `files`/`commits` arrays.
- Use `textContent`/`innerText`, not `innerHTML` with string interpolation (avoid injection habits early — interviewers notice this).

---

## Edge cases to explicitly handle

Think about these _before_ you code, not after:

1. What happens if the patron tries to checkout with an empty name but has reserved books?
2. What happens if they click Checkout with a name but nothing reserved?
3. Can two books have the same title? Should duplicates be blocked or allowed?
4. What happens if you click "Return All" twice quickly on the same record (double state mutation)?
5. Should "Remove" be allowed while a book is reserved, or only from Available?
6. Whitespace-only input (`" "`) — does your trim logic actually block it?

---

## Stretch goals (do these only after the base version fully works)

Pick 1–2 to push yourself further than the original problem:

- **Edit before reserving:** let a user rename a book while it's still in Available Books.
- **Partial return:** instead of "Return All," let the user return a _single_ book from a checkout record back to Reserved (breaks the "bundle" assumption — good practice for more granular state).
- **Search/filter:** a search box that filters the Available Books list live as you type.
- **Timestamps:** show when each checkout happened, sorted newest-first.
- **Undo last action:** keep a simple history stack and let one "Undo" button reverse the last state change.

---

## Self-review checklist when done

- Does every button reachable from the UI actually do something (no dead handlers)?
- Does `render()` fully derive from state, with zero hand-edits to the DOM outside it?
- Did you guard every action that depends on non-empty input/arrays?
- Would this survive someone clicking buttons rapidly out of order?

Once you've built it, paste your HTML/CSS/JS back here the same way you did with the GitHub one — I'll review it like an interviewer would (correctness, edge cases, code structure) rather than just rewriting it for you.

