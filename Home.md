# Setup
1. Make sure you have [Lua](https://www.lua.org/download.html) or [Node.js](https://nodejs.org/) installed on your PC.
2. Grab the latest copy of BOT and extract the folder to your desired location.
3. Open a terminal to the folder you extracted and run the following commands:

Using Lua:
```
lua bin/bc-lua.lua -i src/target/lua/include/headers.bot -i src/target/lua/include/system.bot -i examples/hello.bot -c hello.lua
lua hello.lua
```

Using Node:
```
node bin/bc-js.js -i src/target/js/include/headers.bot -i src/target/js/include/system.bot -i examples/hello.bot -c hello.js
node hello.js
```
If you see ``Hello World!`` printed, congratulations! You have successfully compiled and ran a BOT program on your computer.

Click [here](https://github.com/ShoesForClues/BOT/wiki/Command-Line-Options) to learn more about command line options.
# Code Structure
The core idea is to represent code as a data structure. It is essentially a homogeneous AST in plain text! This makes it incredibly easy for computers to read.
## Blocks
Every line defines a block and like Python you use indentations to nest them (strictly tabs, no spaces). Blocks can hold arbitrary values as either numbers or string literals but some blocks only allow specific values depending on their purpose.

Example:
```asm
SET
	VAR "Foo"
	NUM 420
```
In this example the variable "Foo" is being assigned the number 420. Simple, right?

The VAR block is tagged as "Foo" but as mentioned before you can also use numbers instead of strings.

``VAR "Foo"`` is the same as doing: ``VAR 70 111 111`` where **70 111 111** are the ASCII values for "Foo".
## Annotation
You can annotate by adding comments at the end of a line.
```asm
SET
	VAR "Bar" ;This is a comment
	NUM 69
```
Keep in mind you can only have comments on a valid block and not on empty lines.
# Tutorials
Now that you understand how BOT is structured, it's time to read the [tutorials]().