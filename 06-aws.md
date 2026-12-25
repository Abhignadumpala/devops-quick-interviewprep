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

### ALB vs NLB vs API Gateway?
**Answer:** An ALB routes web traffic smartly, an NLB moves any traffic very fast, and API Gateway secures and controls APIs.

| | ALB | NLB | API Gateway |
|---|---|---|---|
| Layer | 7 (HTTP/HTTPS) | 4 (TCP/UDP) | 7 (APIs) |
| Reads the URL? | ✅ Yes | ❌ No | ✅ Yes |
| Speed | Fast | Fastest | Slower (adds checks) |
| Static IP | ❌ | ✅ | ❌ |
| Login / rate limits | Basic | ❌ | ✅ Built in |
| Used for | Websites, microservices, EKS Ingress | Databases, gaming, IoT, fixed IP | Public APIs, Lambda |

### Explain ALB in short.
**Answer:** "An ALB is a Layer 7 load balancer for HTTP and HTTPS. It reads the request, so it routes by path or host, like `/cart` to the cart service. We use it for web apps and as the Ingress in EKS."

- HTTPS with an ACM certificate, and it can redirect HTTP to HTTPS.
- The AWS Load Balancer Controller creates an ALB from a Kubernetes Ingress.

### Explain NLB in short.
**Answer:** "An NLB is a Layer 4 load balancer for TCP and UDP. It doesn't read the request, so it's very fast, gives a static IP and keeps the client IP. We use it for high-performance or non-HTTP apps."

- Handles millions of requests with very low delay.
- Gives a static IP / Elastic IP. An ALB can't.

### Does an NLB work with TCP and UDP?
**Answer:** Yes, both. It only looks at the IP and port, not the content.

| Protocol | Example |
|---|---|
| **TCP** | Databases (MySQL 3306, MongoDB 27017), SSH, gRPC |
| **UDP** | Gaming, video streaming, DNS (53), VoIP |
| **TLS** | Encrypted TCP with an ACM certificate |
| **TCP_UDP** | Same port for both, like DNS on 53 |

- An **ALB** works **only** with HTTP and HTTPS. It can't handle UDP or database traffic.

### What is API Gateway?
**Answer:** "API Gateway is like a security guard in front of my backend. Every request goes to it first. It checks who you are and how many requests you send, then forwards the request to my app or Lambda. AWS manages it, so there's no server to run."

- 🔐 **Checks identity:** Cognito, IAM or JWT login.
- 🚦 **Controls traffic:** rate limits, API keys and usage plans.
- ➡️ **Forwards the request:** to Lambda, a private ALB/NLB or any HTTP backend. You pay per request.

```
 User ─► API Gateway (auth, limits) ─► VPC Link ─► private NLB/ALB ─► EKS pods
```

### EBS vs EFS?
**Answer:** EBS is a disk for one server in one AZ. EFS is a shared folder for many servers across all AZs.

| | EBS | EFS |
|---|---|---|
| Type | Block storage (a disk) | File storage (shared folder, NFS) |
| AZ | **Locked to one AZ** | **Multi-AZ** |
| Who can use it | One EC2 in the **same AZ** | Many EC2s in any AZ |
| Kubernetes access mode | RWO | RWX |

- If a pod uses EBS in `eu-north-1a` and that node dies, the pod can restart only on a node in 1a. With no node there, it stays **Pending**.
- With EFS, the pod can move to any AZ and still see the same data.

### EFS vs NFS?
**Answer:** NFS is a protocol (rules for sharing a folder over the network). EFS is AWS's **managed NFS**: same protocol, but AWS runs the server.

| | NFS (self-managed) | Amazon EFS |
|---|---|---|
| Server | You build it on EC2 and edit `/etc/exports` | No server, AWS runs it |
| Size | Fixed, resize by hand | Grows and shrinks automatically |
| If it fails | Storage is down (one server) | Copied across AZs |
| Cost | Cheaper (only EC2 + disk) | Pay per GB, costs more |
| Port | 2049 | 2049 |

- Labs and on-premises: NFS. Production on AWS: EFS.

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
