Welcome to LuaConsole Wiki!

### Usage
```
C:\git\LuaConsole>bin\Debug\luaw.exe --help
LuaConsole | Version: 1/20/2018

Lua 5.1 Copyright (C) 1994-2008 Lua.org, PUC-Rio
LuaConsole Copyright (C) 2017-2018, Hydroque
LuaJIT 2.0.5 Copyright (C) 2005-2017 Mike Pall http://luajit.org/

Supports Lua5.3, Lua5.2, Lua5.1, LuaJIT5.1

Usage: luaw.exe [FILE] [-v] [-e] [-E] [-s PATH] [-p] [-c] [-Dvar=val]
        [-Dtb.var=val] [-Lfile.lua] [-Llualib.dll] [-t{a,b,c,d}] [-T{a,b,c,d}]
        [-r "string"] [-R "string"] [-j{cmd,cmd=arg},...]
        [-O{level,+flag,-flag,cmd=arg}] [-b{l,s,g,n,t,a,o,e,-} {IN,OUT}]
        [-?] [-n {arg1 ...}]

-v              Prints the Lua version in use
-e              Prevents lua core libraries from loading
-E              Prevents lua environment variables from loading
-s              Issues a new current directory
-p              Has console post exist after script in line by line mode
-c              No copyright on init
-d              Defines a global variable as value after '='
-l              Executes a module before specified script or post-exist
-t[a,b,c,d]     Loads parameters after -l's and -r
-T[a,b,d]       Loads parameters before -l's and -r
                        [a]=arg-tuple for -l's, [b]=arg-tuple for file,
                        [c]=no arg for file, [d]=tuple for -r
-r              Executes a string as Lua Code BEFORE -l's
-R              Executes a string as Lua Code AFTER -l's
-j               LuaJIT  Performs a control command loads an extension module
-O               LuaJIT  Sets an optimization level/parameters
-b               LuaJIT  Saves or lists bytecode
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
C:\git\LuaConsole>bin\Debug\luaw.exe -c -lres/testing.lua -Ta -Dtest=5 -n a b c
3
3
1       a       string
2       b       string
3       c       string
1       a       string
2       b       string
3       c       string
5
 (Runtime) | Stack Top: 1 | res/testing.lua:24: attempt to call field 'whatever'
 (a nil value)
 --
stack traceback:
        res/testing.lua:24: in main chunk
```

#### Method 2
```
C:\git\LuaConsole>bin\Debug\luaw.exe res/testing.lua -c -ta -Dtest=5 -n a b c
3
3
1       a       string
2       b       string
3       c       string
1       a       string
2       b       string
3       c       string
5
 (Runtime) | Stack Top: 1 | res/testing.lua:24: attempt to call field 'whatever'
 (a nil value)
 --
stack traceback:
        res/testing.lua:24: in main chunk
```