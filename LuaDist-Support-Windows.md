LuaDist can be downloaded from [here](http://luadist.org/), however, here is a [direct download link LuaDist 0.2.2 + batteries 0.9.8](https://github.com/LuaDist/Binaries/archive/LuaDist-batteries-0.9.8-Windows-x86.zip).

A little on LuaDist:
* Installs libs to `luadist/lib/lua/*`
* Most installed libs are either .lua or .dll files
* Suggested naming convention for the load .dll seems to be `core.dll`
* Sometimes two `luadist install package` commands need to be issued for packages to actually install
* Downloaded source files are not retained
* CMake is a strict dependency
* Not all modules work out of the box except with lua51 and LuaJIT
* LuaDist is an `.exe` and there is nothing to be done with making luaw support it except package location

In order to attempt to use LuaDist packages, you will need to add the libs path to `LUA_CPATH` and `LUA_PATH`. [Here](http://www.thijsschreijer.nl/blog/?p=1025) is a little explanation. Note: These paths are known to execute a file if its the only thing in the variable, its probably best to edit that file (which should set `LUA_PATH` and `LUA_CPATH`). If not, this is how you can append the distribution directory:  
```batch
@echo off
setx LUA_PATH C:\LuaDist\lib\lua\?.lua;%LUA_PATH%
setx LUAC_PATH C:\LuaDist\lib\lua\?.dll;%LUA_CPATH%
```

*NOTE:* You can always execute things from different directories in `luadist\lib\lua` by appending the folders to the module name with periods. Example: `require("socket.core")`, which loads something like `luadist\lib\lua\socket\core.dll`   