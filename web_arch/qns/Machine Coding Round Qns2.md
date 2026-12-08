# Practice Problem: "Nested Comment Thread" (Reddit/HN-style)

**Format:** Machine coding round, vanilla HTML/CSS/JS only. No libraries. **Suggested time box:** 60–75 minutes. This is a genuine step up — don't be discouraged if it takes longer the first time.

## Why this is harder than the last two

Your GitHub flow and library checkout were both **flat-array** problems: items live in one of 2-3 buckets, and `.find()` / `.filter()` on a flat array always gets you there. This problem forces two things that flat arrays don't:

1. **Recursive/tree state** — comments can have replies, which can have replies, to arbitrary depth. You cannot `.find(c => c.id === id)` your way to a comment three levels deep in a flat array — you need a recursive search.
2. **Mandatory event delegation** — comments are created dynamically at unpredictable depth. Attaching a fresh `onclick` to every reply/delete/upvote button (like you did with `moveBook.onclick = ...`) will not scale here and will actively work against you. One listener, at the root, for the whole tree.

---

## Data model (suggested, not mandatory)

```js
{
  id: 1,
  author: "You",
  text: "This is a top-level comment",
  votes: 0,
  collapsed: false,
  children: [
    {
      id: 2,
      author: "You",
      text: "This is a reply",
      votes: 0,
      collapsed: false,
      children: []
    }
  ]
}
```

Root state is an array of these: `let comments = []`.

## Requirements

**Adding a top-level comment**

- One input + "Post" button at the top of the page.
- Creates a new comment object at the root of the `comments` array.

**Every comment (at any depth) must render:**

- Author, text, vote count.
- Upvote / Downvote buttons.
- Reply button — clicking it reveals an inline textarea + submit _directly under that specific comment_, not a global input.
- Delete button.
- If the comment has children: a Collapse/Expand toggle that hides/shows its entire reply subtree.

**Replying**

- Submitting a reply appends a new comment as a **child of the comment being replied to**, at whatever depth that comment is at.
- The new reply renders nested (indented) under its parent immediately.

**Deleting**

- Deleting a comment removes it **and its entire subtree of replies** — not just that one node.
- Deleting a deeply nested comment must not disturb siblings or ancestors.

**Collapsing**

- Toggling collapse on a comment hides all of its descendants (not just direct children) until expanded again.

## Hard constraints (this is the point of the exercise)

- **Recursive rendering.** You should have one function like `renderComment(comment)` that calls itself for each item in `comment.children`. Don't write separate rendering logic per depth level.
- **Recursive lookup/mutation.** Your "find comment by id," "add reply to comment," and "delete comment by id" logic must walk the tree (check node, then recurse into `children`) — not assume everything is one level deep.
- **Event delegation only.** Attach a single `click` listener to the root comments container (once, at page load). Inside it, use `event.target.closest(...)` and `data-action` / `data-id` attributes to figure out what was clicked and which comment it belongs to — regardless of nesting depth. Zero per-comment `onclick` assignments.

## Edge cases to explicitly handle

1. Replying to a comment that's 5 levels deep — does your reply land in the right place?
2. Deleting a comment near the root that has 10+ descendants — does the whole subtree disappear, and do sibling branches survive untouched?
3. Submitting an empty reply, or an empty top-level comment.
4. Clicking Reply on a comment, then clicking Reply on a _different_ comment before submitting the first — does the first reply box stay open (probably shouldn't) or does your UI end up with two open reply forms in inconsistent states?
5. Collapsing a comment, then adding a new reply to one of its (now-hidden) children from the data side — should the new reply be visible or stay hidden? Decide and be consistent.
6. Does your delegated click handler accidentally fire when clicking the reply _textarea_ itself (event bubbling gotcha)?

## Stretch goals (only after the base version fully works)

- Sort top-level comments by votes (highest first) or newest-first, toggleable.
- Inline edit (turn a comment's text into an editable field, save/cancel).
- Depth-based indent styling with a max visual indent (real UIs cap nesting depth visually even if the data nests infinitely).
- Character counter/limit on the comment input.

## Self-review checklist

- Count your `addEventListener` calls for comment actions (reply/delete/vote/collapse). It should be **one**, not one-per-comment.
- Pick a comment 4+ levels deep on paper, trace your delete function through it by hand — does it actually reach and remove that exact node?
- Is any state duplicated between the DOM and your JS objects, or does render() fully derive from state every time (same rule as before, just harder to keep with recursion)?

Build this one without peeking at delegation patterns first — try `event.target.closest('[data-action]')` from instinct if you can, and only look it up if you get stuck. Paste it back when it's working and I'll review it the same way as the others.