# EZ Command Language

A custom command layer for Termux.
EZ adds convenient commands while keeping native Termux commands unchanged.

## EZ Commands

| Command | Purpose |
|---|---|
| `ez help` | Show available commands |
| `show` | List current folder |
| `show Download` | List Downloads |
| `locate git` | Search files and folders |
| `go 1` | Enter a numbered folder |
| `go Download` | Enter Downloads |
| `back` | Go to parent folder |
| `location` | Show current directory |
| `new myfolder` | Create a folder |
| `create file.txt` | Create a file |
| `open 1` | Open a file |
| `details 1` | Show file details |
| `copy 1 to Home` | Copy an item |
| `move 1 to Home` | Move an item |
| `rename 1 newname.txt` | Rename an item |
| `delete 1` | Delete an item with confirmation |
| `read 1` | Read a text file |
| `project` | Detect current project |
| `build` | Build current project |
| `run` | Run current project |
| `test` | Test current project |
| `clone URL` | Clone a Git repository |
| `status` | Git status |
| `commit MESSAGE` | Commit changes |
| `push` | Push Git changes |
| `pull` | Pull Git changes |
| `repos` | Find Git repositories |
| `install PACKAGE` | Install a Termux package |
| `remove PACKAGE` | Remove a Termux package |
| `search PACKAGE` | Search Termux packages |
| `update` | Update package lists |
| `upgrade` | Upgrade packages |
| `packages` | List installed packages |
| `external on/off/status` | Manage external app access |

## Native Termux Commands

Normal commands such as `ls`, `cd`, `git`, `python`, `npm`, `pkg`, and `ffmpeg` continue to work directly in Termux.

EZ does not replace native commands.

## Available Places

| Place | Location |
|---|---|
| Home | Termux home directory |
| Termux | Termux home directory |
| Download | Android Downloads |
| Pictures | Android Pictures |
| Documents | Android Documents |
| Movies | Android Movies |
| Music | Android Music |

## Numbered Selection

Use `show` or `locate` to create numbered results.

Example:

    show Download
    go 1

The number refers to the latest saved selection.

## Important Notes

- EZ commands work alongside native Termux commands.
- `go` and `back` are Bash functions.
- File deletion requires explicit confirmation.
- Important directories are protected from EZ deletion.
- Project commands support Android, JavaScript, Python, PHP, Rust and Go projects.
- Android shared-storage access requires appropriate Termux permissions.

## Launch

    ez help

## Installation

### First-time installation

Copy and paste this entire block into Termux:

```bash
pkg update
pkg install gnupg curl
mkdir -p $PREFIX/etc/apt/keyrings
curl -fsSL https://hansolo1999.github.io/EZ-command-/apt/ez-repo-public.asc | gpg --dearmor > $PREFIX/etc/apt/keyrings/ez-repo.gpg
echo "deb [signed-by=$PREFIX/etc/apt/keyrings/ez-repo.gpg] https://hansolo1999.github.io/EZ-command-/apt stable main" > $PREFIX/etc/apt/sources.list.d/ez.list
pkg update
pkg install ez
```

### Future installations

```bash
pkg install ez
```

### Update EZ

```bash
pkg update && pkg upgrade ez
```
