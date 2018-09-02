# PUC-Lua LuaConsole
1. Install desired lua version, for windows: `install_prerequisites.bat LUA53`
2. Build using your build script, modify if you need to, for windows: `build.bat LUA53`
3. Migrate binaries generated at \bin to somewhere

# LuaJIT LuaConsole
1. Install desired lua version, for windows: `install_prerequisites.bat LUAJIT`
2. Build using your build script, modify if you need to, for windows: `build.bat LUAJIT`
3. Migrate binaries generated at \bin to somewhere

Linux variants to `install_prerequisites.bat` and the cool `build.bat LUAJIT` are in works, for now you need to edit 3 parameters in build.sh to whatever you want, which is super easy. Perhaps also have to edit the makefile directly if you for some reason use it.