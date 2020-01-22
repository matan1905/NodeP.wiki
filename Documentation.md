# Documentation
Use ctrl+f in windows or cmd+f in mac to find a node name for now, breaking it apart into sections coming soon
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
### name
Returns trimmed and formatted string made out of it's childs
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
Trimmed formatted string made out of it's child
###### Example
```html
<!-- returns"this sentence is false" -->
<name>this sentence is <boolean>no</boolean></name>
```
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
### define-attribute
Defines an attribute with name {arg1} and an execution {arg2}.
the execution {arg2} will be executed whenever that attribute is present in a node (execution before node execution)
##### Expected arguments:
1. definition name
2. Something to execute when that name is in a node
##### Return value:
The defined name
###### Example
```html
<!-- calling <print hello-worlder>...</print> will print "hello world" before the ... -->
<define-attribute>
	<name>hello-worlder</name>
	<print>hello world</print>
</define-attribute>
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
### generate-unique-name
generates random string of length 7 with optional prefix
##### Expected arguments:
(optional) prefix
##### Return value:
Random string
###### Example
```html
<!--returns possibly r_apz42k3 -->
<generate-unique-name>r_</generate-unique-name>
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
### make-string-from-children
formats a string from all of {arg1} children (after evaluating it)
##### Expected arguments:
1. any element
##### Return value:
The formatted string
###### Example
```html
<!-- returns all of daddy's children as a string -->
<make-string-from-children><get-variable>daddy</get-variable></make-string-from-children>
```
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
</unwind-scope>```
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
### get-attribute-definition

returns the attribute definition of name
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
attribute definition
###### Example
```html
<!-- returns the attribute definition of debug-->
<get-attribute-definition>debug</get-attribute-definition>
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
### assert
Expects true otherwise throw an error
##### Expected arguments:
1. Node to evaluate
##### Return value:
true or no returning from here
###### Example
```html
<!-- throws an error, if instead it was true inside the boolean it would return true -->
<assert>
<boolean>false</boolean>
</assert>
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
### remove-attribute
removes an attribute from a node
##### Expected arguments:
1. node to remove attribute of
2. attribute to remove
##### Return value:
undefined
###### Example
```html
<!-- assuming sizedBox = <Box size=2></Box> it will now be <Box></Box> -->
<remove-attribute>
<get-variable>sizedBox</get-variable>
<name>size</name>
</remove-attribute>
```
---
### get-attribute
gets an attribute value of a node
##### Expected arguments:
1. node to get attribute of
2. attribute to get value of
##### Return value:
value of the attribute
###### Example
```html
<!-- assuming sizedBox = <Box size=2></Box> it will return 2-->
<get-attribute>
<get-variable>sizedBox</get-variable>
<name>size</name>
</get-attribute>
```
---
### get-all-attribute
returns a dictionary of attributes of a node
##### Expected arguments:
1. node to get attributes of
##### Return value:
dictionary of attributes
###### Example
```html
<!-- assuming sizedBox = <box height=1 width=2></box> return {height:1,width:2}-->
<get-all-attribute>
<get-variable>sizedBox</get-variable>
</get-all-attribute>

```
---
### set-attribute
sets an attribute of a node
##### Expected arguments:
1. node to set attribute of
2. attribute name to set
3. value of attribute
##### Return value:
undefined
###### Example
```html
<!-- if sizedBox was <box></box> it is now <box size=10></box -->
<set-attribute>
<get-variable>sizedBox</get-variable>
<name>size</name>
<number>10</number>
</set-attribute>
```
---
### weak-equal
performs javascript's '==' on all of it's nodes
##### Expected arguments:
Any amount of children
##### Return value:
true or false
###### Example
```html
<!-- 1=='1' returns true -->
<weak-equal>
<number>1</number>
<string>1</string>
<weak-equal>
```
---
### strong-equal
performs javascript's '===' on all of it's nodes
##### Expected arguments:
Any amount of children
##### Return value:
true or false
###### Example
```html
<!-- 1==='1' returns false -->
<strong-equal>
<number>1</number>
<string>1</string>
<strong-equal>
```
---
### if
checks whether something is true or false and evaluates {arg2} and {arg3} accordingly
##### Expected arguments:
1. expression node to check 
2. what to execute if {arg1} returns true
3. (optional)what to execute if {arg1} returns false
##### Return value:
{arg2} or {arg3} evaluation result
or null if {arg1} is false and there was no {arg3}
###### Example
```html
<!-- Prints out "executed" -->
<print>
	<if>
		<boolean>false<boolean>
		<string>not executed</string>
		<string>executed</string>
	</if>
