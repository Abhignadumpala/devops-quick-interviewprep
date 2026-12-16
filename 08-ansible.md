# 08 · Ansible

[← All topics](README.md)

### What is Ansible?
> "Ansible is an open-source configuration management and automation tool. It's agentless: it connects over SSH and runs tasks written in YAML playbooks."

### Why Ansible over shell scripts?
> "Ansible modules are idempotent, it runs on many servers in parallel, it has built-in error handling, and roles make the code reusable and readable."

### What is agentless?
> "Nothing needs to be installed on managed nodes except Python and SSH access. The control node pushes the tasks."

### What is an inventory?
> "A list of the servers Ansible manages, grouped like `[web]` and `[db]`. It can be a static file or dynamic, built from AWS EC2 tags with the `aws_ec2` plugin."

### What is a playbook?
> "A YAML file with one or more plays. Each play maps a group of hosts to a list of tasks."

### What is a module?
> "A unit of work Ansible runs, like `dnf`, `copy`, `template`, `service` or `user`. Modules are idempotent: they only change what isn't already correct."

### What is idempotency?
> "Running the playbook again makes no extra changes if the server is already in the right state. Tasks report `ok` instead of `changed`."

### What are roles?
> "A standard folder structure (tasks, handlers, templates, files, vars, defaults) that packages related tasks so they can be reused, like one role per microservice plus a common role."

### What are handlers?
> "Tasks that run only when notified by a change, like restarting nginx only if its config file changed."

### What are facts?
> "System info Ansible collects at the start, like OS, IP and memory, available as variables like `ansible_distribution`."

### What is Ansible Vault?
> "It encrypts sensitive files or values (passwords, keys) so they can be stored in Git. You run with `--ask-vault-pass` or a vault password file."

### `include` vs `import`?
> "`import_tasks` is static: it's processed when the playbook is parsed. `include_tasks` is dynamic: it's processed at run time, so it works with loops and conditions."

### How do you run tasks on only some steps?
> "With tags: `ansible-playbook site.yml --tags nginx`, or skip them with `--skip-tags`."

### How do you speed up Ansible?
> "Increase `forks` for parallelism, turn off fact gathering when not needed, use `pipelining`, and use `async` for long tasks."

---

## Say it with my project

- **Shell → Ansible:** "I moved the RoboShop deployment from shell scripts to Ansible: first one playbook per service, then roles with a common role and handlers."
- **Secrets journey:** "In V1 passwords were hardcoded in group_vars. In V2 I used Ansible Vault, but editing, re-encrypting and sharing the vault password got painful. So I moved to AWS Secrets Manager, read with the `amazon.aws.secretsmanager_secret` lookup through an IAM role, and secret management became easy."
- **Dynamic inventory:** "I used the `aws_ec2` inventory plugin to find servers by tags instead of hardcoding IPs."
