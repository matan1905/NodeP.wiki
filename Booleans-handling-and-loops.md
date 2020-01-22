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
