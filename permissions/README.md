# permissions

This directory contains shell scripts about users and file permissions.

## Scripts

| File | Description |
|------|-------------|
| `0-iam_betty` | Switches the current user to the user `betty` (uses `su`). |
| `1-who_am_i` | Prints the effective username of the current user (uses `whoami`). |
| `2-groups` | Prints all the groups the current user is part of (uses `groups`). |
| `3-new_owner` | Changes the owner of the file `hello` to the user `betty` (uses `chown`). |
| `4-empty` | Creates an empty file called `hello` (uses `touch`). |
| `5-execute` | Adds execute permission to the owner of the file `hello` (uses `chmod u+x`). |
| `6-multiple_permissions` | Adds execute permission to the owner and the group owner, and read permission to other users, to the file `hello` (uses `chmod ug+x,o+r`). |
| `7-everybody` | Adds execute permission to the owner, the group owner and the other users, to the file `hello` (uses `chmod a+x`). |
| `8-James_Bond` | Sets the permissions of the file `hello`: no permission for the owner and the group, all permissions for other users (uses `chmod 007`). |
| `9-John_Doe` | Sets the mode of the file `hello` to `-rwxr-x-wx` (uses `chmod 753`). |
| `10-mirror_permissions` | Sets the mode of the file `hello` the same as the mode of `olleh` (uses `chmod --reference`). |
| `11-directories_permissions` | Adds execute permission to all subdirectories of the current directory for the owner, the group owner and all other users, without changing regular files (uses `chmod a+x */`). |
| `12-directory_permissions` | Creates a directory called `my_dir` with permissions 751 in the working directory (uses `mkdir -m 751`). |
| `13-change_group` | Changes the group owner to `school` for the file `hello` (uses `chgrp`). |
| `14-change_owner_and_group` | Changes the owner to `vincent` and the group owner to `staff` for all the files and directories in the working directory (uses `chown`). |
| `15-symbolic_link_permissions` | Changes the owner and the group owner of the symbolic link `_hello` to `vincent` and `staff` respectively (uses `chown -h`). |
| `16-if_only` | Changes the owner of the file `hello` to `vincent` only if it is owned by the user `guillaume` (uses `chown --from`). |
