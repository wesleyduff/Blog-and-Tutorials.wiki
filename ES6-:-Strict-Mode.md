#Strict Mode
----
Strict mode was introduced in ECMAScript 5 to clean up the language. It is switched on by adding by putting the following line first in a file or in a function

```javascript
'use strict';
```

Strict mode introduces three kinds of breaking changes:  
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