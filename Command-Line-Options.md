# Importing
This is the first option you must use. It simply imports the source code into memory. You can use this option multiple times to import multiple sources together.
Example:
```
> lua bc.lua -i source1.bot -i source2.bot
```
# Exporting
Once you have the sources imported, you can re-export them back into a single file. This may be useful for packaging libraries.
Example:
```
> lua bc.lua -i source1.bot -i source2.bot -e source3.bot
```
This is equivalent of concatenating the two files together.
# Compiling
This is ultimately the last option which compiles the sources you've imported to the target language.
```
lua bc.lua -i source.bot -c out.lua
```