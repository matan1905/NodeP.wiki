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


