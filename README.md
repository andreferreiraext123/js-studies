# Javascript studies

## How do engine works?
https://www.freecodecamp.org/news/javascript-engine-and-runtime-explained

It just work as any average compiler or interpretor, its just a program that translate human javascript code into machine-readable instructions that the computers hardware can execute.
When you write a javascript code and try to run it in a js engine this doens't interact directly to your computer, instead it first go to the engine and after its transleted to binary code.

## What can in-broswer Javascript do?
1. Add new HTML to the page, change the existing content, modify styles.
2. React to the user actions, run on mouse clicks, pointer movements, key presses.
3. Send requests over the network to remote servers, download and upload files.
4. Get and set cookies, ask questions to the visitor, show messages.
5. Remember the data on the client-side.

## What makes Javascript unique?
1. Full integration with HTML/CSS
2. Simple things are done simply
3. Supported by all major browsers and enabled by default

## Specification
The ECMA-262 specification contains the most in-depth, detailed and formalized information about JAVASCRITP.
https://www.ecma-international.org/publications/standards/Ecma-262.ht

## Code Editors
A code editor is the place where programmers spend most of their time.

## Developer Console
Code is prone to erros, and a good place to do troubleshooting is console. To see erros and get a lot of other useful information about scripts, 'developer tools' have been embedded in browsers.
Developer tools, allow us to see errors, run commands, examine variables...

---

## Javascript fundamentlas
Lets learn the script building fundamentals.

For server-side environments like node.js, you can execute the script with a command like "node my.js" (How to execute in the server-side)

## The "script" tag
Javascript programs can be inserted almost anywhere into an HTML document using the <script> tag.
The <script> tag, contains javascript code which is automatically executed when the browser processes the tag.

## Language attribute: '<script> language=...>'
This attribute was meant to show the language of the script, this attribute no longer makes sense because *js* is the default language.

## External Scripts
if we have a lot of javascript code, we can put it into a separate file.
Script files are attached to HTML with the *src* attribute
```javascript
<script src="/path/to/script.js"></script>
```
to attach several scripts, use multiple tags:
```javascript
<scricpt> src="/js/scricpt1.js"</script>
<scricpt> src="/js/scricpt2.js"</script>
```

*Note*: As a rule, the simplest scripts are put into HTML, more complex ones resides in separate files. The benefit of a separate browser will download it and storage its in cache.


## Statements
*A computer program is a list of 'instructions' to be executed by a computer, these instructions are called statements*

*Semicolons separate javascript statement*

```javascript
let a, b, c; //Declare 3 variables
a = 5; // Assign 5 to a
b = 4; // Assign 4 to b
c = 10; // Assign 10 to c
```
Each statement should be separated by semicolons.

*A semicolon may be omitted in most cases when a line break exists...*
```javascript
alert('Hello') // When there's a line break its like a semicolon, this is called automatic semicolon insertion
alert('World')
```

## Comments
As time goes on, programs become more complex and it becomes necessary to add comments which describe what the code does and why.
*Comments are used to discribe a functions, statement or any line of code*

One-line comments start with two forward slash characters
```javascript
// Thus line is commented
```
Multiple comments start with a forward slash and an asterisk 
```javascript
/*
these
lines
are
commented
*/
```

*Quite soon we’re going to learn functions (a way to group commands), so let’s note in advance that "use strict" can be put at the beginning of a function. Doing that enables strict mode in that function only. But usually people use it for the whole script.*

![alt text](assets/strict.png)

```txt
Strict Mode ("modo estrito") é um modo especial do JavaScript que torna a linguagem mais rigorosa, ajudando a:
Evitar erros comuns
Impedir comportamentos perigosos
Escrever código mais previsível e seguro
Ele não adiciona novas funcionalidades, mas muda a forma como o JavaScript se comporta.
```

## Constants
When you want to store a value that you know u will not change, you can declare it as a *const* instead *let*
const are variables that is 
```javascript
const myBirthday = '10.01.1920'
```
Variables declared using const are called *“constants”*. They cannot be reassigned. An attempt to do so would cause an error:

### Summary about variables
*let* is a modern declaration
*var* is an old-school variable declaration. Normally we don't use it at all
*const* is like let, but the value of the variable can't be changed.

## Interaction: alert, prompt, confirm
Some functions to interact with the user via browser

### Alert
*alert*: This one show an alert in the browser ands waits for the user press 'ok'.
```javascript
alert("Hello");
```
This mini-window is called a *modol window*. The word modol means that the user can't interact with the rest of the site until they press ok. 

