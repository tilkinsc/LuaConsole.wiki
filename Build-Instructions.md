
## Download and install lua into your environment

https://www.lua.org/download.html

Compile the src folder

```ini
cd src
gcc -O2 -Wall -g0 -c *.c
del lua.o
del luac.o
ar rsc liblua.a *.o
```

Copy all the headers into in your /include - Only need 3 usually.
```C
#include "lua.h"
#include "lualib.h"
#include "lauxlib.h"
```

Copy the liblua.a in your /lib

If you are feeling exceptionally risky, you can execute,

```ini
cd src
gcc -O2 -Wall -g0 -c *.c
del luac.o
gcc -O2 -Wall -g0 -o lua.exe *.o
gcc -O2 -Wall -g0 -c luac.o
del lua.o
gcc -O2 -Wall -g0 -o luac.exe *.o
```

to get the lua.exe and luac.exe and put them in /bin <br>
however, it is good just to keep luac.exe for compiling lua files. <br>

This repository runs compiled lua files, but doesn't compile them.

## Download this repository's src

Go to the Code and download as a zip, or use console and...
```ini
git clone https://github.com/Hydroque/LuaConsole
```

## Build the repository's src

Navigate to the downloaded LuaConsole src folder

### Manually
```ini
gcc -O2 -Wall -g0 -c *.c
gcc -O2 -Wall -g0 -o luaconsole.exe console.o additions.o -llua
gcc -O2 -Wall -g0 -o luaconsolew.exe consolew.o additions.o -llua
```

### IDE

1. Create a project
2. Import files
3. Link up liblua.a
4. Build
