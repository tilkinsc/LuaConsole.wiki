Welcome to LuaConsole Wiki!  

| License | Codecov.io | Gitter.im | Travis-cl | Appveyor |
| ------- | ---------- | --------- | --------- | -------- |
| [![License](https://img.shields.io/github/license/tilkinsc/LuaConsole.svg)](https://github.com/tilkinsc/LuaConsole/blob/master/LICENSE) | [![Codecov](https://codecov.io/gh/tilkinsc/LuaConsole/coverage.svg?branch=master)](https://codecov.io/gh/tilkinsc/LuaConsole) | [![Gitter.im](https://badges.gitter.im/tilkinsc/LuaConsole.png)](https://gitter.im/LuaConsole) | [![travis-ci](https://travis-ci.org/tilkinsc/LuaConsole.svg?branch=master)](https://travis-ci.org/tilkinsc/LuaConsole) | ![appveyor](https://ci.appveyor.com/api/projects/status/github/tilkinsc/LuaConsole?svg=true) N/A |  

### About
LuaConsole is a CLI application designed to support lua51, lua52, lua53, and luajit while not breaking compatibility, but also adding some very QOL features. The at-birth goal for LuaConsole was to be better than PUC-Lua in terms of pretty code, more operation, and less bugs. Soon after I took a look at LuaJit and reworked it after exporting some functions to learn (and fix) them aka `jitsupport.c`. One other step was `luaadd.dll` which adds a few debug things such as stack_dump() and mainly just current directory and terminal clearing. See more at [LuaConsole Website](https://tilkinsc.github.io/LuaConsole/)    

### Usage
```
C:\git\LuaConsole>bin\Release\luaw.exe --help
LuaConsole | Version: 8/28/2018

Lua 5.1 Copyright (C) 1994-2008 Lua.org, PUC-Rio
LuaConsole Copyright (C) 2017-2018, Cody Tilkins
LuaJIT 2.0.5 Copyright (C) 2005-2017 Mike Pall http://luajit.org/

Supports Lua5.3, Lua5.2, Lua5.1, LuaJIT5.1

Usage: luaw.exe [FILES] [-v] [-r] [-R] [-s PATH] [-p] [-c] [-Dvar=val]
        [-Dtb.var=val] [-Lfile.lua] [-Llualib.dll] [-t{a,b}] [-r "string"]
        [-R "string"] [-j{cmd,cmd=arg},...] [-O{level,+flag,-flag,cmd=arg}]
        [-b{l,s,g,n,t,a,o,e,-} {IN,OUT}] [-?] [-n {arg1 ...}]

-v              Prints the Lua version in use
-r              Prevents lua core libraries from loading
-R              Prevents lua environment variables from loading
-s              Issues a new current directory
-p              Activates REPL mode after all or no supplied scripts
-c              No copyright on init
-d              Defines a global variable as value after '='
-l              Executes a module before specified script or post-exist
-t[a,b]         Loads parameters after -l's and -e
                        [a]=delay arg table for file. [b]=no tuples
-e              Executes a string as Lua Code BEFORE -l's
-E              Executes a string as Lua Code AFTER -l's
-               Processes input from stdin
--              Stops processing parameters
-j               [LuaJIT] Performs a control command loads an extension module
-O               [LuaJIT] Sets an optimization level/parameters
-b               [LuaJIT] Saves or lists bytecode
-? --help       Displays this help message
-n              Start of parameter section
```

### Example Error
```
 (Syntax) | Stack Top: 1 | [string "./"]:1: unexpected symbol near '.'
```

### How to use `res/testing.lua`

#### Method 1
```
C:\git\LuaConsole>bin\Debug\luaw.exe -c -lres/testing.lua -Dtest=5 -n a b c
.\?.lua;C:\git\LuaConsole\bin\Debug\lua\?.lua;C:\git\LuaConsole\bin\Debug\lua\?\
init.lua;
3
3
1       a       string
2       b       string
3       c       string
1       a       string
2       b       string
3       c       string
5
```

#### Method 2
```
C:\git\LuaConsole>bin\Debug\luaw.exe res/testing.lua -c -ta -Dtest=5 -n a b c
.\?.lua;C:\git\LuaConsole\bin\Debug\lua\?.lua;C:\git\LuaConsole\bin\Debug\lua\?\
init.lua;
3
3
1       a       string
2       b       string
3       c       string
1       a       string
2       b       string
3       c       string
5
```