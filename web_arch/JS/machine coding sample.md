The mapping to CRUD terms, so you can carry this vocabulary into an interview:

| CRUD       | Function                     | Array operation                                     |
| ---------- | ---------------------------- | --------------------------------------------------- |
| **C**reate | `createTask()`               | `.push()`                                           |
| **R**ead   | `render()`                   | reads the array to build the DOM — never mutates it |
| **U**pdate | `startEdit()` / `saveEdit()` | `.find()` then mutate the found object directly     |
| **D**elete | `deleteTask()`               | `.filter()` to rebuild the array without that id    |

```Html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CRUD Reference — Task List</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: system-ui, sans-serif;
    background: #f4f1ea;
    display: flex;
    justify-content: center;
    padding: 40px 16px;
  }
  .app {
    width: 100%;
    max-width: 480px;
  }
  h1 {
    font-size: 20px;
    margin-bottom: 16px;
  }
  .input-row {
    display: flex;
    gap: 8px;
    margin-bottom: 16px;
  }
  input[type="text"] {
    flex: 1;
    padding: 8px 10px;
    border: 1px solid #ccc;
    border-radius: 6px;
    font-size: 14px;
  }
  button {
    cursor: pointer;
    border: none;
    border-radius: 6px;
    padding: 8px 12px;
    font-size: 14px;
    font-weight: 600;
  }
  .btn-add    { background: #313131; color: white; }
  .btn-edit   { background: #e0e0e0; }
  .btn-save   { background: #2e7d32; color: white; }
  .btn-cancel { background: #e0e0e0; }
  .btn-delete { background: #b3261e; color: white; }

  .task-row {
    display: flex;
    align-items: center;
    gap: 8px;
    background: white;
    border: 1px solid #ddd;
    border-radius: 8px;
    padding: 10px 12px;
    margin-bottom: 8px;
  }
  .task-row span { flex: 1; }
  .empty-state {
    color: #888;
    font-size: 14px;
    padding: 12px 0;
  }
</style>
</head>
<body>

<div class="app">
  <h1>CRUD Reference — Task List</h1>

  <!-- CREATE: input + button -->
  <div class="input-row">
    <input type="text" id="taskInput" placeholder="Add a task...">
    <button class="btn-add" id="addBtn">Add</button>
  </div>

  <!-- READ: everything below is rendered from state, never hand-edited -->
  <div id="taskList"></div>
</div>

<script>
/*
  =========================================================
  STATE — the single source of truth
  =========================================================
  Every task is a plain object. Nothing about the UI lives
  anywhere except inside this array. The DOM is a *reflection*
  of this array, rebuilt every time the array changes.
*/
let tasks = [
  { id: 1, text: "Example task — try editing me", isEditing: false },
];

// A counter for generating unique ids. Using Date.now() also
// works, but a counter is easier to read while learning.
let nextId = 2;


/*
  =========================================================
  CREATE
  =========================================================
  Takes user input, validates it, pushes a new object into
  the array, then re-renders. It never touches the DOM itself.
*/
function createTask(text) {
  const trimmed = text.trim();
  if (trimmed === "") return; // guard: no empty tasks

  tasks.push({
    id: nextId++,
    text: trimmed,
    isEditing: false
  });

  render();
}


/*
  =========================================================
  UPDATE (two parts: entering edit mode, and saving it)
  =========================================================
*/

// Flips one task into "editing" mode so render() draws an
// input box instead of plain text for that row.
function startEdit(id) {
  const task = tasks.find(t => t.id === id);
  if (task) task.isEditing = true;
  render();
}

// Reads the (still-open) edit input for this row, validates,
// writes the new text back into state, then exits edit mode.
function saveEdit(id) {
  const task = tasks.find(t => t.id === id);
  if (!task) return;

  const input = document.getElementById(`edit-input-${id}`);
  const newText = input.value.trim();
  if (newText === "") return; // guard: don't save an empty edit

  task.text = newText;
  task.isEditing = false;
  render();
}

// Leaves edit mode without saving.
function cancelEdit(id) {
  const task = tasks.find(t => t.id === id);
  if (task) task.isEditing = false;
  render();
}


/*
  =========================================================
  DELETE
  =========================================================
  filter() rebuilds the array excluding the matching id.
  This is the standard "delete by id" pattern for flat arrays.
*/
function deleteTask(id) {
  tasks = tasks.filter(t => t.id !== id);
  render();
}


/*
  =========================================================
  RENDER — the only place that touches the DOM
  =========================================================
  Rule: render() always clears the container first, then
  rebuilds it completely from the current `tasks` array.
  No function above this ever creates or removes a DOM node
  directly — they only change `tasks` and then call render().
  This is what makes state and UI impossible to get out of sync.
*/
function render() {
  const container = document.getElementById("taskList");
  container.innerHTML = ""; // clear before rebuilding

  if (tasks.length === 0) {
    const empty = document.createElement("div");
    empty.className = "empty-state";
    empty.textContent = "No tasks yet — add one above.";
    container.appendChild(empty);
    return;
  }

  tasks.forEach(task => {
    const row = document.createElement("div");
    row.className = "task-row";

    if (task.isEditing) {
      // ---- EDIT MODE ----
      const input = document.createElement("input");
      input.type = "text";
      input.value = task.text;
      input.id = `edit-input-${task.id}`; // saveEdit() reads this by id

      const saveBtn = document.createElement("button");
      saveBtn.className = "btn-save";
      saveBtn.textContent = "Save";
      saveBtn.onclick = () => saveEdit(task.id);

      const cancelBtn = document.createElement("button");
      cancelBtn.className = "btn-cancel";
      cancelBtn.textContent = "Cancel";
      cancelBtn.onclick = () => cancelEdit(task.id);

      row.appendChild(input);
      row.appendChild(saveBtn);
      row.appendChild(cancelBtn);

    } else {
      // ---- DISPLAY MODE ----
      const label = document.createElement("span");
      label.textContent = task.text;

      const editBtn = document.createElement("button");
      editBtn.className = "btn-edit";
      editBtn.textContent = "Edit";
      editBtn.onclick = () => startEdit(task.id);

      const deleteBtn = document.createElement("button");
      deleteBtn.className = "btn-delete";
      deleteBtn.textContent = "Delete";
      deleteBtn.onclick = () => deleteTask(task.id);

      row.appendChild(label);
      row.appendChild(editBtn);
      row.appendChild(deleteBtn);
    }

    container.appendChild(row);
  });
}


/*
  =========================================================
  WIRE UP THE CREATE FORM
  =========================================================
*/
const input = document.getElementById("taskInput");
const addBtn = document.getElementById("addBtn");

addBtn.addEventListener("click", () => {
  createTask(input.value);
  input.value = "";
});

// bonus: allow Enter key to submit too
input.addEventListener("keydown", (e) => {
  if (e.key === "Enter") {
    createTask(input.value);
    input.value = "";
  }
});


// initial paint
render();
</script>

</body>
</html>
```


