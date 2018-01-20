1. Download lua version of choice or collect the lua5x.dll and liblua5x.dll.a you used to build LuaConsole
2. Download luarocks latest
3. cd in cmd to luarocks
4. Run `install /F /MW /L`, installs to `C:\Program Files (x86)\LuaRocks`
4.1 if you downloaded the lua version of choice, you may run `install /F /MW`
4.1.1 Delete all lua51 executables, MSVCRT stuff, manifest, and lua51.dll, and everything in `\include`
5. Add in your own version of lua5x.dll liblua5x.dll.a, add all needed lua headers into include
6. Rename config-5.1.lua to match your version (config-5.1, config-5.2, etc), and
7. Edit it
```
variables = {
	CC = "gcc"; -- your gcc name
	LD = "gcc"; -- your gcc name
    LUALIB = 'lua53.dll'; -- name of added library, use liblua5x.dll.a file if available
}
```
8. Edit `lua\luarocks\site_config.lua`
```
site_config.LUA_INTERPRETER=[[luaw]] -- name of lua interpreter exe
site_config.LUAROCKS_UNAME_S=[[MINGW]]
```
9. Edit `luarocks.bat` to point to your LuaConsoleW executable, and pass the arguments correctly
```
REM I keep my luaw LuaConsoleW executable in my path, this should be on line 12 or something
"luaw" "C:\Program Files (x86)\LuaRocks\luarocks.lua" "-bc" "-n" %*
```
10. Ensure that LuaRocks is in path for both `\_ENV.package` your environment variable path, easy just to have a batch file and load it once per instance of cmd. However, actually setting an environment variable to add using 'Using' [program](https://gist.github.com/Hydroque/f6718ca61d76085b064c3dca02f96017) by `using %env\_var%` is a better choice. That way you can also work on exporting a lot of things out of your path that doesn't need to be in there.
```
@echo off

set lua_ver_str=5.3
set userdir=%HOMEDRIVE%%HOMEPATH%
set luarocksdir=C:\Program Files (x86)\LuaRocks

SET LUA_PATH=%userdir%\AppData\Roaming/luarocks/share/lua/%lua_ver_str%/?.lua;%userdir%\AppData\Roaming/luarocks/share/lua/%lua_ver_str%/?/init.lua;%luarocksdir%\systree/share/lua/%lua_ver_str%/?.lua;%luarocksdir%\systree/share/lua/%lua_ver_str%/?/init.lua;%luarocksdir%/lua/?.lua;%luarocksdir%\lua\?.lua;%luarocksdir%\lua\?\init.lua;
SET LUA_CPATH=%userdir%\AppData\Roaming/luarocks/lib/lua/%lua_ver_str%/?.dll;%luarocksdir%\systree/lib/lua/%lua_ver_str%/?.dll;%windir%\system32\?.dll;%windir%\system32\..\lib\lua\%lua_ver_str%\?.dll;%windir%\system32\loadall.dll;.\?.dll
SET PATH=%userdir%\AppData\Roaming/luarocks/bin;%luarocksdir%\systree/bin;%luarocksdir%;%path%
```