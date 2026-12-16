# 03 · Networking

[← All topics](README.md)

## Questions

### What is the OSI model?
**Definition:** The OSI model explains how data travels on a network, in 7 layers: from cables (layer 1) to apps (layer 7).

- **Layer 3:** IP addresses (where to go).
- **Layer 4:** ports, TCP and UDP (which program).
- **Layer 7:** HTTP (the web request).

### TCP vs UDP?
| TCP | UDP |
|---|---|
| Reliable: checks every piece of data arrives, in order | Fast: doesn't check |
| HTTP, SSH, databases | DNS, video calls |

### What is DNS?
**Definition:** DNS is the phone book of the internet. It changes a name like `google.com` into an IP address.

- The browser asks a DNS server for the IP.
- The answer is saved (cached) for a while, so the next visit is faster.

### What happens when you type a URL in the browser?
1. **DNS** finds the website's IP address.
2. The browser **connects** to that IP (TCP).
3. For HTTPS, it sets up **encryption** (TLS).
4. It sends the **HTTP request**; the server, often behind a load balancer, sends the page back.
5. The browser **shows** the page.

### HTTP vs HTTPS?
| HTTP | HTTPS |
|---|---|
| Not encrypted | Encrypted with TLS |
| Port 80 | Port 443 |
| Anyone in the middle can read it | Safe; a certificate proves the site is real |

### Which ports should you know?
| Port | Used by |
|---|---|
| 22 | SSH |
| 80 / 443 | HTTP / HTTPS |
| 53 | DNS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 27017 | MongoDB |
| 6379 | Redis |
| 8080 | Many apps, Jenkins |

### What is CIDR?
**Definition:** CIDR is a short way to write a range of IP addresses.

- `10.0.0.0/16` gives about 65,000 addresses.
- `10.0.1.0/24` gives 256 addresses.
- A bigger number after the `/` means a smaller range.

### Private IP vs public IP?
| Private IP | Public IP |
|---|---|
| Works only inside our network | Can be reached from the internet |
| `10.x`, `172.16–31.x`, `192.168.x` | Given by AWS, like `18.206.92.38` |
| Goes out to the internet through a NAT gateway | Reaches the internet directly |

### What is a load balancer?
**Definition:** A load balancer shares incoming traffic between many servers.

- It sends traffic only to **healthy** servers.
- If one server dies, the app still works.
- We can add more servers when traffic grows.

### L4 vs L7 load balancer?
| L4 (AWS NLB) | L7 (AWS ALB) |
|---|---|
| Looks only at the IP and port | Reads the HTTP request |
| Very fast | Can route `/api` to one service and `/` to another |

### Forward proxy vs reverse proxy?
| Forward proxy | Reverse proxy |
|---|---|
| Stands in front of **users** | Stands in front of **servers** |
| Goes to the internet for them | Receives requests for them, like Nginx |

### "Connection refused" vs "connection timed out"?
| Refused | Timed out |
|---|---|
| We reached the server, but nothing listens on that port | Something blocks the traffic |
| Check: is the service running? Right port? | Check: security group, NACL, routes |

---

## Say it with my project

- **Refused vs timeout:** "In RoboShop I checked each connection step by step with `telnet host 27017`. A timeout meant the security group was blocking the port. Refused meant MongoDB was listening only on `127.0.0.1` (its own machine)."
- **Private apps:** "I put the load balancer in public subnets, and the apps and databases in private subnets. I connected to private servers through a bastion host."
