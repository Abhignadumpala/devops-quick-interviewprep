# 05 · Shell Scripting

[← All topics](README.md)

> The class questions about cron and disk alerts are in [02 · Linux](02-linux.md).

## Questions

### What is shell scripting?
**Definition:** Shell scripting means writing Linux commands in a file, so they run automatically.

- We can use variables, conditions (`if`), loops and functions.
- We use it to install software, take backups and deploy apps.

### What is a shebang?
**Definition:** The first line of a script, like `#!/bin/bash`.

- It tells Linux which program should run the script.

### What is an exit status?
**Definition:** The number a command returns when it finishes.

- `0` means **success**.
- Any other number means it **failed**.
- I check it with `$?`.

### What are special variables?
| Variable | Meaning |
|---|---|
| `$0` | Script name |
| `$1`, `$2` … | Inputs (arguments) |
| `$#` | How many inputs |
| `$@` | All inputs |
| `$?` | Result of the last command |
| `$$` | The script's PID |

### What does `set -e` do?
**Definition:** It stops the script as soon as one command fails.

- Without it, the script continues and can break things.

### How do you check if a script runs as root?
**Answer:** Check `$(id -u)`.

- If it's not `0`, the user is not root.
- Then show an error and stop with `exit 1`.

### What is idempotency in a script?
**Definition:** I can run the script again and again and get the same result, with no errors.

- Check if the user exists before creating it: `id roboshop`.
- Use `mkdir -p`, so it doesn't fail if the folder exists.

### Why use functions?
**Answer:** So we don't repeat the same code.

- Example: one `VALIDATE` function checks if each step passed or failed and prints a message.

### How do you redirect output and errors?
| Symbol | Meaning |
|---|---|
| `>` | Write output to a file (replace) |
| `>>` | Add output to the end of a file |
| `2>` | Write errors to a file |
| `&>>` | Add both output and errors |

### How do you run a script on a schedule?
**Answer:** With cron.

- `crontab -e`, then add a line like `0 2 * * * /opt/backup.sh`.
- This runs the script every day at 2 AM.

### How do you debug a shell script?
**Answer:** Run it with `bash -x script.sh`.

- It prints every command before it runs, so I see where it fails.

### What are the limits of shell scripts?
- Hard to make them safe to run twice.
- Weak error handling.
- They work on one server at a time.
- Hard to maintain when they get big.

That's why we move to **Ansible**.

---

## Say it with my project

- "I automated the full RoboShop setup with shell scripts: one script per service, a common functions file with `VALIDATE`, a root check, logs in `/var/log`, and safe checks before creating users and folders. Then I moved to Ansible because shell scripts didn't scale well."
