[[Flexbox to create Ul]]
## Semantic Element

* A semantic element clearly describes its meaning to both the browser and the developer.
* Examples of **non-semantic** elements: `<div>` and `<span>` - Tells nothing about its content.
* Examples of **semantic** elements: `<img>`, `<table>`, and `<article>` - Clearly defines its content.
#### Semantic HTML Tags
- **`<article>`**
    - Specifies independent, self-contained content.
    - An article should make sense on its own and should be possible to distribute independently from the rest of the website.
- **`<aside>`**
    - Represents content indirectly related to the main content.
    - Commonly used for sidebars, additional notes, related links, ads, or extra information.
- **`<details>`**
    - Creates an expandable/collapsible disclosure section.
    - Allows users to show or hide additional information.
- **`<figcaption>`**
    - Defines a caption or description for a `<figure>` element.
    - Usually describes images, diagrams, illustrations, or code snippets.
- **`<figure>`**
    - Represents self-contained content like images, diagrams, charts, illustrations, or code examples.
    - Commonly used together with `<figcaption>`.
- **`<footer>`**
    - Defines the footer section of a document or a section.
    - Usually contains copyright information, author details, links, or contact information.
- **`<header>`**
    - Represents introductory content or a group of navigational links.
    - Usually contains headings, logos, menus, or introductory elements.
- **`<main>`**
    - Defines the main content of a webpage.
    - Represents the primary content unique to that page.
- **`<mark>`**
    - Highlights text for reference or importance.
    - Commonly used for search results or emphasizing specific content.
- **`<nav>`**
    - Defines a section containing major navigation links.
    - Not every link belongs inside `<nav>`, only important navigation blocks.
- **`<section>`**
    - Represents a thematic grouping of related content.
    - Usually contains a heading and groups similar information together.
- **`<summary>`**
    - Defines the visible heading for a `<details>` element.
    - Clicking it expands or collapses the hidden details.
- **`<time>`**
    - Represents dates or times in a machine-readable format.
    - Used for events, schedules, publishing dates, and timestamps.

#### Accessibility object model (AOM)
* As the browser parses the content received, it builds the document object model (DOM) and the CSS object model (CSSOM).
* It then also builds an [accessibility tree]. Assistive devices, such as screen readers, use the AOM to parse and interpret content.
## HTML `<meta>` Tag

* The [head] of an HTML document is the part that is not displayed in the web browser when the page is loaded.
*  It contains metadata information such as the page `<title>`, links to [CSS] (if you choose to style your HTML content with CSS), links to custom favicons, and other metadata (data about the HTML, such as the author, and important keywords that describe the document).
* The `<meta>` tag defines metadata about an HTML document. Metadata is data (information) about data.
* `<meta>` tags always go inside the `<head>` element, and are typically used to specify character set, page description, keywords, author of the document, and viewport settings.
## CSS Box Model

* the term "box model" is used when talking about web design and layout, it's  essentially a box that wraps around every HTML element, every box consists of four parts: ==content, padding, borders and margins==.
* **Content** - The content of the box, where text and images appear
- **Padding** - Clears an area around the content. The padding is transparent
- **Border** - A border that goes around the padding and content
- **Margin** - Clears an area outside the border. The margin is transparent
#### Width and Height of an Element
* In order to set the width and height of an element correctly in all browsers, you need to know how the box model works.
* When you set the width and height properties of an element with CSS, you just set the width and height of the **content area**
*  To calculate the total width and height of an element, you must also include the padding and borders.
* ```
  div {  
	  width: 320px;  
	  height: 50px;  
	  padding: 10px;  
	  border: 5px solid gray;  
	  margin: 0;
  }
  ```
* the actual calculation:
  $$
\begin{aligned}
&320\text{px} \quad \text{(width of content area)}\\
+&20\text{px} \quad \text{(left padding + right padding)}\\
+&10\text{px} \quad \text{(left border + right border)}\\
=&350\text{px} \quad \text{(total width)}
\end{aligned}
$$

