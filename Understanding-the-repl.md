The REPL reads a line, executes it and prints the results.

Before we dive into the NodeP code, let's examine the HTML a little bit
```html
 <div class="repl">
	<h1>REPL</h1>
		<div class="output">
			<ul id="list">
            </ul>
        </div>
        <form width="100%" onsubmit="return false">
            <input id="terminal" type="text" />
            <br>
            <br>
            <input type=submit id="eval">
        </form>
</div>
```
a few things:
- The form's onsubmit returns false, this is to prevent any reloading of the page while also allowing hitting Enter to evaluate
- The output will be represented as a list inside the ul element

The first thing we do is adding a listener to the button's click event
```html
 <add-event-listener>
	<get-element-by-id>eval</get-element-by-id>
	<name>click</name>
	<on-eval-click></on-eval-click>
</add-event-listener>
```
add-event-listener receives 3 arguments:
- (Evaluating) An  element
- (Evaluating) An event name
- (Not evaluating) A node to execute once event triggered

> The "Evaluating" part is to whether it will evaluate the
> `get-element-by-id` to add the listener to the element with that id,
> or whether to add the element `get-element-by-id` itself.

When the button is clicked, `on-eval-click` is executed. let's see what happens over there
first, let's find it's not so far definition:
```html
<define-node>
	<name>on-eval-click</name>
	<begin>
		...
	</begin>
</define-node>
```
This definition means that whenever `on-eval-click` node is reached, whatever in the `begin` node will be evaluated.

> before we go further into the code, let's define what happens on the
> button click:
> 1. We create a list item `<li>` element
> 2. We set the element text to the evaluated result of whatever is in the input box (with the id of "terminal")
> 3. We the input box's text to nothing
> 4. we add the `<li>` element into the list (the `ul` element)

Creating a new element is an easy task, we just use the `create-node` node. We then pass that into a variable called `item` for further processing
```html
<set-variable>
	<name>item</name>
	<create-node>li</create-node>
</set-variable>
```

Next, we get the input box (the element with the id "terminal") using `get-element-by-id`, and to extract the text within we use the `get-value` node.

However, that text is a string! 
so we have to convert it to a node! to do that we use `first-node-from-string`

now that we have a node to evaluate, we evaluate it using the `evaluate-node` node.

We then convert the result into a string using `name` node.

To set the `<li>` element we have created before (`item`) we use `set-node-inner-to-text` which will take a variable (`item`!!!) and what text to set it to (the whole shenanigans above)
```html
<set-node-inner-to-text>
	<get-variable>item</get-variable>
	<name>
		<evaluate-node>
			<first-node-from-string>
				<get-value>
					<get-element-by-id>terminal</get-element-by-id>
				</get-value>
			</first-node-from-string>
		</evaluate-node>
	</name>
</set-node-inner-to-text>
```

next, a more chill task, we set the input box text back to nothing:
```html
<set-value>
	<get-element-by-id>terminal</get-element-by-id>
	<name></name>
</set-value>
```
The final task we have, adding the item to the `ul` list:
```html
<append-childs>
	<get-element-by-id>list</get-element-by-id>
	<get-variable>item</get-variable>
</append-childs>
```

