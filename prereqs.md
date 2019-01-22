### Usage
```
Usage:

        prereqs.bat                              Downloads and extracts the lua files
        prereqs.bat clean                        Cleans the environment of downloaded files
        prereqs.bat -? /? --help                 Shows this help message

Notes:
        Uses `7zip` found in Program Files    ( https://www.7-zip.org/download.html )
        Uses `bitsadmin` for downloading      ( core to most windows installations  )
        Uses `git` found in PATH              ( https://gitforwindows.org/          )

Configure above notes with set:
        ZIP, GIT, and DLM

        DLM should be set to bitsadmin or wget or curl. Defaults to bitsadmin.
        ZIP should be set to an unzipper that takes the .tar or .tar.gz. Defaults to 7zip.
        GIT should be set to the git program. Defaults to git in path.
```

### Examples
```
# Help
prepreqs --help
prereqs /?
prereqs -?

# Downloading
prereqs

# Cleaning
prereqs clean
```