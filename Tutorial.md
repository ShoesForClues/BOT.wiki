# Code Structure
The core idea of BOT is to represent code as a data structure. It is essentially a homogeneous AST in plain text! This makes it incredibly easy for computers to read.
## Blocks
Every line defines a block and like Python you use indentations to nest them (strictly tabs, no spaces). Blocks can hold arbitrary values as either numbers or string literals but some blocks only allow specific values depending on their purpose.

Example:
```asm
SET
	VAR "Foo"
	NUM 420
```
In this example the variable "Foo" is being assigned the number 420.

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
# Data Types
There are only 3 data types: ``NUM``, ``ARR`` and ``FUN``
- ``NUM`` is a number type.
- ``ARR`` is an array type.
- ``FUN`` is a function type.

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