# 05 · Shell Scripting

[← All topics](README.md)

### What is shell scripting?
> "Writing Linux commands into a file so they run automatically, with variables, conditions, loops and functions. It's used to automate installs, backups and deployments."

### What is a shebang?
> "The first line, like `#!/bin/bash`, which tells the system which interpreter runs the script."

### What is an exit status?
> "Every command returns a number: `0` means success, anything else means failure. I read it with `$?` and use it to stop or continue the script."

### What are special variables?
> "`$0` is the script name, `$1..$9` are arguments, `$#` is the number of arguments, `$@` is all arguments, `$?` is the last exit status and `$$` is the script's PID."

### What does `set -e` do?
> "It stops the script at the first failing command, so it doesn't continue in a broken state. `set -u` fails on undefined variables, and `set -o pipefail` catches failures inside pipes."

### How do you check if a script runs as root?
> "Check `$(id -u)`: if it isn't `0`, print an error and `exit 1`."

### What is idempotency in scripts?
> "Running the script twice gives the same result without errors. For example, check `id roboshop` before creating the user, or `mkdir -p` instead of `mkdir`."

### Why use functions?
> "To avoid repeating code, like one `VALIDATE` function that checks the exit status and prints success or failure for every step."

### How do you redirect output and errors?
> "`>` writes stdout to a file, `>>` appends, `2>` redirects errors, and `&>>` appends both. I send logs to a log file and keep the screen clean."

### How do you schedule a script?
> "With cron: `crontab -e` and a line like `0 2 * * * /opt/backup.sh` runs it daily at 2 AM."

### How do you debug a shell script?
> "Run it with `bash -x script.sh` to print each command before it runs."

### Limitations of shell scripts?
> "They're hard to make idempotent, they don't handle errors well, run on one server at a time, and are hard to maintain at scale. That's why we move to Ansible."

---

## Say it with my project

- "I automated the full RoboShop setup with shell scripts: one script per service, a common functions file with `VALIDATE`, root checks, logging to `/var/log`, and idempotent user and folder creation. Then I moved it to Ansible because shell wasn't scaling."
