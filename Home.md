## Introduction to NodeP
NodeP is a programming language that is also it's core data structure, this allows for some interesting stuff:
In the process of compiling / interpreting, programming languages will convert the code into AST - Abstract Syntax Tree.

```mermaid
graph TD; 
If-->Smaller; 
Smaller-->1
Smaller-->2
If-->id1(Print); 
id1-->a("1 is smaller than 2")
id2-->b("2 is smaller than 1")
If-->id2(Print); 
```
What NodeP is trying to do, is to give you full control over that syntax tree.
You can do some very wild things, what you do is really up to your imagination.



### Under the hood
Understanding how NodeP works under the hood is essential for debugging and extending it.
The NodeP Interpreter is built on javascript and the DOM, therefor any built-in node will have similar functionality to it's javascript parent.
#### Attributes & Nodes
NodeP consists of two main building blocks: attributes and nodes. 
They are both case-insensitive and are basically a function, however they work in different ways.

Attributes are attached to nodes, and they execute before the node itself execute (their execution order is from left to right).

There aren't any good examples of attributes built in, because they can always be replaced with a node, so let's assume we have an attribute that executes the same node 10 times
```html
<print do-times="10">print me 10 times please.</print>
```
the above code be executed 10 times

Nodes on the other hand are standalone, they are called after all of their attributes have done their executions

This is means that you can use attributes to change it's node code at execution!
#### Scope & offset
Scope defines all the local variables, current element, previous scope and evaluation result of every execution of nodes.

A new scope is created starting with the first attribute and returning to the older scope only happens when the executed node has finished it's execution.

If you want to refer to an element in a higher scope you can call `offset-scope` with a number of the offset
if you want to execute a node in a higher scope, you can use `unwind-scope` and if you want inside the unwind-scope to execute a node from the current scope you can wrap it's execution with `rewind-scope`
#### Variables
Variables are stored in a dictionary inside each scope, `get-variable` & `set-variable` nodes will get and set the first variable in the closest scope, if set didn't find any, it will create one in current scope.

`define-variable` node will always create a node at current scope, and can also receive only one name to initialise it with null.
#### Events
Events can be attached to any element using the `add-event-listener` node, when an event is dispatched, the third argument in the event listener get's added an attribute called `event-id` which can be used with `get-event` node to get the event and it's details.

To make your own event, use the `make-event` and `dispatch-event` nodes which have the same functionality as in javascript.
#### Evaluation and arguments
Evaluation of nodes in NodeP is made "by request"
any node will not be evaluated unless it is being passed to the evaluator.
every node will get one of it's children and evaluate it only if it needs to do so, most of the nodes do need evaluated result, but
sometimes you don't want evaluation to happen.

to solve that you can use the `identity` node which returns it's unevaluated first child
so the code:
```html
<append-childs>
	<some-element>
	<identity><plz-no-eval-me></identity>
```
will result in appending `some-element` the `plz-no-eval-me` as a child.


In NodeP there is no arguments, if you want to get the children of a node you will have to grab it yourself or build an attribute/node that grabs them for you (hint: in the examples folder there is one).
