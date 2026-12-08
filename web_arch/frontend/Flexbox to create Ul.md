**The** `Flexbox Layout` (Flexible Box) module provides a more efficient way to lay out, align and distribute space among items in a container, even when their size is unknown and/or dynamic (thus the word “flex”).


![[00-basic-terminology.svg|697]]
 ###### Items will be laid out following either the `main axis` (from `main-start` to `main-end`) or the cross axis (from `cross-start` to `cross-end`).
 
- **main axis** – The main axis of a flex container is the primary axis along which flex items are laid out. Beware, it is not necessarily horizontal; it depends on the `flex-direction` property (see below).
- - **main-start | main-end** – The flex items are placed within the container starting from main-start and going to main-end.
- **main size** – A flex item’s width or height, whichever is in the main dimension, is the item’s main size.
- **cross axis** – The axis perpendicular to the main axis is called the cross axis. Its direction depends on the main axis direction.
- **cross-start | cross-end** – Flex lines are filled with items and placed into the container starting on the cross-start side of the flex container and going toward the cross-end side.

## Properties for the Parent (Flex Container)

#### `flex-direction`
This establishes the main-axis, thus defining the direction flex items are placed in the flex
container
![[flex-direction.svg]] 
```
.container { 
	flex-direction: row | row-reverse | column | column-reverse; 
}
```
- **`row` (default):** left to right in `ltr`; right to left in `rtl`
- **`row-reverse`:** right to left in `ltr`; left to right in `rtl`
- `column`: same as `row` but top to bottom
- **`column-reverse`:** same as `row-reverse` but bottom to top

#### `flex-wrap`
![[flex-wrap.svg]]
By default, flex items will all try to fit onto one line. You can change that and allow the items to wrap as needed with this property.
```
.container {
	flex-wrap: nowrap | wrap | wrap-reverse;
}
```
- **`nowrap` (default):** all flex items will be on one line
- **`wrap`:** flex items will wrap onto multiple lines, from top to bottom.
- **`wrap-reverse`:** flex items will wrap onto multiple lines from bottom to top.

#### `flex-flow`

This is a shorthand for the `flex-direction` and `flex-wrap` properties, which together define the flex container’s main and cross axes. The default value is `row nowrap`.

```css
.container {
  flex-flow: column wrap;
}
```

#### `justify-content`
- This defines the alignment along the main axis
- It helps distribute extra free space leftover when either all the flex items on a line are inflexible, or are flexible but have reached their maximum size.
```css
.container {
  justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly | start | end | left | right ... + safe | unsafe;
}
```
![[justify-content 1.svg]]

| Property name                     | Description                                              |
| --------------------------------- | -------------------------------------------------------- |
| `justify-content: flex-start;`    | Items are placed toward the start of the flex direction. |
| `justify-content: flex-end;`      | Items are placed toward the end of the flex direction.   |
| `justify-content: start;`         | Items are placed at the start of the writing direction.  |
| `justify-content: end;`           | Items are placed at the end of the writing direction.    |
| `justify-content: left;`          | Items move toward the left side of the container.        |
| `justify-content: right;`         | Items move toward the right side of the container.       |
| `justify-content: center;`        | Items are placed in the center of the flex line.         |
| `justify-content: space-between;` | Items are evenly distributed across the line.            |
| `justify-content: space-around;`  | Items get equal space around each item.                  |
| `justify-content: space-evenly;`  | Items and edges have exactly equal spacing.              |

There are also two additional keywords you can pair with these values: `safe` and `unsafe`. Using ==`safe` ensures that however you do this type of positioning, you can’t push an element such that it renders off-screen== (e.g. off the top) in such a way the content can’t be scrolled too (called “data loss”).