### Prompt
```javascript
result = prompt(title, [default]); // title: the text show the visitor, default: an optional second parameter, the initial value for the input field
```
*Note*: The square brackets around default in the syntax above denote that parameter is optional, not required.

```javascript
let age = prompt("How old are you?", 20); //prompt is the input, 20 is the default value, the value is stored in the variable 'age'
alert(`You are ${age} years old`); //

```
if the user press on 'cancel' it will print 'null' as the 'age' variable value


### Confirm
The function *confirm* shows a modol window with a question and two buttons: *Ok* and *Cancel*.
The result is true if ok is pressed or false otherwise.

```javascript
let isBoss = confirm("Are the boss?");
alert(isBoss); // true if ok is pressed
```

## Type Conversions
![alt text](assets/typeConversions.png)
Most of the time, operators and functions automatically convert the values given to them to the right type.

For example, alert automatically converts any value to a string to show it. Mathematical operations convert values to numbers.
*There are cases that we need explicity convert a value to the expected type*

*String Conversion*: String conversion happens when we need to convert a value type to become a string
```javascript
let value = true; // The value is a boolean
alert(typeof value); // Output Boolean

value = String(value); // Will convert it to a string value
alert(typeof value); // String
```
*Numeric conversion*: Numeric conversion in mathematical functions and expressions happens automatically.

```javascript
alert("6" / "2"); // The results will automatically converted to a number type
```
We can use the *Number(value)* function to explicity convert the value to a number
```javascript
let numberString = "123";
alert(typeof numberString); // String

let numberNum = Number(numberString);
alert(typeof numberNum); // Number
```

## Comparisons
There are many operators in math and they are all translated to Javascript.
In js they are written like:

Greater/less than: 
```javascript
a > b // Theres a comparison here, a is greater than b
a < b // a is less than b
```
Greater/less than or equals: 
```javascript
a >= b // a is greater and/or equals than b
a <= b // a is less and/or equals than b
```
When there's double equals its not an assigmnent, means the equality test, while a single one a = b means an assignment.
```javascript
a == b // a is equals the b
a = b // assigning a new value to the variable called *a* with the value in the variable *b*
```
Not equals: In maths the notation is ≠, but in JavaScript it’s written as a != b.
```javascript
a != b // a is different than b
```

*Note*: All comparison operators return a boolean value as the result of the comparison
*Boolean is the result*
*true*: means correct, true, 1
*false*: means incorrect, false, 0

*A strict equality operator === checks the equality without type conversion.*
```javascript
let a = 1;
let b = '1';

let result = a == b; // true
result = a === b; // false (it checks if is the same without type conversion)
alert( 0 === false ); // false, because the types are different
alert( null === undefined ); // false

```
![alt text](assets/comparisons.png)
---

## Conditionals branchs 'if' '?'
Many times we need to perform different actions based on differrent conditions.
To do that we can use the statement **if** thats can be called **question mark operator** 

The **if** statement
The if(...) statement evaluates a condition in parentheses and, if the result is true, executes a block of code.
```javascript
let year = prompt('In which year was ECMAScript-2015 specification published?', '');
if (year == 2015) alert( 'You are right!' );
```
if you want to execute more than one statement, we have to wrap our code block inside curl braces:
```javascript
if (year == 2025){
    alert("Thats the same year");
    alertO("The same date");
} // Above is a block of code inside curl braces
```
We recommend wrapping your code block with curly braces {} every time you use an if statement, even if there is only one statement to execute. Doing so improves readability.

### The **else** clause
The **if** statement may contain an optional **else** block. It executes when the conditional is falsy.
```javascript
let year = prompt("In which year was the ECMAScript-2015 specification published?", "");

if (year == 2015) {
    alert("Your guess is right");
} else {
    alert("You are wrong"); // Any value except 2015
}
```
### Several conditions: **else if**
Sometimes, we'd like to test several conditions at the same time the **else if** clause lets us do that.
```javascript
let year = prompt('In which year was the ECMAScript-2015 specification published?', '');
if (year < 2015) {
    alert('too early');
} else if (year > 2015) {
    alert('too late');
} else {
    alert('Exactly');
}
```

### Conditional operator **?**
Sometimes, we need to assign a variable depending on a condition.

```javascript
let accessAllowed;
let age = prompt('How old are you?', '');

if (age >= 18) {
    accessAllowed = true;
} else if (age < 18) {
    accessAllowed = false;
}

alert(accessAllowed);
```
