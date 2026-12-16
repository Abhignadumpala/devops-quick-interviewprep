# 08 · Ansible

[← All topics](README.md)

## ⭐ Very Important (asked in class)

### The same variable is set in many places. Which value does Ansible use?
**Answer:** Ansible follows an order of preference. The command line always wins.

From highest to lowest:
1. Command line `-e`
2. Task `vars`
3. `vars_files`
4. `vars_prompt`
5. Play `vars`
6. Inventory group vars

### How do you run only some tasks in a playbook?
**Answer:** With **tags**.

- Add `tags:` to the tasks.
- Run `ansible-playbook file.yml --tags name`.
- `--skip-tags` skips them; `--list-tags` shows all tags.

### How do you store passwords safely in Ansible?
**Answer:** Encrypt them with **Ansible Vault**.

- `ansible-vault create` or `ansible-vault encrypt` makes an encrypted file.
- The encrypted file can go to Git.
- Give the vault password at run time: `--ask-vault-pass` or a password file that is never in Git.

### What are handlers?
**Definition:** Tasks that run only when another task **notifies** them.

- A task notifies only when it **changed** something.
- Example: restart nginx only if its config file changed.
- So there's no restart, and no downtime, when nothing changed.

### How does Ansible get the vault password in a pipeline?
**Answer:** Nobody is there to type it, so the pipeline uses a password file.

- The pipeline writes the file at run time from a CI secret or AWS Secrets Manager.
- The file is never stored in the repo.

### `include_role` vs `import_role`?
| `import_role` | `include_role` |
|---|---|
| **Static:** loaded before the play starts | **Dynamic:** loaded when Ansible reaches it |
| `when` and `tags` are copied to every task | Works with loops and conditions |

### `forks` vs `serial`?
| `forks` | `serial` |
|---|---|
| How many servers run the same task **at the same time** | How many servers run the **whole play** before the next group |
| For speed (default 5) | For rolling updates |

### What is a dynamic inventory and why do we need it?
**Definition:** A server list built at run time by asking AWS.

- With Auto Scaling, servers come and go and IPs change.
- A written list (`inventory.ini`) is always out of date.
- The `aws_ec2` plugin finds the running servers by tag.

### How does the AWS dynamic inventory choose servers?
1. Look in the **region**.
2. Keep only **running** servers.
3. Filter by **tag**, like `Name = roboshop-frontend`.
4. Use their **private IPs**.

### How do you manage secrets in Ansible?
- **Ansible Vault** for encrypted files in Git.
- Or better, **AWS Secrets Manager**, read at run time with a lookup.

## Other Questions

### What is Ansible?
**Definition:** Ansible is a free tool to set up and manage many servers at once.

- It connects to servers with **SSH**.
- Tasks are written in YAML files called **playbooks**.

### Why Ansible instead of shell scripts?
- Tasks are safe to run many times.
- Runs on many servers at the same time.
- Better error handling.
- Roles make the code easy to reuse.

### What does agentless mean?
**Definition:** We don't install any software on the servers we manage.

- Ansible only needs **SSH** and **Python** on them.

### What is an inventory?
**Definition:** The list of servers Ansible manages, in groups like `[web]` and `[db]`.

### What is a playbook?
**Definition:** A YAML file that says **which servers** to use and **which tasks** to run on them.

### What is a module?
**Definition:** A ready-made task.

- Examples: `dnf` (install packages), `copy`, `template`, `service`, `user`.

### What is idempotency?
**Definition:** If the server is already correct, running the playbook again changes nothing.

- Tasks show `ok`, not `changed`.

### What are roles?
**Definition:** A fixed folder structure for one job: tasks, handlers, templates, files, vars.

- Example: one role for each microservice, plus one common role.

### What are facts?
**Definition:** Information Ansible collects from each server at the start.

- Examples: OS, IP address, memory.
- We use them as variables, like `ansible_distribution`.

### How do you make Ansible faster?
- Increase `forks`.
- Turn off fact gathering when not needed.
- Turn on `pipelining`.
- Use `async` for long tasks.

---

## Say it with my project

- **Shell → Ansible:** "I moved RoboShop from shell scripts to Ansible: first one playbook per service, then roles with a common role and handlers."
- **Secrets journey:** "In V1, passwords were written in plain text in group_vars. In V2 I used Ansible Vault, but editing, encrypting again and sharing the vault password was painful. So I moved to AWS Secrets Manager with an IAM role, and secret management became easy."
- **Dynamic inventory:** "I used the `aws_ec2` plugin to find servers by tag instead of writing IP addresses by hand."
