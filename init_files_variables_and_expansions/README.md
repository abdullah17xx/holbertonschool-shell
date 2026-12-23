# init_files_variables_and_expansions

This directory contains shell scripts about init files, variables and expansions.

## Scripts

| File | Description |
|------|-------------|
| `0-alias` | Creates an alias named `ls` with the value `rm -f *` (uses `alias`). |
| `1-hello_you` | Prints `hello user`, where user is the current Linux user (uses `echo` and `$USER`). |
| `2-path` | Adds `/action` to the end of the `PATH` (uses `export`). |
| `3-paths` | Counts the number of directories in the `PATH` (uses `tr` and `grep -c`). |
| `4-global_variables` | Lists the environment variables (uses `printenv`). |
| `5-local_variables` | Lists all local variables, environment variables and functions (uses `set`). |
| `6-create_local_variable` | Creates a new local variable named `BEST` with the value `School`. |
| `6-create_local_variable` | Creates a new local variable named `BEST` with the value `School`. |
| `7-create_global_variable` | Creates a new global variable named `BEST` with the value `School` (uses `export`). |
| `8-true_knowledge` | Prints the result of the addition of 128 with the value stored in the environment variable `TRUEKNOWLEDGE` (uses arithmetic expansion). |
| `9-divide_and_rule` | Prints the result of `POWER` divided by `DIVIDE` (uses arithmetic expansion). |
| `10-love_exponent_breath` | Displays the result of `BREATH` to the power `LOVE` (uses arithmetic expansion). |
| `11-binary_to_decimal` | Converts the number in base 2 stored in `BINARY` to base 10 (uses arithmetic expansion). |
| `12-combinations` | Prints all possible combinations of two lowercase letters, except `oo`, in alphabetical order (uses brace expansion, `printf` and `grep -v`). |
| `13-print_float` | Prints the number stored in `NUM` with two decimal places (uses `printf`). |
| `14-decimal_to_hexadecimal` | Converts the number in base 10 stored in `DECIMAL` to base 16 (uses `printf`). |
