# 02 · Linux

[← All topics](README.md)

### What is Linux?
> "Linux is an open-source operating system built on the Linux kernel. Most servers and cloud instances run it because it's stable, secure, free and easy to automate."

### What is the kernel?
> "The kernel is the core of the OS. It sits between hardware and programs and manages CPU, memory, devices and processes."

### Explain Linux file permissions.
> "Each file has read, write and execute permissions for three groups: owner, group and others. For example, `chmod 754` gives the owner rwx, the group r-x and others r--."

### What is the difference between `chmod` and `chown`?
> "`chmod` changes what can be done with a file (permissions). `chown` changes who owns it (user and group)."

### What is sudo?
> "`sudo` lets a normal user run a single command as root, and every use is logged. It's safer than logging in as root."

### What is a process? How do you find and kill one?
> "A process is a running program with a PID. I find it with `ps -ef | grep name` or `top`, and stop it with `kill PID`, or `kill -9 PID` to force it."

### What is systemd / systemctl?
> "systemd is the service manager on most Linux systems. With `systemctl start|stop|enable|status nginx` I manage services, and `enable` makes them start on boot."

### How do you check disk, memory and CPU?
> "`df -h` for disk space, `du -sh *` for folder sizes, `free -m` for memory, and `top` or `htop` for CPU and processes."

### Where are logs in Linux?
> "Mostly under `/var/log`, like `/var/log/messages`. For systemd services I use `journalctl -u nginx -f`."

### What is an inode?
> "An inode stores a file's metadata (owner, permissions, size, disk location), but not its name. A disk can fill up on inodes with many small files even when `df -h` shows free space, so I check with `df -i`."

### Soft link vs hard link?
> "A soft link is a shortcut that points to a file path and breaks if the file is deleted. A hard link is another name for the same inode, so the data stays while any link exists."

### How do you find which process uses a port?
> "`ss -tulnp | grep 8080` or `netstat -tulnp` shows the process listening on that port."

### What is LVM?
> "Logical Volume Manager lets me resize disks and volumes without repartitioning. For example, on a RHEL EC2 instance I grew `/var` with `growpart` and `lvextend -r`."

---

## Say it with my project

- **Disk:** "On my EKS workstation the RHEL image had a small `/var`, so Docker ran out of space. I grew the partition with `growpart` and the volume with `lvextend -r -L +30G`."
- **Services:** "For RoboShop I created systemd unit files for each microservice so they start on boot and restart on failure, and debugged them with `systemctl status` and `journalctl`."