$$
\begin{aligned}
&50\text{px} \quad \text{(height of content area)}\\
+&20\text{px} \quad \text{(top padding + bottom padding)}\\
+&10\text{px} \quad \text{(top border + bottom border)}\\
=&80\text{px} \quad \text{(total height)}
\end{aligned}
$$ 
* The total width of an element should be calculated like this:
	* **==Total element width==** = width + left padding + right padding + left border + right border
	* **==Total element height==** = height + top padding + bottom padding + top border + bottom border
* The ==margin property also affects the total space== that the box will take up on the page, but the ==margin is not included in the actual size of the box==. The box's total width and height stops at the border.
## CSS selectors

* ==Selector==: It is a pattern of elements and other terms that tell the browser which HTML elements should have the CSS property values inside the rule applied to them.
* ==Type Selector==: **type selector** is sometimes called a _tag name selector_ or _element selector_ because it selects an HTML tag/element in your document
* ==Class Selector==: The case-sensitive class selector starts with a dot (`.`) character. It will select everything in the document with that class applied to it.
	* ```
	  .highlight { background-color: yellow; }
	  ```
	* Multiple elements can share the same class.
	- Changing the CSS rule updates every element using that class.
	  
##### Target Specific Elements With Class
* - Combine element selector + class selector.
- Applies styles only when that specific element contains the class.
- No space between element name and class.
- ```
	  span.highlight {
		  color: red;
	  }
  ```
* Targets only:

```
<span class="highlight">Text</span>
```
- Does not affect:

```
<h1 class="highlight">Heading</h1>
```
##### Multiple Classes On Elements

- One element can have multiple classes.
- Classes can be targeted individually or together.

```
<div class="notebox warning">
  Warning message
</div>
```
###### Chaining Multiple Classes
- Selects an element only when **all classes exist together**.
- No spaces between class names.
```
.notebox.warning {
  border-color: orange;
}

.notebox.danger {
  border-color: red;
}
```
- Matches: selects elements having both classes.
```
<div class="notebox danger"></div>
```
- Does not match:
```
<div class="danger"></div>
```
because `notebox` class is missing.
#### ID Selectors
- **ID Selector (`#idName`)**
    - Selects an element with a specific `id`.
    - Uses `#` instead of `.`.
    - IDs are **case-sensitive**.
    - An ID should only be used **once per page**.
    - An element can have only **one ID value**.
```css
#one {
  background-color: yellow;
}
```

```html
<p id="one">Content</p>
```
---
#### Target Specific Element With ID
- Combine element selector + ID selector.
- Applies only when both element and ID match.
- No space between element and ID.
```css
h1#heading {
  color: purple;
}
```
Matches:
```html
<h1 id="heading">Title</h1>
```
---
#### Selector Lists
- Used to apply the same styles to multiple selectors.
- Separate selectors using commas `,`.
Instead of:
```css
h1 {
  color: blue;
}

.special {
  color: blue;
}
```

Use:
```css
h1,
.special {
  color: blue;
}
```
- Improves readability and avoids repeated CSS.
---
#### Invalid Selectors In Lists
- If one selector in a selector list is invalid, the **entire rule is ignored**.
Example:
```css
h1, ..special {
  color: blue;
}
```
- `..special` is invalid.
- Both selectors fail.
---
#### Universal Selector (`*`)
- Selects every element on the page.
- Used for applying global styles.
Example:
```css
* {
  margin: 0;
}
```
- Commonly used in CSS reset stylesheets.
- Should be used carefully because it affects everything.
---
#### Universal Selector With Descendants
- Selects all elements inside another element.
```css
p * {
  color: red;
}
```
- Targets every nested element inside `<p>`.
---
#### Universal Selector For Clarity
Without `*`:
```css
article :first-child {
  font-weight: bold;
}
```
Can be confused with:
```css
article:first-child {
  font-weight: bold;
}
```
Clearer version:
```css
article *:first-child {
  font-weight: bold;
}
```
Shows that we are selecting child elements inside `<article>`.
___
#### Key Points
- `#id` → selects element by unique ID.
- `element#id` → selects specific element with ID.
- `selector1, selector2` → applies same CSS to multiple selectors.
- Invalid selector in list → whole rule fails.   
- `*` → targets every element globally.

