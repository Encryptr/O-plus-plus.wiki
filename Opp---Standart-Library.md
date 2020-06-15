# O++ Stdlib
In O++ I have provided a standard library with useful functions. This library will be constantly updated with new features and changes and they can all be seen here. I will provide info and a example about each function below.

Here are all the functions
```js
func print(...)
func echo(...)
func input() 
func rand() 
func typeof(a)
func str_to_num(a)
func getc(a)
func len(a)
```

***

Print
A function that returns type **none** and takes in infinite parameters. After each parameter, it prints a newline.
```js
print("hello", "world");
```
Output: hello (newline) world

***

Echo
A function that returns type **none** and takes in infinite parameters. After each parameter a space is printed and at the end a newline.
```js
echo(1, "+", 2);
```
Output: 1 + 2

***

Input
A function that returns type **string** and takes in 0 parameters. This function expects a text in stdin.
```js
var a = input(); // User inputs 'hi'
a; // hi
```

***

Rand
A function that returns type **int** and takes in 0 parameters. This function works exactly as C/C++ rand function. Generates a random number that can be limited by using mod.
```js
var a = rand() % 11; //  0 < a < 10
```

***

Typeof 
A function that returns type **int** and takes in 1 parameter. This function is good for checking variable types. It can return 4 different numbers which are already declared as var.
```js
var a = 1;
print(typeof(a)); // INT
```
Output: INT (not a string but an integer)

***

str_to_num
A function that returns an **int** and takes in one parameter of type string. This function is used for converting a string containing a number to a number.
```ks
var a = "10";
print(str_to_num(a)); // INT: 10
```
Output: INT
