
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

