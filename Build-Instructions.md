# Download and Install Lua5.x.x

### Windows
1. [Get Lua Here](http://www.lua.org/ftp/) [Get LuaJIT Here](http://luajit.org/download.html), unzip it lua-5.3.4 is a good choice 
2. cd into unzipped folder  
3. `make mingw`  
4. `make install`  

### Linux
1. `curl -R -O -L http://www.lua.org/ftp/lua-5.3.4.tar.gz`  
1.1 [Get LuaJIT Here](http://luajit.org/download.html)  
2. `tar xzf lua-5.3.4.tar.gz`  
3. `make linux`  
4. `make install`  

### Mac OSX
1. `curl -R -O -L http://www.lua.org/ftp/lua-5.3.4.tar.gz`  
1.1 [Get LuaJIT Here](http://luajit.org/download.html)  
2. `tar xzf lua-5.3.4.tar.gz`  
3. `make macosx`  
4. `make install`  

***

# Build and Install LuaConsole

### Makefile
1. `git clone https://github.com/Hydroque/LuaConsole`  
2. `make PLAT=` and either put `Windows` or `Unix`  
3. copy binaries from bin/Debug/ to appropriate place  
4. align your path how you want it  

### Windows
1. `git clone https://github.com/Hydroque/LuaConsole`  
2. `cd LuaConsole`  
3. `build.bat`  
3.1 already installed? `luaw build.lua -Dplat=Windows`  
3.2 have lua? `plat = "Windows"; require("luaadd"); dofile("build.lua")`, but you must have `luaadd.dll`  
4. binaries will be built to `LuaConsole\Release\bin` or `LuaConsole\Debug\bin`  
5. copy `luaw.exe` and `luaadd.dll` to somewhere in your path for easier access  
6. check out [this](https://github.com/Hydroque/LuaConsole/wiki/Windows-Bonus---Flashy-Icons-and-Ease-of-Open) for more advanced and lovely usage  

### Linux
1. `git clone https://github.com/Hydroque/LuaConsole`  
2. `cd LuaConsole`  
3. `./build.sh`  
3.1 already installed? `luaw build.lua -Dplat=Linux`  
3.2 have lua? `plat = "Linux"; require("luaadd"); dofile("build.lua")`, but you must have `luaadd.so`  
4. binaries will be built to `LuaConsole/Release/bin`  
5. copy binaries to `$HOME/opt/LuaConsole`  

### MacOSX
1. `git clone https://github.com/Hydroque/LuaConsole`  
2. `cd LuaConsole`  
3. `./build.sh`  
3.1 already installed? `luaw build.lua -Dplat=MacOSX`  
3.2 have lua? `plat = "MacOSX"; require("luaadd"); dofile("build.lua")`, but you must have `luaadd.so`  
4. binaries will be built to `LuaConsole/Release/bin`  
5. copy binaries to `$HOME/opt/LuaConsole`  