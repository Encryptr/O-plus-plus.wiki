# O++ Variables
**O++ is a static type language.** The keyword **var** is used to declare a variable in O++. All variables must be declared with an initial value. Once a variable is declared with a value of any type it **cannot** change its type. Attempt to do so will cause a type error.

```js
var hello = "Hello world";

var int = 123;
var real = 2.3;
var is = true;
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