</print>
```
---
### number
returns a number made out of it's children's string
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
number
###### Example
```html
<!-- returns 3 -->
<number>3</number>
```
---
### add
adds any amount of numbers
##### Expected arguments:
Any amount of child number nodes (or reference to them)
##### Return value:
sum of children
###### Example
```html
<!-- returns 5 -->
<add><number>3</number><number>2</number></add>
```
---
### modulo
returns the modulo of two numbers
##### Expected arguments:
1. number 
2. number (mod base)
##### Return value:
the mod of {arg1} % {arg2}
###### Example
```html
<!-- returns 1 -->
<modulo><number>3</number><number>2</number></modulo>
```
---
### multiply
multiply any amount of numbers
##### Expected arguments:
Any amount of child number nodes (or reference to them)
##### Return value:
multiplication  of all children
###### Example
```html
<!-- returns 6 -->
<multiply><number>3</number><number>2</number></multiply>
```
---
### subtract
subtracts two numbers
##### Expected arguments:
1.  number subtracted from
2.  number subtracting
##### Return value:
{arg1} - {arg2}
###### Example
```html
<!-- returns -1 -->
<subtract><number>3</number><number>2</number></subtract>
```
---
### divide
divides two numbers
##### Expected arguments:
1.  number divided from (numerator)
2.  number dividing (denominator)
##### Return value:
{arg1} / {arg2}
###### Example
```html
<!-- returns 1.5 -->
<divide><number>3</number><number>2</number></divide>
```
---
### absolute-value
returns the absolute value of a variable
##### Expected arguments:
1. number to return absolute value of
##### Return value:
|{arg1}|
###### Example
```html
<!-- returns 1 -->
<absolute-value>-1</absolute-value>
```
---
### and
boolean 'and' expression, will stop evaluating once one of the expressions given is false
##### Expected arguments:
any number of boolean expressions
##### Return value:
true if all children are true 
false if at least one is false
###### Example
```html
<!-- returns false-->
<and>
<boolean>true</boolean>
<boolean>false</boolean>
</and>
```
---
### or
boolean 'or' expression, will stop evaluating once one of the expressions given is true
##### Expected arguments:
any number of boolean expressions
##### Return value:
false if all children are false 
true if at least one is true
###### Example
```html
<!-- returns true -->
<or>
<boolean>true</boolean>
<boolean>false</boolean>
</or>
```
---
### not
returns the opposite expression of a given boolean
##### Expected arguments:
1. boolean expression
##### Return value:
true or false
###### Example
```html
<!-- returns true -->
<not><boolean>no</boolean></not>
```
---
### greater-than
returns whether a number is greater than another
##### Expected arguments:
1. number
2. number
##### Return value:
whether {arg1}>{arg2}
###### Example
```html
<!-- return false -->
<greater-than>
<number>5</number>
<number>5</number>
</greater-than>
```
---
### greater-or-equal-to

returns whether a number is greater than or equal to another number
##### Expected arguments:
1. number
2. number
##### Return value:
whether {arg1}>={arg2}
###### Example
```html
<!-- return true -->
<greater-or-equal-to>
<number>5</number>
<number>5</number>
</greater-or-equal-to>
```
---
### smaller-than
returns whether a number is smaller than another
##### Expected arguments:
1. number
2. number
##### Return value:
whether {arg1}<{arg2}
###### Example
```html
<!-- return false -->
<smaller-than>
<number>5</number>
<number>5</number>
</smaller-than>
```
---
### smaller-or-equal-to

returns whether a number is smaller than or equal to another number
##### Expected arguments:
1. number
2. number
##### Return value:
whether {arg1}<={arg2}
###### Example
```html
<!-- return true -->
<smaller-or-equal-to>
<number>5</number>
<number>5</number>
</smaller-or-equal-to>
```
---
### boolean
returns the boolean value of a string
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
true or false
###### Example
```html
<!-- returns false -->
 <boolean>no</boolean>
