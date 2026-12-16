# 06 · AWS

[← All topics](README.md)

### What is EC2?
> "Elastic Compute Cloud gives virtual servers (instances) on demand. I choose the AMI, instance type, storage, security group and key pair."

### On-Demand vs Reserved vs Spot?
> "On-Demand is full price with no commitment. Reserved or Savings Plans give up to about 70% off for a 1–3 year commitment. Spot is spare capacity at up to 90% off, but AWS can take it back with 2 minutes' notice."

### What is a VPC?
> "A Virtual Private Cloud is my own isolated network in AWS, with a CIDR range like `10.0.0.0/16`, divided into subnets."

### Public vs private subnet?
> "A public subnet has a route to an Internet Gateway, used for load balancers and bastions. A private subnet has no direct internet route; it goes out through a NAT gateway, used for apps and databases."

### Internet Gateway vs NAT Gateway?
> "An IGW allows two-way internet access for public subnets. A NAT gateway lets private instances go out to the internet, for updates, but blocks connections coming in."

### Security Group vs NACL?
> "A security group is a stateful firewall on the instance and has only allow rules. A NACL is a stateless firewall on the subnet, has allow and deny rules, and needs both inbound and outbound rules."

### What is IAM?
> "Identity and Access Management controls who can do what in AWS, using users, groups, roles and policies. I follow least privilege and use roles instead of access keys on servers."

### IAM user vs IAM role?
> "A user has long-term credentials for a person. A role has temporary credentials that a service, like EC2, Lambda or a Kubernetes pod, assumes."

### What is S3?
> "Simple Storage Service is object storage for files, backups, logs and static websites. Data is in buckets, it's 11 nines durable, and it has storage classes for cost."

### What is ELB? Which types?
> "Elastic Load Balancing spreads traffic over targets. ALB is layer 7 (HTTP, path routing), NLB is layer 4 (TCP, very fast), and Classic is the old one."

### What is Auto Scaling?
> "An Auto Scaling Group keeps a minimum number of instances and adds or removes them based on metrics like CPU. It replaces unhealthy instances automatically."

### What is Route 53?
> "AWS's DNS service. It holds records (A, CNAME, alias) and supports routing like weighted, latency and failover."

### What is CloudWatch?
> "AWS's monitoring service: metrics, logs, alarms and dashboards."

### What is AWS Secrets Manager?
> "A service to store secrets like DB passwords, encrypted with KMS, with access controlled by IAM, and automatic rotation."

### What is EKS?
> "Elastic Kubernetes Service is managed Kubernetes. AWS runs and patches the control plane; we run the worker nodes or use managed node groups."

---

## Say it with my project

- **VPC:** "I built a setup with an ALB in public subnets, apps and databases in private subnets, and SSH through a bastion host."
- **IAM role:** "My Ansible server reads RoboShop secrets from Secrets Manager using an IAM role attached to the EC2 instance, with no access keys on the server."
- **Spot:** "I ran my EKS practice clusters on Spot nodes to keep costs low. Kubernetes reschedules pods if AWS takes a node back."
