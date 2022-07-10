# Importing
This is the first option you must use. It simply imports the source code into memory. You can use this option multiple times to import multiple sources together.
```
-i source1.bot -i source2.bot
```
# Exporting
Once the sources are imported, you can re-export them back into a single file. This may be useful for packaging libraries.
```
-i source1.bot -i source2.bot -e source3.bot
```
This is equivalent of concatenating the two files together.
# Compiling
This is ultimately the last option which compiles the sources imported to the target language.
```
-i source.bot -c out.*
```
***
NOTE: If you're using Bun make sure to add ``--`` before passing any other parameters!