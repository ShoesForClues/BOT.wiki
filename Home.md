# Setup
1. First make sure you have Lua 5.1+ or Node.js installed on your PC.
2. Next grab the latest copy of BOT and extract the folder to your desired location.
3. If all goes well, open a terminal to the folder you extracted and run the following commands:

Using Lua:
```
lua bin/bc-lua.lua -i src/target/lua/include/system.bot -i examples/hello.bot -c hello.lua
lua hello.lua
```

Using Node:
```
node bin/bc-js.js -i src/target/js/include/system.bot -i examples/hello.bot -c hello.js
node hello.js
```
If you see ``Hello World!`` printed, congratulations! You have successfully compiled and ran BOT on your computer!

Click [here](https://github.com/ShoesForClues/BOT/wiki/Command-Line-Options) to learn more about command line options.
# Code Structure
## Blocks
The core idea is to represent code as a data structure. BOT is essentially the AST in plain text! This makes it incredibly easy for computers to read.

Every line defines a block and like Python you use indentations for nesting. (Strictly tabs, no spaces!). Blocks can hold arbitrary values as either numbers or string literals. But some blocks only allow specific values depending on their purpose.

Example:
```
SET
	VAR "Foo"
	NUM 420
```
In this example the variable "Foo" is being assigned the number 420. Simple, right?

The block VAR is tagged as "Foo" but like mentioned before you can also use numbers instead of strings.

``VAR "Foo"`` is the same as doing: ``VAR 70 111 111`` where 70, 111, 111 are the ASCII values for "Foo".
## Annotation
Annotating is very straight forward. Just use the prefix ``;`` at the end of the line.
```
SET
	VAR "Bar" ;This is a comment
	NUM 69
```
Keep in mind there are a few limitations: You cannot put a comment on empty lines and you cannot have quotes in a comment.
# Tutorials
Now that you understand how BOT is structured, it's time to read the [tutorials]().