# 06 · AWS

[← All topics](README.md)

## ⭐ Very Important (asked in class)

### How do you send internet traffic to apps in a private subnet?
**Answer:** We never open the private servers to the internet. A load balancer in the public subnet forwards the traffic.

- Put an **ALB** (load balancer) in the public subnets and add the private servers to its **target group**.
- The app's security group allows traffic **only from the ALB**; the database allows traffic **only from the app**.
- Private servers go out to the internet, for updates, through a **NAT gateway**.

```
 User ─► ALB (public subnet) ─► App (private subnet) ─► DB (private subnet)
```

### Why put apps in private subnets at all?
**Answer:** Users need the app, not the servers.

- Private servers can't be reached or scanned from the internet.
- Only the load balancer is public.
- There we add HTTPS, a firewall (WAF) and logs.

### How do you connect to a server in a private subnet?
**Answer:** Through a **bastion host** (a jump server) in the public subnet.

- The bastion allows SSH only from our office IP.
- Private servers allow SSH only from the bastion.
- Command: `ssh -J ec2-user@bastion ec2-user@private-ip`.
- Many teams now use **SSM Session Manager** instead: no SSH port, no keys, just IAM access.

## Other Questions

### What is EC2?
**Definition:** EC2 gives us virtual servers in AWS.

- We choose the operating system (**AMI**) and the size (**instance type**).
- We add a disk, a firewall (**security group**) and a **key pair** to log in.

### On-Demand vs Reserved vs Spot?
| On-Demand | Reserved / Savings Plans | Spot |
|---|---|---|
| Full price | Up to about 70% cheaper | Up to 90% cheaper |
| No promise, stop any time | Promise to use it for 1–3 years | AWS can take it back with 2 minutes' warning |

### What is a VPC?
**Definition:** A VPC is our own private network in AWS.

- We give it an IP range, like `10.0.0.0/16`.
- We divide it into smaller networks called **subnets**.

### Public subnet vs private subnet?
| Public subnet | Private subnet |
|---|---|
| Has a route to the **Internet Gateway** | No direct internet access |
| Load balancers, bastion hosts | Apps and databases |

### Internet Gateway vs NAT Gateway?
| Internet Gateway | NAT Gateway |
|---|---|
| Traffic goes **in and out** | Traffic goes **out only** |
| For public subnets | For private subnets (updates, downloads) |

### Security Group vs NACL?
| Security Group | NACL |
|---|---|
| Firewall on each **server** | Firewall on the whole **subnet** |
| Only "allow" rules | "Allow" and "deny" rules |
| Remembers connections: replies are allowed automatically | Doesn't remember: needs rules for both directions |

### What is IAM?
**Definition:** IAM controls **who** can do **what** in AWS.

- It uses users, groups, roles and policies.
- Rule: give only the permissions that are needed (**least privilege**).

### IAM user vs IAM role?
| IAM user | IAM role |
|---|---|
| For a person | For a service: EC2, Lambda, a Kubernetes pod |
| Long-term password or keys | Short-term keys that change automatically |

### What is S3?
**Definition:** S3 stores files (objects) in buckets.

- Used for backups, logs, images and static websites.
- It almost never loses data.

### What types of load balancers does AWS have?
| ALB | NLB | Classic |
|---|---|---|
| HTTP, routes by path like `/api` | TCP, very fast | The old type |

### What is Auto Scaling?
**Definition:** An Auto Scaling Group adds or removes servers automatically.

- Adds servers when traffic is high, removes them when it's low.
- Replaces broken servers.

### What is Route 53?
**Definition:** AWS's DNS service. It connects our domain name to our load balancer or server.

### What is CloudWatch?
**Definition:** AWS's monitoring service.

- Collects metrics and logs.
- Shows dashboards and sends alarms.

### What is AWS Secrets Manager?
**Definition:** A service that stores passwords and keys safely, encrypted.

- Access is controlled with IAM.
- It can change (rotate) passwords automatically.

### What is EKS?
**Definition:** EKS is Kubernetes managed by AWS.

- AWS runs the **control plane** (the brain of the cluster).
- We run our apps on the **worker nodes**.

---

## Say it with my project

- **Network:** "I built a setup with the load balancer in public subnets, apps and databases in private subnets, and SSH through a bastion host."
- **IAM role:** "My Ansible server reads RoboShop passwords from Secrets Manager using an IAM role. There are no access keys on the server."
- **Spot:** "I ran my EKS practice clusters on Spot nodes to keep costs low. If AWS takes a node back, Kubernetes moves the pods to another node."
