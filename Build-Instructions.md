# PUC-Lua LuaConsole
#### TL;DR obtain and make lua and use files for LuaConsole
0. Obtain and build Lua [PUC-Lua](https://www.lua.org/ftp/)
1. `git clone https://github.com/tilkinsc/LuaConsole.git/`
2. Copy all needed headers from lua to include: `include/lua51` `include/lua52` `include/lua53`
3. Edit your system's build script. Ensure:
* `debug` is set to 0 or 1
* `luaverdef` points to your lua version: `-DLUA_51` `-DLUA_52` `-DLUA_53`
* `luaver` points to your lua library: `-llua51` `-llua52` `-llua53`
* `luainc` points to the lua external includes directory, if any
4. Copy the binaries in bin/Debug or bin/Release to somewhere in path. The res folder provides a test example

# LuaJIT LuaConsole
#### TL;DR obtain and make luajit and use files for LuaConsole
1. `git clone https://github.com/tilkinsc/LuaConsole.git/`
2. `git clone http://luajit.org/git/luajit-2.0.git/`
3. `cd luajit-2.0`
4. On unix, `make -j 4 && sudo make install && sudo ldconfig`. On windows, `make -j 4` copy `lua51.dll` to LuaConsole/dll
5. `cd ../LuaConsole`
6. Copy all needed headers from lua to LuaConsole/include: `include/luajit-2.0`
7. Edit your system's build script. Ensure:
* `debug` is set to 0 or 1
* `luaverdef` points to your lua version: `-DLUA_JIT_51`
* `luaver` points to your lua library: `-llua51`
* `luainc` points to the lua external includes directory, if any
8. Copy the binaries in bin/Debug or bin/Release to somewhere in path. The res folder provides a test example