built, **drag-and-drop**
A few things interviewers commonly probe on this exact pattern, worth testing yourself on:

- Drop a card back into the **same** column it came from — does anything break or duplicate?
- Drag a card, then press `Escape` mid-drag (or drop it outside any column entirely) — does `dragend` still clean up the `.dragging` class?
- What happens if `dragover`'s `preventDefault()` is missing? (Comment it out and watch drop silently stop working — good to see once so you recognize it instantly in an interview.)
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Drag &amp; Drop Reference — Kanban Board</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: system-ui, sans-serif;
    background: #f4f1ea;
    padding: 40px 16px;
  }
  h1 { text-align: center; font-size: 20px; margin-bottom: 24px; }

  .input-row {
    display: flex;
    gap: 8px;
    max-width: 400px;
    margin: 0 auto 24px auto;
  }
  input[type="text"] {
    flex: 1;
    padding: 8px 10px;
    border: 1px solid #ccc;
    border-radius: 6px;
  }
  button {
    cursor: pointer;
    border: none;
    border-radius: 6px;
    padding: 8px 12px;
    font-weight: 600;
    background: #313131;
    color: white;
  }

  #board {
    display: flex;
    gap: 16px;
    max-width: 900px;
    margin: 0 auto;
  }
  .column {
    flex: 1;
    background: white;
    border: 2px solid #ddd;
    border-radius: 10px;
    padding: 12px;
    min-height: 300px;
    transition: background-color 0.15s ease, border-color 0.15s ease;
  }
  /* Visual feedback while something is being dragged over this column */
  .column.drag-over {
    background-color: #eef6ee;
    border-color: #2e7d32;
  }
  .column h2 {
    font-size: 14px;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: #666;
    margin: 0 0 10px 0;
  }
  .card {
    background: #fafafa;
    border: 1px solid #ddd;
    border-radius: 6px;
    padding: 8px 10px;
    margin-bottom: 8px;
    cursor: grab;
    font-size: 14px;
  }
  /* Applied via JS while a card is actively being dragged */
  .card.dragging {
    opacity: 0.4;
  }
</style>
</head>
<body>

<h1>Drag &amp; Drop Reference — Kanban Board</h1>

<div class="input-row">
  <input type="text" id="cardInput" placeholder="New task...">
  <button id="addBtn">Add to To Do</button>
</div>

<!--
  Three columns. Each has:
  - a data-status attribute — this is how we know which bucket a card
    was dropped into, without needing three separate JS variables.
  - a container the cards render into.
-->
<div id="board">
  <div class="column" data-status="todo">
    <h2>To Do</h2>
    <div class="card-list" data-status="todo"></div>
  </div>
  <div class="column" data-status="inprogress">
    <h2>In Progress</h2>
    <div class="card-list" data-status="inprogress"></div>
  </div>
  <div class="column" data-status="done">
    <h2>Done</h2>
    <div class="card-list" data-status="done"></div>
  </div>
</div>