#### `align-items`
![demonstration of differnet alignment options, like all boxes stuck to the top of a flex parent, the bottom, stretched out, or along a baseline](https://css-tricks.com/wp-content/uploads/2018/10/align-items.svg)

  
This defines the default behavior for how flex items are laid out along the **cross axis** on the current line. Think of it as the `justify-content` version for the cross-axis (perpendicular to the main-axis).
```css
.container {
  align-items: stretch | flex-start | flex-end | center | baseline | first baseline | last baseline | start | end | self-start | self-end + ... safe | unsafe;
}
```

- **`stretch` (default):** stretch to fill the container (still respect min-width/max-width)
- **`flex-start` / `start` / `self-start`:** items are placed at the start of the cross axis. The difference between these is subtle, and is about respecting the `flex-direction` rules or the `writing-mode` rules.
- **`flex-end` / `end` / `self-end`:** items are placed at the end of the cross axis. The difference again is subtle and is about respecting `flex-direction` rules vs. `writing-mode` rules.
- **`center`:** items are centered in the cross-axis
- **`baseline`:** items are aligned such as their baselines align
The `safe` and `unsafe` modifier keywords can be used in conjunction with all the rest of these keywords and deal with ==helping you prevent aligning elements such that the content becomes inaccessible==.

#### `align-content`

![examples of the align-content property where a group of items cluster at the top or bottom, or stretch out to fill the space, or have spacing.](https://css-tricks.com/wp-content/uploads/2018/10/align-content.svg)
* This aligns a flex container’s lines within when there is extra space in the cross-axis, 
* similar to how `justify-content` aligns individual items within the main-axis.
* This property only takes effect on multi-line flexible containers, where `flex-wrap` is set to either `wrap` or `wrap-reverse`). 
*  A single-line flexible container (i.e. where `flex-wrap` is set to its default value, `no-wrap`) will not reflect `align-content`.
```css
.container {
  align-content: flex-start | flex-end | center | space-between | space-around | space-evenly | stretch | start | end | baseline | first baseline | last baseline + ... safe | unsafe;
}
```

- **`normal` (default):** items are packed in their default position as if no value was set.
- **`flex-start` / `start`:** items packed to the start of the container
- **`flex-end` / `end`:** items packed to the end of the container.
- **`center`:** items centered in the container
- **`space-between`:** items evenly distributed; the first line is at the start of the container while the last one is at the end
- **`space-around`:** items evenly distributed with equal space around each line
- `space-evenly`: items are evenly distributed with equal space around them
- `stretch`: lines stretch to take up the remaining 
#### `gap`, `row-gap`, `column-gap`
![[gap-1.svg]]
The `gap` property explicitly controls the space between flex items. It applies that spacing _only between items_ not on the outer edges.

```css
.container {
  display: flex;
  ...
  gap: 10px;
  gap: 10px 20px; /* row-gap column gap */
  row-gap: 10px;
  column-gap: 20px;
}
```
## Properties applied to flex items
#### `flex-grow`
![two rows of items, the first has all equally-sized items with equal flex-grow numbers, the second with the center item at twice the width because its value is 2 instead of 1.](https://css-tricks.com/wp-content/uploads/2018/10/flex-grow.svg)
- This defines the ability for a flex item to grow if necessary. 
- It accepts a unitless value that serves as a proportion. 
- It dictates what amount of the available space inside the flex container the item should take up.
- If all items have `flex-grow` set to `1`, the remaining space in the container will be distributed equally to all children
- If one of the children has a value of `2`, that child would take up twice as much of the space as others.
- Negative numbers are invalid.
```css
.item {
  flex-grow: 4; /* default 0 */
}
```

#### `flex-shrink`
- This defines the ability for a flex item to shrink if necessary.
- Negative numbers are invalid

```css
.item {
  flex-shrink: 3; /* default 1 */
}
```

#### `flex-basis`
- This defines the default size of an element before the remaining space is distributed
- It can be a length (e.g. 20%, 5rem, etc.) or a keyword
- `auto` keyword means “look at my width or height property” (which was temporarily done by the `main-size` keyword until deprecated)
- `content` keyword means “size it based on the item’s content”
- If set to `0`, the extra space around content isn’t factored in.
- If set to `auto`, the extra space is distributed based on its `flex-grow` value
```css
.item {
  flex-basis:  | auto; /* default auto */
}
```
#### `flex`
This is the shorthand for `flex-grow,` `flex-shrink` and `flex-basis` combined.
```css
.item {
  flex: none | [ <'flex-grow'> <'flex-shrink'>? || <'flex-basis'> ]
}
```

#### `align-self`
![One item with a align-self value is positioned along the bottom of a flex parent instead of the top where all the rest of the items are.](https://css-tricks.com/wp-content/uploads/2018/10/align-self.svg)
This allows the default alignment (or the one specified by `align-items`) to be overridden for individual flex items.
```css
.item {
  align-self: auto | flex-start | flex-end | center | baseline | stretch;
}
```