**Not tested yet, feel free - its just the new shebang**

1. Download lua version of choice or collect the .so you used to build LuaConsole
2. Download luarocks latest
3. cd, in terminal, to luarocks
4. Run `./configure`, installs to `/usr/local/bin` and `/usr/local/etc/luarocks` and `/usr/local/share/lua/5.x`
5. Edit `/usr/local/share/lua/5.x/luarocks/core/site_config_5_x.lua`
```lua
local site_config = {}
site_config.LUA_INTERPRETER=[[luaw]] -- name of lua interpreter
...etc...
return site_config
```
6. Edit `/usr/local/bin/luarocks` change shebang
```bash
#!/bin/sh
":" //# comment; exec /usr/bin/env "luaw" "-Tc" "-n" '$*'
```
