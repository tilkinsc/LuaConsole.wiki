A great task for LuaConsole would be to demonstrate the skills of compiling itself.

1. You should not have cleaned up any files from the LuaConsole install
2. `cd` into LuaConsole
3. Edit `build.lua` to your liking
* Variables `lua_ver`, `lua_define`, and `lua_includes` may need to be edited, which point to almost exactly the same as the `build.bat` or `build.sh` variables. Please note that `choose_opt()` will return a string containing one of 3 passed arguments depending on your OS. The first is Windows followed by Linux and Mac respectively.
* The table following `gcc` can be edited to your liking
4. Execute `luaw build.lua -Dplat=` and set plat to `Windows` `Linux` or `MacOSX`
5. To force a build, add `-Dforce=1` Similar affects can be made by skipping caching with `-Dno_cache=1`

If you are on windows and you followed along completely with [The Windows Additions Article](https://github.com/tilkinsc/LuaConsole/wiki/Windows-Bonus---Flashy-Icons-and-Ease-of-Open), you can execute `build.lua -Dplat=Windows` and `-Dforce=1` if needed.