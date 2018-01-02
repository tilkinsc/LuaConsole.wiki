# Download and Install Lua5.x.x

### Windows
1. [http://www.lua.org/ftp/](Get Lua Here), unzip it lua-5.3.4 is a good choice 
2. cd into unzipped folder
3. `make mingw`
4. `make install`
5. OR yourself
```
cd src
REM remove -DLUA_COMPAT_5_2 if using 5.2, perhaps change to -DLUA_COMPAT_5_1
gcc -O2 -g0 -Wall -DLUA_COMPAT_5_2 -DLUA_USE_WINDOWS -c *.c

REM static link library, good for LuaConsole, bad for compatibility with LuaRocks
REM lua/luac clutter liblua.a and error multidef due to int main()
del lua.o
del luac.o
ar rcs -o liblua.a

REM shared library, rather have it static linked for LuaConsole, good for compatibility with LuaRocks
gcc -O2 -g0 -Wall -DLUA_COMPAT_5_2 -DLUA_BUILD_AS_DLL -DLUA_USE_WINDOWS -c *.c
REM lua/luac clutter lua.dll and error multidef due to int main()
del lua.o
del luac.o
gcc -shared -O2 -g0 -Wl,--out-implib,liblua.dll.a -Wall -o lua.dll *.o

REM cleanup
del *.o

REM now place (liblua.a, liblua.dll.a) and lua.dll into /lib and /bin respectively in your gcc directory
REM now place (lua.h, luaconf.h, lualib.h, lauxlib.h, lua.hpp) into /include in your gcc directory
REM probably want to just copy so you have backups
cd ..
```

### Linux
1. `curl -R -O -L http://www.lua.org/ftp/%s.tar.gz` lua-5.3.4.tar.gz is a good choice
2. `tar xzf %s.tar.gz` lua-5.3.4.tar.gz is a good choice
3. `make linux`
4. `make install`
5. OR yourself
```
cd src
# remove -DLUA_COMPAT_5_2 if using 5.2, perhaps change to -DLUA_COMPAT_5_1
gcc -O2 -g0 -Wall -DLUA_COMPAT_5_2 -DLUA_USE_LINUX -c *.c

# static link library, good for LuaConsole, bad for compatibility with LuaRocks
# lua/luac clutter liblua.a and error multidef due to int main()
rm lua.o
rm luac.o
ar rcs -o liblua.a

# remove -DLUA_COMPAT_5_2 if using 5.2, perhaps change to -DLUA_COMPAT_5_1
gcc -O2 -g0 -Wall -fPIC -DLUA_COMPAT_5_2 -DLUA_BUILD_AS_DLL -DLUA_USE_LINUX -c *.c

# shared library, rather have it static linked for LuaConsole, good for compatibility with LuaRocks
# lua/luac clutter lua.so and error multidef due to int main()
rm lua.o
rm luac.o
gcc -shared -O2 -g0 -Wall -Wl,-E,--out-implib,liblua.dll.a -fPIC -o lua.so *.o -lm -ldl

# cleanup
rm *.o

# now place (liblua.a, liblua.dll.a) and lua.so into /usr/lib and /usr/bin respectively
# now place (lua.h, luaconf.h, lualib.h, lauxlib.h, lua.hpp) into /usr/include
# probably want to just copy so you have backups
cd ..
```

### Mac OSX
1. `curl -R -O -L http://www.lua.org/ftp/%s.tar.gz` lua-5.3.4.tar.gz is a good choice
2. `tar xzf %s.tar.gz` lua-5.3.4.tar.gz is a good choice
3. `make macosx`
4. `make install`
5. OR yourself
```
cd src
# remove -DLUA_COMPAT_5_2 if using 5.2, perhaps change to -DLUA_COMPAT_5_1
gcc -O2 -g0 -Wall -DLUA_COMPAT_5_2 -DLUA_USE_MACOSX -c *.c

# static link library, good for LuaConsole, bad for compatibility with LuaRocks
# lua/luac clutter liblua.a and error multidef due to int main()
rm lua.o
rm luac.o
ar rcs -o liblua.a

# remove -DLUA_COMPAT_5_2 if using 5.2, perhaps change to -DLUA_COMPAT_5_1
gcc -O2 -g0 -Wall -DLUA_COMPAT_5_2 -DLUA_BUILD_AS_DLL -DLUA_USE_MACOSX -c *.c

# shared library, prefer static linked for LuaConsole, good for compatibility with LuaRocks
# lua/luac clutter lua.so and error multidef due to int main()
rm lua.o
rm luac.o
gcc -shared -O2 -g0 -Wall -Wl,-E,--out-implib,liblua.dll.a -o lua.so *.o -lm -ldl

# cleanup
rm *.o

# now place (liblua.a, liblua.dll.a) and lua.so into /usr/lib and /usr/bin respectively
# now place (lua.h, luaconf.h, lualib.h, lauxlib.h, lua.hpp) into /usr/include
# probably want to copy so you have backups
cd ..
```

***

# Build and Install LuaConsole

### Windows
1. remove lua and luac (don't have to remove luac) from where ever they may reside (`where lua && where luac`)
2. `git clone https://github.com/Hydroque/LuaConsole`
3. `cd LuaConsole`
4. `build.bat`
4.1 if you chose to not remove lua.exe immediately and its in path, `lua build.bat`
4.2 however, when you do this, I advise you to edit build_setup.lua and change 'debug = false'
5. up to 4 programs will be built to LuaConsole/bin, if there is 4: lua.exe and luaw.exe lack the additions
5.1 if you ran `lua build.bat` then you will just get lua.exe and luaw.exe
6. name lua_add.exe and luaw_add.exe to lua.exe and luaw.exe, if applicable
7. copy lua.exe and luaw.exe to somewhere in your path for easier access
8. check out [this](https://github.com/Hydroque/LuaConsole/wiki/Windows-Bonus---Flashy-Icons-and-Ease-of-Open)

### Linux
1. remove lua and luac (don't have to remove luac) from /usr/bin
2. `git clone https://github.com/Hydroque/LuaConsole`
3. `cd LuaConsole`
4. `./build.sh`
5. the program will be built to LuaConsole/bin
6. you can delete LuaConsole/bin/lua and LuaConsole/bin/luaw in favor for the _add variants
7. copy lua_add and luaw_add to $HOME/opt/LuaConsole, rename to lua and luaw

### MacOSX
1. Follow linux above
