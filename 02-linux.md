# 02 · Linux

[← All topics](README.md)

## ⭐ Very Important (asked in class)

### Tell me about a problem you had with a cron job.
**Answer:** My script worked from cron on the dev server, but on prod it failed with `command not found`.

- **Cause:** cron uses a very short PATH (the list of folders where Linux looks for commands). On dev, someone had added `/usr/local/bin`; on prod they had not.
- **Fix:** I called the command with its full path, `/usr/local/bin/archive`, and wrote the full PATH at the top of the script: `PATH=/usr/bin:/bin:/usr/local/bin`.
- **Lesson:** "works on dev" doesn't mean "works on prod". Always check cron's environment.

### We have Prometheus. Why write monitoring shell scripts?
**Answer:** Some servers don't allow new tools to be installed.

- Old servers and high-security servers, like in banks, often allow only the built-in commands.
- bash, `df`, `free` and `awk` are already there.
- So a shell script can check disk, CPU and memory and send alerts.

### How do you send an alert when disk usage is above 80%?
**Answer:** A shell script that checks every disk and emails the full ones.

1. Read the `df -hT` output line by line in a `while` loop.
2. Take the **Use%** column with `awk` and remove the `%`.
3. If it's 80 or more, add that disk to a message.
4. If the message isn't empty, send it by email.
5. Run the script every day with cron.

## Other Questions

### What is Linux?
**Definition:** Linux is a free, open-source operating system.

- Most servers and cloud machines run Linux.
- It's stable, safe and easy to automate.

### What is the kernel?
**Definition:** The kernel is the heart of the operating system. It connects programs to the hardware.

- It manages the CPU, memory, disks and running programs.
- Containers share the server's kernel.

### Explain Linux file permissions.
**Definition:** Every file has 3 permissions for 3 groups of people.

- Permissions: **read (r = 4)**, **write (w = 2)**, **execute (x = 1)**.
- Groups: **owner**, **group**, **others**.
- Example: `chmod 754 file` means the owner can do everything (7), the group can read and run (5), and others can only read (4).

### `chmod` vs `chown`?
| `chmod` | `chown` |
|---|---|
| Changes **what** people can do (permissions) | Changes **who** owns the file |
| `chmod 755 script.sh` | `chown roboshop:roboshop /app` |

### What is sudo?
**Definition:** `sudo` lets a normal user run one command as root (the admin).

- It's safer than logging in as root.
- Every use is written in a log.

### What is a process? How do you stop one?
**Definition:** A process is a program that is running. Each one has a number called a **PID**.

- Find it: `ps -ef | grep name` or `top`.
- Stop it: `kill PID`.
- Force stop: `kill -9 PID`.

### What is systemctl?
**Definition:** `systemctl` is the command to manage services (programs that run in the background).

- `systemctl start nginx` / `stop` / `restart` / `status`.
- `systemctl enable nginx` starts it automatically when the server boots.

### How do you check disk, memory and CPU?
| Check | Command |
|---|---|
| Free disk space | `df -h` |
| Folder sizes | `du -sh *` |
| Memory | `free -m` |
| CPU and busy programs | `top` |

### Where are logs in Linux?
**Answer:** Most logs are in the `/var/log` folder.

- System logs: `/var/log/messages`.
- A service's live logs: `journalctl -u nginx -f`.

### What is an inode?
**Definition:** An inode stores the details of a file: owner, permissions, size and where the data is on disk. It doesn't store the name.

- Every file uses one inode.
- Millions of small files can use up all the inodes, even when the disk still has space.
- Check with `df -i`.

### Soft link vs hard link?
| Soft link | Hard link |
|---|---|
| A shortcut to the file's **path** | A second **name** for the same data |
| Breaks if the file is deleted | Data stays until every name is deleted |
| `ln -s file link` | `ln file link` |

### How do you find which program is using a port?
**Answer:** `ss -tulnp | grep 8080` shows which program is listening on port 8080.

### What is LVM?
**Definition:** LVM (Logical Volume Manager) lets us make disks and folders bigger without rebuilding them.

- Example: grow the partition with `growpart`, then grow the volume with `lvextend -r`.

### How do you debug a cron job?
1. Check the cron log: `/var/log/cron`.
2. Use full paths for commands, or set PATH in the script.
3. Send the output to a log file to see the errors.

---

## Say it with my project

- **Disk:** "On my EKS workstation the `/var` folder was too small for Docker images. I made it bigger with `growpart` and `lvextend -r -L +30G`."
- **Services:** "For RoboShop I made a systemd service for each microservice, so it starts on boot. I fixed problems with `systemctl status` and `journalctl`."