## `display` CSS property

* controls how an element is shown on the page
* `display: value`
#### `display`

| Property name            | Description                                                                                                                                                     |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `display: inline;`       | Shows the element like text, similar to `<span>`. It stays in the same line, and `width` / `height` do not work properly. Common for small text-level elements. |
| `display: block;`        | Shows the element as a block, similar to `<p>`. It starts on a new line and takes full available width.                                                         |
| `display: contents;`     | Removes the container box itself, but keeps its children visible. The child elements behave as if they were moved one level up in the DOM.                      |
| `display: flex;`         | Makes the element a block-level flex container. Used for flexible layout, alignment, and spacing of child elements.                                             |
| `display: grid;`         | Makes the element a block-level grid container. Used for arranging items in rows and columns.                                                                   |
| `display: inline-block;` | Behaves like an inline element, but `width` and `height` can be set. Useful when you want inline flow with block-like sizing.                                   |
| `display: inline-flex;`  | Behaves like an inline element, but its children are arranged using flexbox.                                                                                    |
| `display: inline-grid;`  | Behaves like an inline element, but its children are arranged using grid.                                                                                       |
| `display: inline-table;` | Makes the element behave like a table while still staying inline.                                                                                               |
| `display: list-item;`    | Makes the element behave like a list item, similar to `<li>`.                                                                                                   |
| `display: run-in;`       | Can behave like block or inline depending on context. Rarely used in practice.                                                                                  |
| `display: table;`        | Makes the element behave like a `<table>`.                                                                                                                      |
| `display: none;`         | Completely removes the element from the page. It takes up no space.                                                                                             |
| `display: initial;`      | Resets the property to its default browser value.                                                                                                               |
| `display: inherit;`      | Inherits the `display` value from the parent element.                                                                                                           |
##### Quick points
- **`inline`** → stays in line with text
- **`block`** → starts on a new line
- **`flex`** → flexible alignment of items
- **`grid`** → row and column layout
- **`none`** → hidden completely

## `position` CSS property

* this css property sets how an element is positioned in a document.

#### `static`
* The element is positioned according to the [Normal Flow] of the document. 
* The [`top`], [`right`], [`bottom`], [`left`] and [`z-index`] properties have _no effect_. 
* This is the default value.
#### `relative`
* The element is positioned according to the normal flow of the document.
* Then you can **move it a little** using `top`, `right`, `bottom`, and `left`.
* The movement is **relative to its own original position**. Other elements **do not move** because of it.
- The space for that element in the layout **stays reserved**, like it never moved.
- If you set `z-index` to something other than `auto`, it can create a **new stacking context**.
- Relative = ==keep the space, shift the box==
#### `absolute`
* Removes the elements from the normal page flow.
* it dose not keep any space in the layout
* it's ==positioned relative to the nearest positioned parent==, if no parent exists it uses the page/container itself.
* `top`, `right`, `bottom`, and `left` decide its final spot, It can create a new stacking context if `z-index` is not `auto`.
* Its margins do **not** collapse with other elements’ margins.
* Absolute = ==taken out of flow and placed relative to a parent==
#### `fixed`
- Removes the element from the normal page flow, It does **not** keep any space in the layout.
- It is ==positioned relative to the **viewport**== (screen window).
- `top`, `right`, `bottom`, and `left` decide its final spot. it always creates a new stacking context.
- In print, it stays in the same place on every page.
- Fixed = ==stays stuck to the screen==
#### `sticky`
* Starts in the normal page flow, it behaves normally until you scroll to a certain point.
- Then it “sticks” relative to the nearest scrolling parent.
- `top`, `right`, `bottom`, and `left` decide when and where it sticks. It does not affect other elements’ positions.
- always creates a new stacking context.
- it sticks to the nearest ancestor with scrolling enabled 
- Sticky = ==normal first, fixed later while scrolling==

