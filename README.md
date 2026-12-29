# EZ Command Language

A custom command language for Termux.
EZ commands work alongside normal Termux commands.

## 1. EZ Commands

| EZ Command | Termux Equivalent | Purpose |
|---|---|---|
| `show` | `ls` | List current folder |
| `show Download` | `ls ~/storage/downloads` | List Downloads |
| `locate git` | `find ~/storage -iname '*git*'` | Search files and folders |
| `go 1` | `cd FOLDER_PATH` | Open numbered folder |
| `go Download` | `cd ~/storage/downloads` | Open Downloads |
| `back` | `cd ..` | Go to parent folder |
| `location` | `pwd` | Show current location |
| `new myfolder` | `mkdir myfolder` | Create folder |
| `create file.txt` | `touch file.txt` | Create file |
| `copy 1 to Home` | `cp -r SOURCE ~` | Copy selected item |
| `move 1 to Home` | `mv SOURCE ~` | Move selected item |
| `rename 1 newname.txt` | `mv OLD NEW` | Rename selected item |
| `delete 1` | `rm -r SOURCE` | Delete selected item |
| `read 1` | `cat FILE_PATH` | Read text file |
| `help` | `help` | Show EZ commands |
| `exit` | `exit` | Close EZ |

## 2. Normal Termux Commands

These commands can also be used inside EZ.

| Command | Purpose |
|---|---|
| `ls` | List files |
| `cd` | Change directory |
| `pwd` | Show current directory |
| `mkdir` | Create folder |
| `touch` | Create file |
| `cp` | Copy files |
| `mv` | Move or rename |
| `rm` | Delete files |
| `cat` | Read files |
| `grep` | Search text |
| `find` | Find files |
| `chmod` | Change permissions |
| `pkg` | Manage packages |
| `apt` | Package management |
| `git` | Git version control |
| `python` | Run Python |
| `pip` | Install Python packages |
| `curl` | Transfer data |
| `wget` | Download files |
| `tar` | Archive files |
| `unzip` | Extract ZIP files |
| `zip` | Create ZIP files |
| `ssh` | Remote connection |
| `ffmpeg` | Process media |

## 3. Available Places

| Place | Location |
|---|---|
| Home | Termux home directory |
| Termux | Termux home directory |
| Download | Android Downloads |
| Pictures | Android Pictures |
| Documents | Android Documents |
| Movies | Android Movies |
| Music | Android Music |

## 4. Numbered Selection

Use `show` or `locate` to get numbered results.

Example:

    show Download
    go 1

The number refers to the latest listing.

## 5. Important Notes

- EZ commands and normal Termux commands coexist.
- Search is case-insensitive and supports partial names.
- Numbered selections use full file paths.
- Normal shell commands run through a separate process.
- Normal `cd` commands do not permanently change EZ's directory.
- File operations require appropriate Android storage permissions.

## 6. Launch EZ

    cd ~/EZ
    ./ez

