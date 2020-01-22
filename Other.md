# Documentation
in here, everything that couldn't find a place in exactly one category of docs
## Attributes
### debug
prints the node scope after evaluation
##### Expected values:
none
###### Example
```html
<!-- Prints the entire node scope and it's evaluation result-->
<add debug>
	<number>1</number>
	<number>2</number>
</add>
```
---
## Nodes
---
### print
Print will print to the javascript console a formatted string of it's children, or if it only have one element child it will print that element:
##### Expected arguments:
Any combination of nodes and text
##### Return value:
The formatted string printed
###### Example
```html
<!-- Prints out "this sentence is false" -->
<print>this sentence is <boolean>no</boolean>!</print>
```
---
### begin
Evaluates all of it's children from first (Top) to last (bottom)
##### expected arguments:
nodes (text will be ignored)
##### Return value:
Last evaluated child
###### Example
```html
<!-- prints "this is executed first" and "this is executed second" -->
<begin>
<print>this is executed first</print>
<print>this is executed second</print>
</begin>
```




---
### define-variable
Defines a variable with name {arg1} in the executed scope
##### Expected arguments:
1. variable name
2. (optional) value to set it
##### Return value:
The value that was set
###### Example
```html
<!-- x=123 -->
<define-variable>
<name>x</name>
<number>123</number>
</define-variable>
```


---
### set-variable
set an existing variable or creates and set a variable to value
##### Expected arguments:
1. name of existing/new variable
2. value to set it
##### Return value:
The value set
###### Example
```html
<!-- x = 1 -->
<set-variable><name>x</name><number>1</number></print>
```
---
### get-variable
returns the variable with the name {arg1}
##### Expected arguments:
1.  name of variable to return
##### Return value:
returns the variable
###### Example
```html
<!-- considering last example(x=1), returns 1 -->
<get-variable>x</get-variable>
```
---


### is-variable-set
checks whether a variable is set or not
##### Expected arguments:
Variable name
##### Return value:
Boolean
###### Example
```html
<!-- assuming x = something, returns true -->
<is-variable-set>x</is-variable-set>
```



---
### identity
returns an unevaluated node
##### Expected arguments:
1.  node to return unevaluated
##### Return value:
unevaluated node
###### Example
```html
<!-- x = <get-variable>wo</get-variable> -->
<set-variable>
<name>x</name>
<identity><get-variable>wo</get-variable></identity>
</set-variable>
```


---
### get-value
returns the value of a node, if such exist (some_node.value in javascript)
##### Expected arguments:
node to return value of
##### Return value:
value or null
###### Example
```html
<!-- returns the text in "inputbox" -->
<get-value>
<get-element-by-id>inputbox</get-element-by-id>
</get-value>
```
---
### set-value
Sets the value of a node
##### Expected arguments:
1. node to set value of
2. new value to set
##### Return value:
the new value
###### Example
```html
<!-- Deletes the content of inputbox element -->
<set-value>
<get-element-by-id>inputbox</get-element-by-id>
<string></string>
</set-value>
```






---
### first-node-from-string
grabs and convert the first node of a string
##### Expected arguments:
1.  a string o
##### Return value:
a node that is the first of a string
###### Example
```html
<!-- returns the node <a></a> -->
<first-node-from-string>
	<string>
		<a></a><b></b>
	</string>
</first-node-from-string>
```
---
### object-from-json
convert a string made out of children into an object
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
parsed object, made out of JSON
###### Example
```html
<!-- returns the object {a:1} -->
<object-from-json>
{"a":1}
</object-from-json>
```
---
### length
returns the length property of an object
##### Expected arguments:
1. Object with length (array, string, etc)
##### Return value:
the length
###### Example
```html
<!-- returns 3 -->
<length><string>123</string></length>
```


---
### sleep
executes {arg2} after {arg1} milliseconds
##### Expected arguments:
1. time to wait in milliseconds
2. node to execute after the wait
##### Return value:
technically the evaluation but it's async so probably undefined in most cases
###### Example
```html
<!-- Prints out "bo" after a second -->
<sleep><number>1000</number><print>bo</print></sleep>
```


---
### import-package
imports a package of NodeP
see [Understanding packages and extensions](https://github.com/matan1905/NodeP/wiki/Understanding-packages-and-extensions)
##### Expected arguments:
package name, Any combination of children and text nodes
##### Return value:
null
###### Example
```html
<!-- imports shorterNodeNames.npp from packages folder -->
<import-package>packages/shorterNodeNames.npp</import-package>
```
---
### import-extension

imports an extension of NodeP
see [Understanding packages and extensions](https://github.com/matan1905/NodeP/wiki/Understanding-packages-and-extensions)
##### Expected arguments:
extension name, Any combination of children and text nodes
##### Return value:
null
###### Example
```html
<!-- imports unimplemented.js from extensions folder -->
<import-extension>extensions/unimplemented.js</import-extension>
```