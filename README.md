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
