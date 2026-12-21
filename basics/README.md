# basics

This directory contains the first shell scripts of the project.
Each script is written in Bash, starts with `#!/bin/bash`, and is executable.

## Scripts

| File | Description |
|------|-------------|
| `0-current_working_directory` | Prints the absolute path name of the current working directory (uses `pwd`). |
| `1-listit` | Displays the contents list of the current directory (uses `ls`). |
| `2-bring_me_home` | Changes the working directory to the user's home directory (uses `cd`). |
| `3-listfiles` | Displays the contents of the current directory in a long format (uses `ls -l`). |
| `4-listmorefiles` | Displays the contents of the current directory, including hidden files, in a long format (uses `ls -la`). |
| `5-listfilesdigitonly` | Displays the contents of the current directory in a long format, including hidden files, with user and group IDs shown numerically (uses `ls -lan`). |
| `6-firstdirectory` | Creates a directory named `my_first_directory` in the `/tmp/` directory (uses `mkdir`). |
| `7-movethatfile` | Moves the file `betty` from `/tmp/` to `/tmp/my_first_directory` (uses `mv`). |
| `8-firstdelete` | Deletes the file `betty` located in `/tmp/my_first_directory` (uses `rm`). |
| `9-firstdirdeletion` | Deletes the directory `my_first_directory` in the `/tmp` directory (uses `rmdir`). |
| `10-back` | Changes the working directory to the previous one (uses `cd -`). |
| `11-lists` | Lists all files, including hidden ones, in the current directory, its parent and `/boot`, in long format (uses `ls -la`). |
| `12-file_type` | Prints the type of the file named `iamafile` located in `/tmp` (uses `file`). |
| `13-symbolic_link` | Creates a symbolic link to `/bin/ls` named `__ls__` in the current working directory (uses `ln -s`). |
| `14-copy_html` | Copies all the HTML files from the current directory to its parent, only if they do not exist there or are newer (uses `cp -u`). |
| `15-lets_move` | Moves all files beginning with an uppercase letter to the directory `/tmp/u` (uses `mv`). |
| `16-clean_emacs` | Deletes all files in the current working directory that end with the character `~` (uses `rm`). |
| `17-tree` | Creates the directories `welcome/`, `welcome/to/` and `welcome/to/school` in the current directory (uses `mkdir -p`). |

## Usage

Run the scripts from this directory:

    ./0-current_working_directory
    ./1-listit
    source ./2-bring_me_home
    ./3-listfiles
    ./4-listmorefiles
    ./5-listfilesdigitonly
    ./6-firstdirectory
    ./7-movethatfile
    ./8-firstdelete
    ./9-firstdirdeletion
    source ./10-back
    ./11-lists
    ./12-file_type
    ./13-symbolic_link
    ./14-copy_html
    ./15-lets_move
    ./16-clean_emacs
    ./17-tree
