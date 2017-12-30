*Not completed, not sufficient for ANY information*

1. Download lua version of choice or collect the .a or .so you used to build LuaConsole
2. Download luarocks latest
3. cd in terminal to luarocks
4. Run `install /F /L`, installs to `C:\Program Files (x86)\LuaRocks`
5. Delete all lua5.1 executables, manifest, and lua51.dll, and everything in `\include`
6. Add in your own version lua.dll or liblua.a, add all needed lua headers into include
7. Rename config-5.1.lua to match your version (config-5.1, config-5.2, etc), and
8. Edit it
```
variables = {
	CC = "gcc"; -- your gcc name
	LD = "gcc"; -- your gcc name
    LUALIB = 'liblua53.a'; -- name of added library whether .a or .dll
}
```
9. Edit `lua\luarocks\site_config.lua`
```
site_config.LUA_INTERPRETER=[[luaw]] -- name of lua interpreter exe
site_config.LUAROCKS_UNAME_S=[[MINGW]]
```
10. Edit `luarocks.bat` to point to your LuaConsoleW executable, and pass the arguments correctly
```
REM I keep my luaw LuaConsoleW executable in my path, should be on line 12 or something
"luaw" "C:\Program Files (x86)\LuaRocks\luarocks.lua" -Dcommand="%*"
```
11. Edit `luarocks.lua` to ship your commands, whilst still allowing use for the old console from lua
```
#!/usr/bin/env lua

print(command)
if(type(command) == "string")then
	local temp = {}
	command = command:gsub("[^%s]+", function(str)
		table.insert(temp, str)
	end)
	command = temp
end
command = command or ...

-- this should be loaded first.
local cfg = require("luarocks.cfg")

local loader = require("luarocks.loader")
local command_line = require("luarocks.command_line")

program_description = "LuaRocks main command-line interface"

commands = {
   help = "luarocks.help",
   pack = "luarocks.pack",
   unpack = "luarocks.unpack",
   build = "luarocks.build",
   install = "luarocks.install",
   search = "luarocks.search",
   list = "luarocks.list",
   remove = "luarocks.remove",
   make = "luarocks.make",
   download = "luarocks.download",
   path = "luarocks.path_cmd",
   show = "luarocks.show",
   new_version = "luarocks.new_version",
   lint = "luarocks.lint",
   write_rockspec = "luarocks.write_rockspec",
   purge = "luarocks.purge",
   doc = "luarocks.doc",
   upload = "luarocks.upload",
   config = "luarocks.config_cmd",
}

command_line.run_command(table.unpack(command))
```
12. Ensure that LuaRocks is in path for both `\_ENV.package` your evironment variable path, easy just to have a batch file and load it once per instance of cmd. However, actually setting an environment variable to add using 'Using' [program](https://gist.github.com/Hydroque/f6718ca61d76085b064c3dca02f96017) by `using %env_var%` is a better choice. That way you can also work on exporting a lot of things out of your path that doesn't need to be in there.
```
@echo off

set lua_ver_str=5.3
set userdir=%HOMEDRIVE%%HOMEPATH%
set luarocksdir=C:\Program Files (x86)\LuaRocks

SET LUA_PATH=%userdir%\AppData\Roaming/luarocks/share/lua/%lua_ver_str%/?.lua;%userdir%\AppData\Roaming/luarocks/share/lua/%lua_ver_str%/?/init.lua;%luarocksdir%\systree/share/lua/%lua_ver_str%/?.lua;%luarocksdir%\systree/share/lua/%lua_ver_str%/?/init.lua;%luarocksdir%/lua/?.lua;%luarocksdir%\lua\?.lua;%luarocksdir%\lua\?\init.lua;
SET LUA_CPATH=%userdir%\AppData\Roaming/luarocks/lib/lua/%lua_ver_str%/?.dll;%luarocksdir%\systree/lib/lua/%lua_ver_str%/?.dll;%windir%\system32\?.dll;%windir%\system32\..\lib\lua\%lua_ver_str%\?.dll;%windir%\system32\loadall.dll;.\?.dll
SET PATH=%userdir%\AppData\Roaming/luarocks/bin;%luarocksdir%\systree/bin;%luarocksdir%;%path%
```