<script>
/*
  =========================================================
  STATE
  =========================================================
  Same pattern as your CRUD reference: ONE flat array, and
  each card carries its own `status`. Moving a card between
  columns is just changing that one field — not moving the
  object between three different arrays. This is the same
  "flat array + filter" idea from your to-do/library problems;
  the only new thing in this file is *how* status gets changed
  (drag-and-drop instead of a button click).
*/
let cards = [
  { id: 1, text: "Example task", status: "todo" },
];
let nextId = 2;


/*
  =========================================================
  CREATE
  =========================================================
*/
function addCard(text) {
  const trimmed = text.trim();
  if (trimmed === "") return;

  cards.push({ id: nextId++, text: trimmed, status: "todo" });
  render();
}


/*
  =========================================================
  RENDER
  =========================================================
  For each column, filter the ONE array down to the cards
  belonging to that column's status, then rebuild that
  column's DOM. Same clear-then-rebuild rule as always.
*/
function render() {
  document.querySelectorAll(".card-list").forEach(listEl => {
    const status = listEl.dataset.status;
    listEl.innerHTML = "";

    cards
      .filter(card => card.status === status)
      .forEach(card => {
        const cardEl = document.createElement("div");
        cardEl.className = "card";
        cardEl.textContent = card.text;

        // This is what makes native drag-and-drop possible at all —
        // without this attribute, the browser won't let the user
        // pick the element up.
        cardEl.draggable = true;

        // We stash the id on the element itself so the delegated
        // dragstart handler (below) can read it without needing a
        // per-card listener.
        cardEl.dataset.id = card.id;

        listEl.appendChild(cardEl);
      });
  });
}


/*
  =========================================================
  DRAG AND DROP — the new concept in this file
  =========================================================
  Four events matter here, and they fire on different elements:

    dragstart  — fires on the CARD you start dragging.
                 This is where you record *what* is being dragged.

    dragover   — fires repeatedly on whatever element the dragged
                 item is currently hovering over (a COLUMN here).
                 You MUST call event.preventDefault() inside it,
                 or the browser will refuse to allow a drop at all.
                 This trips almost everyone up the first time.

    drop       — fires on the COLUMN when the user releases the
                 drag. This is where you actually update state.

    dragend    — fires on the CARD once the drag finishes (whether
                 dropped successfully or cancelled). Good place for
                 cleanup, like removing a "dragging" CSS class.

  Just like your comment-thread click handler, we use EVENT
  DELEGATION here too: one listener on the #board container per
  event type, instead of one per card or per column. dragstart and
  dragend bubble up from the card; dragover and drop bubble up from
  the column. event.target.closest(...) finds the right ancestor
  either way.
*/

const board = document.getElementById("board");

// ---- dragstart: fires on the card being picked up ----
board.addEventListener("dragstart", (event) => {
  const cardEl = event.target.closest(".card");
  if (!cardEl) return;

  // dataTransfer is the browser's built-in "clipboard" for a drag
  // operation. We store the card's id as plain text so `drop` can
  // read it back later, even though drop fires on a totally
  // different element (the column, not the card).
  event.dataTransfer.setData("text/plain", cardEl.dataset.id);

  cardEl.classList.add("dragging"); // visual feedback only
});

// ---- dragend: fires on the card once the drag is over ----
board.addEventListener("dragend", (event) => {
  const cardEl = event.target.closest(".card");
  if (cardEl) cardEl.classList.remove("dragging");
});

// ---- dragover: fires continuously while hovering a column ----
board.addEventListener("dragover", (event) => {
  const column = event.target.closest(".column");
  if (!column) return;

  // Without this line, `drop` will never fire. This is the single
  // most common reason someone's drag-and-drop "doesn't work."
  event.preventDefault();

  column.classList.add("drag-over"); // visual feedback only
});

// dragleave: pure polish — removes the highlight when the drag
// exits a column without dropping there.
board.addEventListener("dragleave", (event) => {
  const column = event.target.closest(".column");
  if (column) column.classList.remove("drag-over");
});

// ---- drop: fires on the column when the user releases ----
board.addEventListener("drop", (event) => {
  const column = event.target.closest(".column");
  if (!column) return;

  event.preventDefault(); // stops the browser from e.g. opening a dropped link/file

  const droppedId = Number(event.dataTransfer.getData("text/plain"));
  const newStatus = column.dataset.status;

  // Same find-and-mutate pattern as your CRUD reference's
  // saveEdit() — locate the object, change one field, render().
  const card = cards.find(c => c.id === droppedId);
  if (card) card.status = newStatus;

  column.classList.remove("drag-over");
  render();
});


/*
  =========================================================
  WIRE UP THE ADD FORM
  =========================================================
*/
const input = document.getElementById("cardInput");
const addBtn = document.getElementById("addBtn");

addBtn.addEventListener("click", () => {
  addCard(input.value);
  input.value = "";
});
input.addEventListener("keydown", (e) => {
  if (e.key === "Enter") {
    addCard(input.value);
    input.value = "";
  }
});

render();
</script>

</body>
</html>
```