```
---
### string
returns a string representation of what's inside
***note:*** that includes any whitespaces between nodes
##### Expected arguments:
Any combination of children and text nodes
##### Return value:
string of it's inside
###### Example
```html
<!-- returns "this sentence is <boolean>no</boolean> -->
<string>this sentence is <boolean>no</boolean></string>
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
### get-reference
returns the {arg2}'s reference of {arg1} 
##### Expected arguments:
1. array or dictionary or any object
2. wanted reference in it
##### Return value:
{arg1} [ {arg2} ]
###### Example
```html
<!-- assuming someArray=[1,2,3] returns 2 -->
<get-reference>
<get-variable>someArray</get-variable>
<number>1</number>
</get-reference>
```
---
### set-reference
sets the {arg2}'s reference of {arg1} to {arg3}
##### Expected arguments:
1. array or dictionary or any object
2. wanted reference in it
3. value to set it
##### Return value:
{arg3}
###### Example
```html
<!-- assuming someArray=[1,2,3] it is now [1,5,3] -->
<set-reference>
<get-variable>someArray</get-variable>
<number>1</number>
<number>5</number>
</set-reference>
```
---
### make-array
returns an empty array, if given a name in children, set a variable with that name as empty array
##### Expected arguments:
(optional) Any combination of children and text nodes
##### Return value:
empty array: [ ]
###### Example
```html
<!-- newarray=[] -->
<make-array>newarray</make-array>
```
---
### make-dictionary

returns an empty dictionary, if given a name in children, set a variable with that name as empty dictionary
##### Expected arguments:
(optional) Any combination of children and text nodes
##### Return value:
empty dictionary: { }
###### Example
```html
<!-- newdict={ } -->
<make-dictionary>newdict</make-dictionary>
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
---
### push-to-array
adds a new item in an array 
##### Expected arguments:
1. array to push to
2. any value to push
##### Return value:
array pushed to
###### Example
```html
<!-- returns an array: [1] -->
<push-to-array>
<make-array></make-array>
<number></number>
</push-to-array>
```
---
### pop-array
remove last item from array and return it
##### Expected arguments:
1. array to pop
##### Return value:
value popped
###### Example
```html
<!-- assuming arr=[1,2,3], it is now [1,2] and 3 is returned -->
<pop-array>
<get-variable>arr</get-variable>
</pop-array>
```
---
### string-trim
trims a string's white-spaces from both sides
##### Expected arguments:
1. string to trim
##### Return value:
trimmed string
###### Example
```html
<!-- returns "hi" -->
<string-trim>     hi
    </string-trim>
