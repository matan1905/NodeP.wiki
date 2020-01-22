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