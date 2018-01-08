# Download and Install Lua5.x.x

### Windows
1. [Get Lua Here](http://www.lua.org/ftp/), unzip it lua-5.3.4 is a good choice 
2. cd into unzipped folder
3. `make mingw`
4. `make install`
5. OR yourself (this is for lua5.3.x version, translate accordingly - its important)
```
cd src

REM static library; lua/luac clutter liblua53.a and error multidef due to int main()
gcc -O2 -g0 -Wall -DLUA_COMPAT_5_2 -DLUA_USE_WINDOWS -c *.c
del lua.o
del luac.o
ar rcs -o liblua53.a *.o

REM shared library; lua/luac clutter liblua53.dll.a and lua53.dll, and error multidef due to int main()
gcc -O2 -g0 -Wall -DLUA_COMPAT_5_2 -DLUA_BUILD_AS_DLL -DLUA_USE_WINDOWS -c *.c
del lua.o
del luac.o
gcc -s -shared -O2 -g0 -Wl,--out-implib,liblua53.dll.a -Wall -o lua53.dll *.o

REM cleanup
del *.o

REM liblua53.dll.a goes in mingw's lib folder or have it next to all binaries depending on it
REM liblua53.a goes in mingw's lib folder or have it next to all binaries depending on it
REM lua53.dll goes in C:\Windows\System32 or have it next to all binaries depending on it
cd ..
```

### Linux
1. `curl -R -O -L http://www.lua.org/ftp/lua-5.3.4.tar.gz`
2. `tar xzf lua-5.3.4.tar.gz`
3. `make linux`
4. `make install`
5. OR yourself (this is for lua5.3.x version, translate accordingly - its important)
```
cd src

# static library; lua/luac clutter liblua53.a and error multidef due to int main()
gcc -O2 -g0 -Wall -DLUA_COMPAT_5_2 -DLUA_USE_LINUX -c *.c
rm lua.o
rm luac.o
ar rcs -o liblua.a *.o

# shared library; lua/luac clutter liblua53.so.a and lua53.so, and error multidef due to int main()
gcc -O2 -g0 -Wall -fPIC -DLUA_COMPAT_5_2 -DLUA_BUILD_AS_DLL -DLUA_USE_LINUX -c *.c
rm lua.o
rm luac.o
gcc -s -shared -O2 -g0 -Wall -Wl,-E,--out-implib,liblua53.so.a -fPIC -o lua53.so *.o -lm -ldl

# cleanup
rm *.o

# liblua53.so.a goes in /usr/lib or have it next to all binaries depending on it
# liblua53.a goes in /usr/lib or have it next to all binaries depending on it
# lua53.so goes in /usr/lib or have it next to all binaries depending on it
cd ..
```

### Mac OSX
1. `curl -R -O -L http://www.lua.org/ftp/lua-5.3.4.tar.gz`
2. `tar xzf lua-5.3.4.tar.gz`
3. `make macosx`
4. `make install`
5. OR yourself (this is for lua5.3.x version, translate accordingly - its important)
```
cd src

# static library; lua/luac clutter liblua53.a and error multidef due to int main()
gcc -O2 -g0 -Wall -DLUA_COMPAT_5_2 -DLUA_USE_MACOSX -c *.c
rm lua.o
rm luac.o
ar rcs -o liblua.a *.o

# shared library; lua/luac clutter liblua53.so.a and lua53.so, and error multidef due to int main()
gcc -O2 -g0 -Wall -DLUA_COMPAT_5_2 -DLUA_BUILD_AS_DLL -DLUA_USE_MACOSX -c *.c
rm lua.o
rm luac.o
gcc -s -shared -O2 -g0 -Wall -Wl,-E,--out-implib,liblua53.so.a -o lua53.so *.o -lm -ldl

# cleanup
rm *.o

# liblua53.so.a goes in /usr/lib or have it next to all binaries depending on it
# liblua53.a goes in /usr/lib or have it next to all binaries depending on it
# lua53.so goes in /usr/lib or have it next to all binaries depending on it
cd ..
```

***

# Build and Install LuaConsole

### All
1. `git clone https://github.com/Hydroque/LuaConsole`
2. `make PLAT=` and either put `Windows` or `Unix`
3. copy binaries from bin/Debug/ to appropriate place
4. align your path how you want it

### Windows
1. `git clone https://github.com/Hydroque/LuaConsole`
2. `cd LuaConsole`
3. `build.bat`
3.1 already installed? `luaw build.lua -Dplat=Windows`
3.2 have lua? `plat = "Windows"; dofile("build.lua")`, but you need luaadd.dll
4. 2 binaries will be built to `LuaConsole\Release\bin` or `LuaConsole\Debug\bin`
5. copy luaw.exe and luaadd.dll to somewhere in your path for easier access
6. check out [this](https://github.com/Hydroque/LuaConsole/wiki/Windows-Bonus---Flashy-Icons-and-Ease-of-Open) for more advanced and lovely usage

### Linux
1. `git clone https://github.com/Hydroque/LuaConsole`
2. `cd LuaConsole`
3. `./build.sh`
3.1 already installed? `luaw build.lua -Dplat=Linux`
3.2 have lua? `plat = "Linux"; dofile("build.lua")`, but you need luaadd.so
4. 2 binaries will be built to `LuaConsole/Release/bin`
5. copy binaries to `$HOME/opt/LuaConsole`

### MacOSX
1. `git clone https://github.com/Hydroque/LuaConsole`
2. `cd LuaConsole`
3. `./build.sh`
3.1 already installed? `luaw build.lua -Dplat=MacOSX`
3.2 have lua? `plat = "MacOSX"; dofile("build.lua")`, but you need luaadd.so
4. 2 binaries will be built to `LuaConsole/Release/bin`
5. copy binaries to `$HOME/opt/LuaConsole`