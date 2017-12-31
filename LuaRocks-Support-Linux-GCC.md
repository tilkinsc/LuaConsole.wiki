1. Download lua version of choice or collect the .a or .so you used to build LuaConsole
2. Download luarocks latest
3. cd, in terminal, to luarocks
4. Run `./configure`, installs to `/usr/local/bin` and `/usr/local/etc/luarocks` and `/usr/local/share/lua/5.x`
5. Edit /usr/local/share/lua/5.x/luarocks/core/site_config_5_x.lua
```
local site_config = {}
site_config.LUA_INTERPRETER=[[luaw]] -- name of lua interpreter
...etc...
return site_config
```
6. Edit `/usr/local/bin/luarocks` to ship your commands, whilst still allowing use for the old console from lua
```
-- NOTE: remove shebang, as we are using a new sh to execute it

package.path = [[/usr/local/share/lua/5.3/?.lua;]]..package.path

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
7. execute `sudo mv /usr/local/bin/luarocks /usr/local/bin/luarocks_init.lua`
8. execute `sudo chmod -x /usr/local/bin/luarocks_init.lua`
9. execute `sudo touch /usr/local/bin/luarocks`
10. execute `sudo chmod +x /usr/local/bin/luarocks`
11. Edit `/usr/local/bin/luarocks` to execute the luaconsole interpreter
```
#!/bin/sh

"luaw" "/usr/local/bin/luarocks_init.lua" "-Dcommand=$1 $2"

```
12. You might want to configure all of this so that luarocks_init.lua resides in `/usr/local/share/lua/5.x/luarocks/core` and perhaps change the installation directories to `$HOME` so you don't have to sudo every time