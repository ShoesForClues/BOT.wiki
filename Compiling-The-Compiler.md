# Compiling to Lua
BOT is a self-hosted language which means it can compile itself.

To do this simply run ``make`` within the source directory.

This will automatically compile the source to an executable Lua script: ``bc-lua.lua``.
# Compiling to JavaScript
If you wish to target a different language like JavaScript you can instead run the make command like so:
```
make PLATFORM=js TARGET=js
```
This will compile the source to JavaScript which you can run via Node.
# Cross Compiling
You can also generate a compiler which compiles to a different language than the one it uses.

For example running: ``make PLATFORM=lua TARGET=js`` will create a Lua script which can compile BOT to JavaScript.

And doing vice versa: ``make PLATFORM=js TARGET=lua`` will create a JavaScript which can compile BOT to Lua.