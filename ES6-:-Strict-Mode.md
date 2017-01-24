#Strict Mode
----
Strict mode was introduced in ECMAScript 5 to clean up the language. It is switched on by adding by putting the following line first in a file or in a function

```javascript
'use strict';
```

###Breaking changes:  
+ with statement is forbidden. The "with" statement lets users add arbitrary objects to the chain of variable scopes, which slows down execution and makes it tricky to figure out what a variable refers to.
+ Deleting a variable is forbidden.
+ Functions can only be declared at the top level of a scope.
+ More keywords are reserved : 
  + implements
  + interface
  + let
  + package
  + private
  + protected
  + public
  + static
  + yield

###More Errors
+ Assigning to an undeclared variable causes a **ReferenceError**. 
  + In **non-strict mode** the variable becomes a global variable.
```javascript
'use strict';
mystring = "test";

//Uncaught ReferenceError: mystring is not defined
```
[codepen](http://codepen.io/anon/pen/mRMrVw)
+ Changing read-only properties cause a **TypeError**. In non-strict mode, it has no effects.
```javascript
'use strict';
var myString = "This is a  length of a string";
myString.length = 3;

//Uncaught TypeError: Cannot assign to read only property 'length' of string 'This is a  length of a string'
```
[codepen](http://codepen.io/anon/pen/WREGvy)

