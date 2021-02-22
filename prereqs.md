### Usage

Linux/Mac
```
Usage:
    
    prereqs.sh download         Downloads and extracts the dependencies
    prereqs.sh clean            Cleans the environment of downloaded files
    prereqs.sh reset            Removes and re-extracts the dependencies
    prereqs.sh -? /? --help     Shows this help message
    
Notes:
    Uses '7zip'	                ( apt-get install p7zip-full )
    Uses 'git'                  ( apt-get install git        )

Listens to these variables:
    ZIP, GIT, and DLM
    
    ZIP should be set to tar or 7zip.       Defaults to tar.
    GIT should be set to the git binary.    Defaults to git.
    DLM should be set to wget or curl.      Defaults to curl.
```

Windows
```
Usage:

    prereqs.bat download         Downloads and extracts the dependencies
    prereqs.bat clean            Cleans the environment of downloaded files
    prereqs.bat reset            Removes and re-extracts the dependencies
    prereqs.bat -? /? --help     Shows this help message

Notes:
    Uses '7zip'                  ( https://www.7-zip.org/download.html )
    Uses 'bitsadmin'             ( core to most windows installations  )
    Uses 'git'                   ( https://gitforwindows.org/          )

Listens to these variables:
    ZIP, GIT, and DLM

    ZIP should be set to 7zip.                      Defaults to 7zip.
    GIT should be set to the git binary.            Defaults to git.
    DLM should be set to bitsadmin, wget or curl.   Defaults to bitsadmin.
```

### Examples
```
# Help
prepreqs --help
prereqs /?
prereqs -?

# Downloading
prereqs download

# Cleaning downloaded dependencies
prereqs clean

# Cleaning locally installed dependencies
prereqs reset
```