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