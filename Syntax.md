# Syntax
The basic syntax is `(functionname p1 p2)` etc, etc.
Since only one word functions without special chars like "." and "_", "+", "-" etc. are not supported, basic functions console.log, variable creation, math operations, function creation, concatenation were converted into easy-to-use functions that can be used.
Comment syntax is 
```js
// Comment
```
but must be on a new line to work
Multiple lines of code can be on one line, and for function definition it must be code as a string all in one line. Note that functions currently do not support parameters. `eval(codeAsString);` does still run pure JS and does not support the syntax, but does support the easy to use converted functions as well as any JS.