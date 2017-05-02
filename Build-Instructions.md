
1. Download and install lua into your environment

https://www.lua.org/download.html

```ini
cd src
gcc -O2 -Wall -G0 -c *.c
del lua.o
del luac.o
ar rsc liblua.a *.o
```

Copy all the headers into in your /include

Copy the liblua.a in your /lib

If you are feeling exceptionally risky, you can execute,

```ini
cd src
gcc -O2 -Wall -G0 -c *.c
del luac.o
gcc -O2 -Wall -G0 -o lua.exe *.o
gcc -O2 -Wall -G0 -c luac.o
del lua.o
gcc -O2 -Wall -G0 -o luac.exe *.o
```

to get the lua.exe and luac.exe and put them in /bin

2. Download this repository's src

3. Build the repository's src

3.1 Manually
```ini
gcc -O2 -Wall -G0 -c *.c
gcc -O2 -Wall -G0 -o luaconsole.exe *.o -llua
```

3.2 IDE

3.2.1 Create a project

3.2.2 Import files

3.2.3 Build
