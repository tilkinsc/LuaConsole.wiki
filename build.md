### Usage
```
Usage:

        build.bat build lua-x.x.x              Builds the driver with a default package
        build.bat package lua-x.x.x            Creates packages for the driver
        build.bat clean                        Cleans the environment of built files
        build.bat install [directory]          Installs to a pre-created directory
        build.bat -? /? --help                 Shows this help message

Notes:
        Uses `debug` for debug binaries
        Uses `debug_coverage` for coverage enabling
        Uses `GCC` for specifying GCC executable
        Uses `OBJCOPY` for modifying GCC objects
        Uses `AR` for specifying AR executable
        Uses `MAKE` for specifying MAKE executable
        Uses `GCC_VER` for specifying lua gcc version for building lua dlls

Configure above notes with set:
        debug, debug_coverage, GCC, AR, MAKE, GCC_VER

        Specify luajit if you want to use luajit
```

### Examples
```
# Help
build --help
build /?
build -?

# Complete package, default luajit
build driver luajit
build package lua-5.3.5
build package lua-5.2.4
build package lua-5.1.5

# Installing
mkdir inst && build install inst

# Cleaning
build clean
```