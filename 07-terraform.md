# 07 · Terraform

[← All topics](README.md)

## ⭐ Very Important (asked in class)

### How do you reduce the length of Terraform code?
**Answer:** Use the right tool for each kind of repeated code.

| Repeated thing | Use |
|---|---|
| Same resource many times | `count` / `for_each` |
| Same nested block (like SG rules) | `dynamic` block |
| Same value many times | `locals` |
| Different values per environment | Variables + `.tfvars` files |
| Same tags on every resource | `default_tags` in the provider |
| Same group of resources | **Modules** |

### Ansible can create EC2 servers. Why use Terraform?
**Answer:** Terraform keeps **state** (a record of what it created). Ansible doesn't.

- Ansible can create things, but can't safely update or delete them.
- Terraform compares the code with what exists.
- It creates, changes or deletes only the difference.

### What is Terraform state?
**Definition:** The `terraform.tfstate` file is Terraform's memory of everything it created.

- Terraform checks it on every `plan`.
- It can contain passwords, so it **never goes to Git**.
- In a team, we keep it in a remote place, like an **S3 bucket**.

### What does declarative mean?
**Definition:** We write the **final result** we want, not the steps.

- Example: "one t3.micro server".
- Terraform works out what to create, change or delete.

### What is a provider?
**Definition:** A plugin that lets Terraform talk to a platform, like AWS, Azure or GitHub.

- `terraform init` downloads it.

### Explain `init`, `plan` and `apply`.
| Command | What it does |
|---|---|
| `terraform init` | Downloads the providers |
| `terraform plan` | Checks the code and shows what will change |
| `terraform apply` | Makes the changes and updates the state |

### Ansible vs Terraform?
| Terraform | Ansible |
|---|---|
| **Creates** infrastructure: servers, networks | **Configures** servers: installs software, copies files |
| Keeps state | No state |
| HCL language | YAML |

We use them together: **Terraform builds, Ansible configures.**

## Other Questions

### What is Terraform?
**Definition:** Terraform is a free Infrastructure as Code tool.

- We write servers, networks and databases in code files.
- Terraform creates them in AWS, Azure or other clouds.

### Where do you keep the state file?
**Answer:** In an S3 bucket with **state locking**.

- Locking means only one person can change things at a time.
- The whole team uses the same state, and it's backed up.

### Resource vs data source?
| `resource` | `data` |
|---|---|
| **Creates** something new | Only **reads** something that exists |
| `resource "aws_instance"` | `data "aws_ami"` (find the newest AMI) |

### What are variables and outputs?
- **Variables** are inputs, so the same code works for dev and prod.
- **Outputs** show results after apply, like the load balancer's address.

### What is a module?
**Definition:** A folder of Terraform code that we can reuse.

- Example: one VPC module used for dev and prod with different values.

### `count` vs `for_each`?
| `count` | `for_each` |
|---|---|
| Copies numbered 0, 1, 2 | Copies by name |
| Removing one can shift the numbers and recreate others | Removing one doesn't touch the others |

### What is drift?
**Definition:** Drift happens when someone changes a resource by hand in the console.

- `terraform plan` shows the difference.
- Then I apply to go back to the code, or I update the code.

### What are workspaces?
**Definition:** Separate state files for the same code, like dev and prod.

- Many teams use separate folders per environment instead, because it's clearer.

### What is `terraform import`?
**Definition:** It adds a resource that was created by hand into Terraform's state, so Terraform can manage it.

### What are provisioners?
**Definition:** They run commands on a server when Terraform creates it.

- They're a last option; it's better to use user data or Ansible.

### How do you recreate one resource?
**Answer:** `terraform apply -replace=aws_instance.web` deletes and creates that one resource again.

---

## Say it with my project

- "I wrote Terraform for an EKS cluster in my k8s-eks-projects repo: VPC, subnets, a bastion host and node groups in separate files, with values in `terraform.tfvars` and outputs for the cluster details."
