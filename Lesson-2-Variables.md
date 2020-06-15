# O++ Variables
**O++ is a static type language.** The keyword **var** is used to declare a variable in O++. All variables do not have to be declared with an initial value(bottom of page). Once a variable is declared with a value of any type it **cannot** change its type. Attempt to do so will cause a type error.

```js
var hello = "Hello world";
var int = 123;
var real = 2.3;
var is = true;
var array = [1,2,3];
```

Variables in O++ can be redeclared under one condition. The condition is that the type **cannot** be changed! 
Here is an example
```js
// OK
var a = 10;
var a = 2;

// Error 
var b = 2.2;
var b = "hi";
```

In O++ variables do not need to be initialized to a value by default. It's always better to default a variable to a value in O++ however if not defaulted it will be of type **none** and it will be unusable until assigning a type.
```js
var a; // Of type none
a = 2; // a is now an int
```
```js
var b;
print(b); // Error var b cannot be evaluated!! b needs to be set to a value before use.
```