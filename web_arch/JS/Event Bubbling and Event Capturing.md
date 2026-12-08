### Event
- the ability to run code when a certain event happens
- This could be a user clicking a button or any other events you might think of that could trigger some code to run.
- An event can be called by different actions. Examples are clicks, mouse movements, and time intervals.
- JavaScript creates an event object whenever an event occurs. This object has properties and methods, and provides details about the event.
- You can set a function that will be executed whenever the event occurs with event handlers in JavaScript.
- The event object is automatically created whenever the event is triggered. This object is therefore passed as an argument to the event handler function.
### Event Handlers
- Event handling in JavaScript makes applications and webpages responsive and interactive
- They do this by defining and managing events and performing specific actions whenever those events occur.
- An event handler is any function or method specifically define to respond to a specific event in JavaScript, It is also responsible for the execution of code when a particular event occurs
## Event Flow in the DOM
#### 1. **The Capturing Phase:**
   - this is the first phase in the event flow
   - Before the click reaches the final clicked element, it passes through all parent elements from the top of the DOM tree downward.
```html
		<div id="parent">
			<button id="child">Click me</button>
		</div>
```
- even if the button is clicked, the event first passes through `document`, then `html`, then `body`, then `div#parent` and finally reaches `button#child`
##### Trickling down:
- event **passes through every ancestor** before reaching the button, This downward movement is why it's called **capturing** or **trickling down**.
- It means the event is moving **from outer elements to inner elements**, So instead of starting at the button, it “catches” each parent on the way down.
- we can attach a listener that runs during the capturing by setting the third argument:
```JS
parent.addEventListener("click", () => {
  console.log("parent capture");
}, true);
```
#### 2. **The Target Phase:**
- This phase start immediately after the capturing ends, this phase is the end of capturing and beginning of the bubbling phase.
- This is the phase where the event **finally reaches the element that the user actually interacted with**.
- In this phase the browser has traveled the `target` from the `root` of the DOM from the capturing phase the event stops at the target elem.
- Now, any `eventListener` directly attached to target element are executed and finally after all the target listeners finished executing, the even enters the **Bubbling Phase** unless the **propagation is stopped**.  
##### Target Element
- Target Element is the element on which the event originally occurred, it's available through `event.target`.
```JS
button.addEventListener("click", (event) => {
    console.log(event.target); // <button>
});
```
- The **Target Phase occurs only once** for every event.
- `event.target` **always refers to the element where the event originated**, regardless of which listener is currently executing.
- Both **capturing listeners** (`capture: true`) and **bubbling listeners** (`capture: false`) can exist on the target element.
- After the Target Phase completes, the event automatically enters the **Bubbling Phase** unless `event.stopPropagation()` is called.
#### 3. **The Bubbling Phase:** 
- The Bubbling phase is the third and final phase of the DOM event flow, this start immediately after the Target Phase ends.
- During this phase the event travels upwards from the target element to the root of the DOM tree, it's reverse of the capturing.
##### Bubbling working
- the event begins at the target element, then it moves up through each ancestor element.
- the event continues bubbling until it reach the `document` and then the browser's `window` object internally.
- as the event reaches each ancestor, the browser ask: **Dose this element have a bubbling even listener for this event.**
- if yes, that listener executes, if no, the browser moves to the next ancestor this'll continues until there's no more ancestors.
- By default, `addEventListener()` registers **bubbling event listeners**. These listeners execute during the **Bubbling Phase**.
- Since `capture` defaults to `false`
  `button.addEventListener("click", handler);` is same as,
  `button.addEventListener("click", handler, false);`
- Bubbling makes **`Event Delegation`** possible.
- Instead of attaching listeners to every child element, you can attach **one listener to a common parent** and determine which child triggered the event using `event.target`.
## How Does the `event.stopPropagation` Method Work?
- By default, all event handlers are registered in the bubbling phase. This default config can be modified by adding `event.stopPropagation` method to the target elem.
- this method stops propagation, any other listener of the same type of event on some ancestor element will not trigger their event listener for the event.
## What is Event Delegation?
- Event delegation makes it easier  to manage and handle events on multiple child elements.
- It takes advantage of the DOM bubbling phases (the events on the child element rise to their parent element) 
- This means setting event listeners on ancestor elements allows you to handle events efficiently, unlike setting event listeners on individual elements that trigger the events.