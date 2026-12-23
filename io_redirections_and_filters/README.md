# io_redirections_and_filters

This directory contains shell scripts about I/O redirections and filters.

## Scripts

| File | Description |
|------|-------------|
| `0-hello_world` | Prints "Hello, World" followed by a new line to the standard output (uses `echo`). |
| `1-confused_smiley` | Displays a confused smiley `"(Ôo)'` (uses `echo`). |
| `2-hellofile` | Displays the content of the `/etc/passwd` file (uses `cat`). |
| `3-twofiles` | Displays the content of `/etc/passwd` and `/etc/hosts` (uses `cat`). |
| `4-lastlines` | Displays the last 10 lines of `/etc/passwd` (uses `tail`). |
| `5-firstlines` | Displays the first 10 lines of `/etc/passwd` (uses `head`). |
| `6-third_line` | Displays the third line of the file `iacta` (uses `head` and `tail`). |
| `7-file` | Creates a file with a very special name containing the text `Best School` followed by a new line (uses `echo` and redirection). |
| `8-cwd_state` | Writes the result of `ls -la` into the file `ls_cwd_content`, overwriting it if it exists (uses `>`). |
| `9-duplicate_last_line` | Duplicates the last line of the file `iacta` (uses `tail` and `>>`). |
| `10-no_more_js` | Deletes all the regular files with a `.js` extension in the current directory and all its subfolders (uses `find`). |
| `11-directories` | Counts the number of directories and sub-directories in the current directory, including hidden ones but excluding `.` and `..` (uses `find` and `wc`). |
| `12-newest_files` | Displays the 10 newest files in the current directory, one per line, from the newest to the oldest (uses `ls -t` and `head`). |
| `13-unique` | Takes a list of words as input and prints only the words that appear exactly once, sorted (uses `sort` and `uniq -u`). |
| `14-findthatword` | Displays the lines containing the pattern `root` from the file `/etc/passwd` (uses `grep`). |
| `15-countthatword` | Displays the number of lines that contain the pattern `bin` in the file `/etc/passwd` (uses `grep -c`). |
| `16-whatsnext` | Displays lines containing the pattern `root` and 3 lines after them in the file `/etc/passwd` (uses `grep -A`). |
| `17-hidethisword` | Displays all the lines in the file `/etc/passwd` that do not contain the pattern `bin` (uses `grep -v`). |
| `18-letteronly` | Displays all lines of the file `/etc/ssh/sshd_config` starting with a letter, capital letters included (uses `grep`). |
| `19-AZ` | Replaces all characters `A` and `c` from the input with `Z` and `e` respectively (uses `tr`). |
| `20-hiago` | Removes all letters `c` and `C` from the input (uses `tr -d`). |
| `21-reverse` | Reverses its input (uses `rev`). |
| `22-users_and_homes` | Displays all users and their home directories, sorted by users, based on `/etc/passwd` (uses `cut` and `sort`). |