```
---
### to-upper-case
convert all characters in a string to upper case
##### Expected arguments:
1. string
##### Return value:
upper-cased string
###### Example
```html
<!-- returns "REALLY?" -->
<to-upper-case>really?</to-upper-case>
```
---
### to-lower-case

convert all characters in a string to lower case
##### Expected arguments:
1. string
##### Return value:
lower-cased string
###### Example
```html
<!-- returns "really?" -->
<to-lower-case>REALLY?</to-lower-case>
```
---
### string-index-of
returns first index of a string {arg2} inside {arg1}
##### Expected arguments:
1. string to search in
2. searched string
##### Return value:
index number
###### Example
```html
<!-- returns 2 -->
<string-index-of>
<string>1234</string>
<string>3</string>
</string-index-of>
```
---
### string-replace
replaces all occurrences of string {arg1} in string {arg0} with string {arg2}
##### Expected arguments:
1. searched string
2. string to replace / regular expression
3. the replacing string
##### Return value:
replaced string
###### Example
```html
<!-- returns "heyy you"-->
<string-replace>
<string>hi you</string>
<string>hi</string>
<string>heyy</string>
</string-replace>
```
---
### regular-expression
returns a regular expression object
***note:*** if you want to change flags (such as global), you can do that using set-reference node
##### Expected arguments:
1. regular expression
##### Return value:
regular expression object
###### Example
```html
<!-- returns /[0-9]/ -->
<regular-expresion>[0-9]</regular-expresion>
```
---
### string-split
splits a string into array of strings by a separator
##### Expected arguments:
1. string to split
2. separator
##### Return value:
The formatted string printed
###### Example
```html
<!-- returns an array ["a","b","c"]-->
<string-split>
<string>a,b,c</string>
<string>,</string>
</string-split>
```
---
### slice
slices a string (also known as sub string)
##### Expected arguments:
1. string to slice
2. starting index
3. (optional) ending index
##### Return value:
sliced string
###### Example
```html
<!-- returns 'b' -->
<slice>
<string>abcd</string>
<number>1</number>
<number>2</number>
</slice>
```
---
### while
while {arg1} is true, evaluate {arg2}
##### Expected arguments:
1. boolean expression
2. node to evaluate
##### Return value:
null
###### Example
```html
<!-- Prints out "hi" forever -->
<while>
	<boolean>true<boolean>
	<print>hi</print>
</while>
```
---
### for-in
loop over keys in a dictionary
##### Expected arguments:
1. key variable name to bind
2. dictionary to loop over
3. node to execute everytime
##### Return value:
null
###### Example
```html
<!-- Prints out "a" and "b" -->
<for-in>
	<name>key</name>
	<object-from-json>{"a":1,"b":2}</object-from-json>
	<print><get-variable>key</get-variable></print>
</for-in>
```
---
### for-of

loop over items in an array
##### Expected arguments:
1. item variable name to bind
2. array to loop over
3. node to execute everytime
##### Return value:
null
###### Example
```html
<!-- assuming arr=[1,2,3], this will print 1, 2 and 3 -->
<for-of>
	<name>key</name>
	<get-variable>arr</get-variable>
	<print><get-variable>key</get-variable></print>
</for-of>
```
---
### add-event-listener
adds an event listener to a node
***note:*** once the event is dispatched, {arg3} will be added the attribute "event-id" with the appropriate event id, which can be used together with "get-event"
##### Expected arguments:
1.node to add event listener to
2. name of event to listen to
3. node to be executed once dispatched
##### Return value:
null
###### Example
```html
<!-- executes "on-eval-click" once the element with id "eval" is clicked -->
<add-event-listener>
    <get-element-by-id>eval</get-element-by-id>
	<name>click</name>
	<on-eval-click></on-eval-click>
</add-event-listener>
```
---
### get-event
gets an event from the event store
##### Expected arguments:
1. event id
##### Return value:
event object
###### Example
```html
<!-- if the variable event id contains a valid event id, returns the event -->
<get-event><get-variable>event id</get-variable></get-event>
```
---
### make-event
makes a custom event
##### Expected arguments:
1. custom event name
2. (optional) custom event details
##### Return value:
event object used in dispatch-event
###### Example
```html
<!-- creates a finishedDocs event with NodeP as extra details-->
<make-event>
	<name>finishedDocs</name>
	<boolean>NodeP</boolean>
</make-event>
```
---
### dispatch-event
dispatches an event in a node
##### Expected arguments:
1. element to dispatch in
2. event to dispatch
##### Return value:
boolean of success
###### Example
```html
<!-- dispatch any event listeners for 'finishedDocs' inside 'serotonin' element-->
<dispatch-event>
<get-variable>serotonin</get-variable>
<make-event>
	<name>finishedDocs</name>
	<boolean>NodeP</boolean>
</make-event>
</dispatch-event>
```