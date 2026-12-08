### Restaurant Kitchen Ticketing System

**Problem Statement:** Create a flow where individual items are grouped together into "Tickets" and sent to the kitchen, similar to how your staged files were grouped into a commit. **Requirements:**

- **Menu Area:** Input field to type a dish name (e.g., "Burger") and an "Add to Order" button.
    
- **Current Order Area:** Lists the items currently being prepared for the customer. Includes a "Send to Kitchen" button.
    
- **Kitchen Area:** When "Send to Kitchen" is clicked, all items in the Current Order are grouped into a single "Ticket" card (e.g., Ticket #1: Burger, Fries). The Current Order area is then cleared.
    
- Each Ticket in the Kitchen area should have a "Mark as Served" button, which removes the ticket from the DOM. **What it tests:** Grouping a flat array of items into nested objects/arrays, clearing state, and generating complex nested DOM elements (chips inside a card).

- Creating a simple CRUD app using HTML, CSS, and JavaScript to manage a list of items.
    
    - Set up a basic HTML structure with a form for input.
        
    - Use JavaScript to handle form submission and add items to an array.
        
    - Implement functions to read, update, and delete items from the array.
        
    - Display the list of items dynamically on the webpage.
        
    - Use local storage to persist data across page refreshes.