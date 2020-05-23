# O++ Functions
In O++ to declare a function use the keyword func. Here is an example function that adds two numbers.

```
func add(a, b) {
   print (a + b); # Print is a build in O++ print function
} 
```
O++ also supports returning values from functions for example
```
func minus(a,b) {
   return a-b;
}
```
This allows for a function call to be treated as a value.
```
var result = minus(10,5); # result is now 5
``` 