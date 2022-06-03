# Setup
1. First make sure you have Lua 5.1 or above installed on your PC. I would recommend installing [LuaJIT](https://luajit.org/install.html) if possible.
2. Next grab the latest copy of BOT from [releases](https://github.com/ShoesForClues/BOT/releases). Extract the folder to your desired location.
3. If all goes well, open a terminal to the folder you extracted and run the following commands:
```
> lua bin/bc.lua -i src/include/system.bot -i examples/hello.bot -c hello.lua
> lua hello.lua
```
If you see ``Hello World!`` printed, congratulations! You successfully compiled and ran BOT on your computer!

Click [here](https://github.com/ShoesForClues/BOT/wiki/Command-Line-Options) to learn more about command line options.
# Code Structure
## Blocks
The entire source code is a tree structure made of blocks and like Python you use indentations for nesting. (Strictly tabs, no spaces!)

Every line defines a block. Blocks can hold arbitrary values as either numbers or string literals. But some blocks only allow specific values depending on their purpose.

Example:
```
SET
	VAR "Foo"
	NUM 420
```
In this example the variable "Foo" is being assigned the number 420. Simple, right?

The block VAR is assigned the string value "Foo" but like mentioned before you can also use numbers instead of strings. Meaning ``VAR "Foo"`` is the same as doing ``VAR 70 111 111``, where 70, 111, 111 are the ASCII values for "Foo".

There are currently 19 types of blocks:
- [NULL]() (Unused)
- [NUM]()
- [ARR]()
- [FUN]()
- [GBL]()
- [VAR]()
- [ARG]()
- [SUB]()
- [SET]()
- [RES]()
- [LEN]()
- [TYPE]()
- [CALL]()
- [RET]()
- [LOOP]()
- [BRK]()
- [CMP]()
- [ARIT]()
- [INL]()
## Annotation
Annotating is very straight forward. Just use the ``;`` prefix at the end of line.
```
SET
	VAR "Bar" ;This is a comment
	NUM 69
```
Keep in mind there are a few limitations: You cannot put a comment on empty lines and you cannot have quotes in a comment.