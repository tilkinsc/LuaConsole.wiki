
Run prereqs. See --help dialogs for additional information about each of the prereqs and build modules. Supply the lua version to build the driver to defaultly run with. Accepts lua-x.x.x or luajit. Accepts any number of package builds.

# Makefile
```
make PLAT=Windows LUA_VER=luajit driver
make PLAT=Windows LUA_VER=lua-5.3.5 package

make PLAT=MSVS LUA_VER=luajit driver
make PLAT=MSVS LUA_VER=lua-5.3.5 package

make PLAT=Linux LUA_VER=luajit driver
make PLAT=Linux LUA_VER=lua-5.3.5 package
```

# Windows
```
prereqs.bat
build.bat driver lua-x.x.x
build.bat package lua-x.x.x

REM or

prereqs.bat
build.msvs.bat driver lua-x.x.x
build.msvs.bat package lua-x.x.x
```

# Linux & Mac
```
./prereqs.sh
./build.sh driver lua-x.x.x
./build.sh package lua-x.x.x
```

Use `build install DIRECTORY` to install it to a directory that already has been made. This is a self contained package, so deleting the directory will also delete the program. Keep in mind that to run this program, you need to configure `LD_LIBRARY_PATH` or cache your installation directory with `ldconfig` or friends. This is a Linux dependent thing I can't fix, sorry.