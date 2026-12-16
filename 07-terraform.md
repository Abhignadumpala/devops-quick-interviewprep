# 07 · Terraform

[← All topics](README.md)

### What is Terraform?
> "Terraform is an open-source IaC tool by HashiCorp. I describe infrastructure in HCL files, and Terraform creates, changes or destroys it to match, across AWS, Azure, GCP and more."

### Terraform workflow?
> "`terraform init` downloads providers, `plan` shows what will change, `apply` makes the changes, and `destroy` removes everything."

### What is the state file?
> "`terraform.tfstate` maps my code to the real resources Terraform created. Terraform compares the code, the state and the real world to decide what to change."

### Where do you keep the state file and why?
> "In a remote backend, like an S3 bucket with state locking (DynamoDB, or S3 native locking), never in Git. That way the team shares one state, it's backed up, and two people can't apply at the same time."

### What is a provider?
> "A plugin that lets Terraform talk to an API, like `aws`, `kubernetes` or `helm`."

### Resource vs data source?
> "A `resource` creates and manages something. A `data` source only reads something that already exists, like the latest AMI ID or an existing VPC."

### What are variables and outputs?
> "Variables are inputs that make code reusable across environments. Outputs print or export values, like a load balancer DNS name, to the user or to other modules."

### What is a module?
> "A reusable folder of Terraform code, like a VPC module called for dev and prod with different variables. Modules reduce repeated code."

### How do you reduce the length of Terraform code?
> "Use modules, variables and locals, plus `count` or `for_each` loops and `dynamic` blocks, instead of copying resources."

### `count` vs `for_each`?
> "`count` creates N copies indexed by number. `for_each` loops over a map or set by key, so removing one item doesn't shift and recreate the others."

### What is drift and how do you handle it?
> "Drift is when someone changes a resource outside Terraform. `terraform plan` shows it, and `apply` brings it back to the code, or I update the code to match."

### What are workspaces?
> "Separate state files from the same code, for example dev and prod. Many teams prefer separate folders or repos per environment for clearer isolation."

### What is `terraform import`?
> "It brings an existing, manually created resource under Terraform management by adding it to the state."

### What are provisioners? Should you use them?
> "`local-exec` and `remote-exec` run commands during create. They're a last resort; it's better to use user data, Ansible or pre-built images."

### What is `terraform taint` / `-replace`?
> "It forces Terraform to destroy and recreate one resource on the next apply: `terraform apply -replace=aws_instance.web`."

---

## Say it with my project

- "I wrote Terraform for an EKS cluster in my k8s-eks-projects repo: VPC, subnets, a bastion host and node groups split into separate files, with values in `terraform.tfvars` and outputs for the cluster details."
