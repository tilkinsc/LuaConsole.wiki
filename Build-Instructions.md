# PUC-Lua LuaConsole
1. `git clone https://github.com/tilkinsc/LuaConsole.git/`
2. Download Lua from [Lua FTP](https://www.lua.org/ftp/)
3. Extract and `cd` into downloaded lua
4. `make PLAT=\# -j 4` replace `\#` with your platform `aix bsd c89 freebsd generic linux macosx mingw posix solaris`
5. `sudo make install` installs binaries to `gcc directory` on windows, `/usr/local/lib and bin` on unix
6. If on unix-based system, run `sudo ldconfig`
7. Copy all needed headers from lua to include: `include/lua51` `include/lua52` `include/lua53`
8. Edit your system's build script. Skip if using the Makefile. Ensure:
* `debug` is set to 0 or 1
* `luaverdef` points to your lua version: `-DLUA_51` `-DLUA_52` `-DLUA_53`
* `luaver` points to the lua library: `-llua51` `-llua52` `-llua53`
* `luainc` points to the lua external includes, if any
9. If using the `Makefile`, prepare yourself. I don't like make.
* `PLAT` should be defined when making: `make PLAT=Windows` or `Unix`
* Modify `CC, RM, CP, MKDIR, RMDIR` to your equivalent 
* Modify `EXE_SUFFIX` from `.exe` to nothing if on unix
* Modify `BIN_DIR` to point to either `$(DEBUG_BIN_DIR)` or `$(RELEASE_BIN_DIR)`
* Change `$(DEBUG)` in `CFLAGS` to `$(RELEASE)` if using `$(RELEASE_BIN_DIR)`
* Under windows/UNIX target change `LIBS` to proper -l, `CFLAGS` to proper luaconsole -D version
10. If you didn't use make, `build.bat` for windows, `sudo ./build.sh` for unix
11. Copy the binaries in bin/Debug or bin/Release to somewhere in path. The res folder provides a test example

# LuaJIT LuaConsole
1. `git clone https://github.com/tilkinsc/LuaConsole.git/`
2. `git clone http://luajit.org/git/luajit-2.0.git`
3. `cd luajit-2.0`
4. On unix, `make -j 4` and `sudo make install` and `sudo ldconfig`. On windows, `make -j 4` copy `lua51.dll` to LuaConsole/dll.
5. `cd ../LuaConsole`
6. Copy all needed headers from lua to include: `include/luajit-2.0` (only if you need to set `luainc` below)
7. Edit your system's build script. Skip if using the Makefile. Ensure:
* `debug` is set to 0 or 1
* `luaverdef` points to your lua version: `-DLUA_JIT_51`
* `luaver` points to the lua library: `-llua51`
* `luainc` points to the lua external includes, if any
8. If using the `Makefile`, prepare yourself. I don't like make.
* `PLAT` should be defined when making: `make PLAT=Windows` or `Unix`
* Modify `CC, RM, CP, MKDIR, RMDIR` to your equivalent 
* Modify `EXE_SUFFIX` from `.exe` to nothing if on unix
* Modify `BIN_DIR` to point to either `$(DEBUG_BIN_DIR)` or `$(RELEASE_BIN_DIR)`
* Change `$(DEBUG)` in `CFLAGS` to `$(RELEASE)` if using `$(RELEASE_BIN_DIR)`
* Under windows/UNIX target change `LIBS` to proper -l, `CFLAGS` to proper luaconsole -D version
9. If you didn't use make, `build.bat` for windows, `sudo ./build.sh` for unix
10. Copy the binaries in bin/Debug or bin/Release to somewhere in path. The res folder provides a test example
