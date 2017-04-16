**Welcome to the JS wiki!**

### Introduction
Lets start with the book from getify repository. [https://github.com/getify/You-Dont-Know-JS/blob/master/up%20%26%20going/ch1.md](https://github.com/getify/You-Dont-Know-JS/blob/master/up%20%26%20going/ch1.md).

1. JS is not a typed language as C. The variable doesn't have a type. Only the value that it points or holds has a type.
2.  It's typically asserted that JavaScript is interpreted, because your JavaScript source code is processed each time it's run. But that's not entirely accurate. The JavaScript engine actually compiles the program on the fly and then immediately runs the compiled code.

## Output

```javascript
a = 21;
b = a * 2;
console.log( b );
```
Another way of creating output that you can see is to run an `alert(..)` statement. For example:
```javascript
alert( b );
```

## Input

The most common way that happens is for the HTML page to show form elements (like text boxes) to a user that they can type into, and then using JS to read those values into your program's variables.

But there's an easier way to get input for simple learning and demonstration purposes such as what you'll be doing throughout this book. Use the prompt(..) function:

```javascript
age = prompt( "Please tell me your age:" );

console.log( age );
```

These different representations for values are called types in programming terminology. JavaScript has built-in types for each of these so called primitive values:

When you need to do math, you want a number.
When you need to print a value on the screen, you need a string (one or more characters, words, sentences).
When you need to make a decision in your program, you need a boolean (true or false).


## comments
```javascript
// This is a single-line comment

/* But this is
       a multiline
             comment.
                      */

```


### how to run the java script?
1. by using the simple html file
2. the command line version can do done using the development tool from the brower itself.
3. user plunker. [https://plnkr.co/](https://plnkr.co/)


Lets discuss these methods one by one

1. In any editor, create the following html tags and put your javascript code inside the <script> tag and save this file in .html format. Open this file from the brower and you will see the result.



```html
<!DOCTYPE html>
<html>

  <head>
    <link rel="stylesheet" href="style.css">
    <script alter"Hello krishna. Lets write a simple javascript"</script>
  </head>

  <body>
    <h1>Hello Plunker!</h1>
  </body>

</html>
```
