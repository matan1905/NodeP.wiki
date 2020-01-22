---
### define-node
Defines a node with name {arg1} that will execute {arg2} when evaluating the name {arg1}
##### Expected arguments:
1. definition name
2. Something to execute once that name is evaluated
##### Return value:
The defined name
###### Example
```html
<!--can now use <print-hello-world></print-hello-world> as a node that will print "hello world!"-->
<define-node>
<name>print-hello-world</name>
<print>hello world!</print>
</define-node>
```
---
### create-node
Create's a node (element) of passed type
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
Created node
###### Example
```html
<!-- creates <print> node -->
<create-node>print</create-node>
```
---
### insert-adjacent-element
[Does the same thing as this](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentElement)
##### Expected arguments:
1. TargetElement
2. position
3. insertion element
##### Return value:
The element that was inserted, or null, if the insertion failed.
###### Example
```html
<!-- inserts "insert this" into "some element" after the end -->
<insert-adjacent-element>
<get-variable>some element</get-variable>
<string>afterend</string>
<get-variable>insert this</get-variable>
</insert-adjacent-element>
```
---
### prepend-children
prepend all given children
##### Expected arguments:
1. node to prepend children to
* Rest: node to prepend
##### Return value:
node prepended to (arg1)
###### Example
```html
<!-- "some element" will now have his first child the result of "insert this" -->
<prepend-children>
<get-variable>some element</get-variable>
<get-variable>insert this</get-variable>
</prepend-children>
```
---
### append-children

append all given children
##### Expected arguments:
1. node to append children to
* Rest: node to append
##### Return value:
node appended to (arg1)
###### Example
```html
<!-- "some element" will now have his last child the result of "insert this" -->
<append-children>
<get-variable>some element</get-variable>
<get-variable>insert this</get-variable>
</append-children>
```
---
### remove-node
removes a node from it's parent
##### Expected arguments:
1. Node
##### Return value:
null
###### Example
```html
<!-- removes "node to remove" -->
<remove-node>
<get-variable>node to remove</get-variable>
</remove-node>
```
---
### clone-node
returns a deep copy of a node
##### Expected arguments:
1. Node to copy
##### Return value:
returns a deep copy of a node
###### Example
```html
<!-- returns a copy of node to clone -->
<clone-node>
<get-variable>node to remove</get-variable>
</clone-node>
```
---
### replace-node
replaces a node with another
##### Expected arguments:
1. node to replace
2. replacing node
##### Return value:
The formatted string printed
###### Example
```html
<!-- replaces "replace me" with "ok" -->
<clone-node>
<get-variable>replace me</get-variable>
<get-variable>ok</get-variable>
</clone-node>
```
---
### get-children
returns all children of a node
##### Expected arguments:
1. node to return children of
##### Return value:
 array of children
 ###### Example
```html
<!-- returns all of daddy's children -->
<get-children>
<get-variable>daddy</get-variable>
</get-children>
```
---
### get-node-definition
returns the node definition of name
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
node definition
###### Example
```html
<!-- returns the node definition of print-->
<get-node-definition>print</get-node-definition>
```
---
### get-node-name
returns a node's name
##### Expected arguments:
node to return name of
##### Return value:
string of node name
###### Example
```html
<!-- assuming xnode=<X></X> returns "X" -->
<get-node-name>
<get-variable>xnode</get-variable>
</get-node-name>
```
---
### get-outer-text
Returns the outer text of some element (equivalent of javascript element.outerHTML)
##### Expected arguments:
node to return outer text of
##### Return value:
string of outer text of the node
###### Example
```html
<!-- assuming inner=<X>text</X>  , returns "<X>text</X>"-->
<get-outer-text><get-varialbe>inner</get-variable></get-outer-text>
```




---
### set-node-inner-to-text
sets the inside of a node {arg1} into a text {arg2}
##### Expected arguments:
1. node to change inner text of
2. new text to change to
##### Return value:
new text
###### Example
```html
<!-- assuming x=<X></X> it will make it <X><Y></Y></X>-->
<set-node-inner-to-text>
<get-element>x</get-element>
<string><Y></Y></string>
</set-node-inner-to-text>
```
---
### get-inner-text
returns the insides of evaluated node as a string
##### Expected arguments:
node to evaluate
##### Return value:
string of the inside
###### Example
```html
<!-- assuming inner=<X>text</X>  , returns "text"-->
<get-inner-text><get-varialbe>inner</get-variable></get-inner-text>
```
---
### set-node-to-text

sets a node {arg1} into a text {arg2}
##### Expected arguments:
1. node to change
2. new text to change to
##### Return value:
new text
###### Example
```html
<!-- assuming x=<X></X> it will make it <Y></Y>-->
<set-node-to-text>
<get-element>x</get-element>
<string><Y></Y></string>
</set-node-to-text>
```
---
### get-first-child
returns the first child of an node
##### Expected arguments:
1. node to return first child of
##### Return value:
The first born of the poor node
###### Example
```html
<!-- assuming mommy = <X><Y></Y><Z>/<Z></X> returns <Y></Y> -->
<get-first-child>
<get-variable>mommy</get-variable>
</get-first-child>
```
---
### get-nth-child
returns the nth child of an node
##### Expected arguments:
1. node to return first child of
2. number of child in it
##### Return value:
The nth child
###### Example
```html
<!-- assuming mommy = <X><Y></Y><Z>/<Z></X> returns <Z></Z> -->
<get-nth-child>
<get-variable>mommy</get-variable>
<number>1</number>
</get-nth-child>
```
---
### get-element-by-id
returns an node with given id
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
node with id={supplied id}
or null if no such node was found
###### Example
```html
<!-- get's a node with id="btnStart"-->
<get-element-by-id>btnStart</get-element-by-id>
```
---
### get-elements-by-selector
return a list of nodes appropriate to the used css selector
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
list of nodes appropriate to css selector used
###### Example
```html
<!--returns a list of all nodes with class="fancy"-->
<get-elements-by-selector>.fancy<get-element-by-selector>
```