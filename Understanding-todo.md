The Todo app is a more spaghetti example, mostly because it's implemented using some abstractions used as an example.

The pipeline of Todo app is this:
At first, Add a click listener to the add button that will call `on-todo-add` whenever the button is clicked.

`on-todo-add`
Creates the element to add to the list, set the element's inner text to whatever was in the input box and reset the box

 The real kicker here though, is the "click-to" attribute
 click to attribute will
 1. evaluate the node it's attached to (create element) and put the evaluation inside a variable
 2. creates a node of the type it was passed (in this case, click-to="remove-node" so it's remove-node)
 3. builds an event listener on the variable in (1) and make it evaluate the node in (2)
 4. returns the modified variable

Break down of the actual code coming soon!