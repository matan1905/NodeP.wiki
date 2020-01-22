---
### evaluate-node
evaluates a node {arg1}
##### Expected arguments:
1. Node to evaluate
##### Return value:
Evaluation result
###### Example
```html
<!-- Prints out hi, returns hi -->
<evaluate-node><print>hi</print></evaluate-node>
```


---
### offset-scope
returns the node in that called this element {arg1} times
##### Expected arguments:
1. offset, how much back you want to go
##### Return value:
node from earlier scope
###### Example
```html
<!-- returns the node 2 scopes ago, if it's inside a node definition
 it will return the same node (useful to get children of for arguments)-->
<set-variable>
<name>this</name>
<offset-scope>2</offset-scope>
</set-variable>
```
---
### unwind-scope
evaluates nodes in a previous scope (by an offset)
##### Expected arguments:
1. offset number
* rest nodes to execute in that scope
##### Return value:
last evaluation
###### Example
```html
<!-- defines a variable 3 scopes ago-->
<unwind-scope>
<number>3</number>
<define-variable><name>it doesntmatter</name></define-variable>
</unwind-scope>
```
---
### rewind-scope
temporary reset scope to latest one inside of an unwind scope
##### Expected arguments:
1. node to rewind execution
##### Return value:
evaluation result of node
###### Example
```html
<!--  defines a variable 3 scopes ago with a value available on from current scope -->
<unwind-scope>
<number>3</number>
	<define-variable><name>it doesntmatter</name>
		<rewind-scope>
			<get-variable>only reachable in latest scope<get-variable>
		</rewind-scope>
	</define-variable>
</unwind-scope>
```
---
### error
throws an error
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
no returning from this one
###### Example
```html
<!-- throws with the message "That is illegal" -->
<error>That is illegal<error>
```


