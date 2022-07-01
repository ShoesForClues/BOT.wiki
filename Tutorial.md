# Code Structure
In BOT code is represented as a data structure. It is essentially a homogeneous AST in plain text! This makes it incredibly easy for computers to read.
## Blocks
Every line defines a block and like Python you use indentations to nest them (strictly tabs, no spaces). Blocks can hold arbitrary values as either numbers or strings but some blocks only allow specific values depending on their purpose.

In this example the variable "Foo" is being assigned the number 420.
```asm
SET
	VAR "Foo"
	NUM 420
```
The ``VAR`` block is tagged as "Foo" but as mentioned before you can also use numbers instead of strings.

``VAR "Foo"`` is the same as doing: ``VAR 70 111 111`` where **70 111 111** are the ASCII values for "Foo".
## Block Types
- ~~NULL~~ (Deprecated)
- NUM
- ARR
- FUN
- GBL
- VAR
- ARG
- SUB
- SET
- RES
- LEN
- TYPE
- CALL
- RET
- LOOP
- BRK
- CMP
- ARIT
- INL
- BODY
## Annotation
You can annotate by adding comments at the end of a line.
```asm
SET
	VAR "Bar" ;This is a comment
	NUM 69
```
Keep in mind you can only have comments on a valid block and not on empty lines.
# Data Types
There are only 3 data types: ``NUM``, ``ARR`` and ``FUN``
- ``NUM`` is a number type.
- ``ARR`` is an array type.
- ``FUN`` is a function type.

Although this may seem too little to work with, it is all you need to make working program!

Need booleans? Just use 1 and 0. Need strings? Use arrays.
## Numbers
By default numbers are double precision. But this may vary depending on the language it compiles to.

Depending on its usage, you can have multiple values on a single number block like so:
```asm
ARR
	NUM 1 2 3 4 ;Fills the array with 4 values
```
## Arrays
Arrays are the most versatile data type. It can store mixed data types which also allows them to be used as structures.
```asm
ARR
	NUM 69
	ARR "Nice"
	FUN ;Empty function
```
To resize an array you use the ``RES`` block

# Variables
There are 3 types of variables: ``GBL``, ``VAR`` and ``ARG``
- ``GBL`` are global variables that can be accessed anywhere.
- ``VAR`` are local variables that can only be accessed within a function.
- ``ARG`` are function arguments that are passed-by-reference from other variables.

Variables in BOT are implicitly created with the default value of 0 the moment they are referenced. And unlike other common languages, functions have no return values. Instead you reassign the values back to the arguments.

```asm
SET
	GBL "Foo"
	FUN 1 ;Create global function 'Foo' that takes 1 argument
		SET
			ARG 0
			ARR "Bar" ;Assign string 'Bar' to the first argument
CALL
	GBL "Foo"
	VAR "Result" ;Result is given the string 'Bar'
CALL
	GBL "SYSTEM.PRINT"
	VAR "Result" ;Should print 'Bar'
```