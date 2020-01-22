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