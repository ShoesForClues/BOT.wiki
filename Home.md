# Setup
1. Make sure you have either [Lua](https://www.lua.org/download.html), [Node.js](https://nodejs.org/) or [Bun](https://bun.sh/) installed on your PC.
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

Using Bun:
```
bun bin/bc-js.js -- -i src/target/js/include/headers.bot -i src/target/js/include/system.bot -i examples/hello.bot -c hello.js
bun hello.js
```
If you see ``Hello World!`` printed, congratulations! You have successfully compiled and ran a BOT program on your computer.

Click [here](https://github.com/ShoesForClues/BOT/wiki/Command-Line-Options) to learn more about command line options.
***
Now that you have BOT working on your computer, it's time to read the [tutorials](https://github.com/ShoesForClues/BOT/wiki/Tutorial).