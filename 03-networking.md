# 03 · Networking

[← All topics](README.md)

### What is the OSI model?
> "A 7-layer model of how data moves over a network: Physical, Data Link, Network, Transport, Session, Presentation, Application. In DevOps I mostly work at layer 3 (IP), layer 4 (TCP/UDP ports) and layer 7 (HTTP)."

### TCP vs UDP?
> "TCP is connection-based and reliable: it confirms delivery and keeps order, as used by HTTP and SSH. UDP is connectionless and faster with no delivery check, as used by DNS and video streaming."

### What is DNS?
> "DNS translates names like `google.com` into IP addresses. The browser asks a resolver, which asks the root, TLD and authoritative servers, then caches the answer for the TTL."

### What happens when you type a URL in the browser?
> "DNS resolves the name to an IP, the browser opens a TCP connection, does a TLS handshake for HTTPS, sends an HTTP request, and the server, often behind a load balancer, returns the response that the browser renders."

### HTTP vs HTTPS?
> "HTTPS is HTTP encrypted with TLS, on port 443 instead of 80. It protects data in transit and proves the server's identity with a certificate."

### Common ports you should know?
> "22 SSH, 80 HTTP, 443 HTTPS, 53 DNS, 3306 MySQL, 5432 PostgreSQL, 27017 MongoDB, 6379 Redis, 8080 for apps and Jenkins."

### What is CIDR?
> "CIDR is how we write an IP range. `10.0.0.0/16` means the first 16 bits are fixed, giving 65,536 addresses; `/24` gives 256."

### Private vs public IP?
> "A private IP, like `10.x`, `172.16–31.x` or `192.168.x`, works only inside a network. A public IP is reachable from the internet. Private servers reach the internet through a NAT gateway."

### What is a load balancer?
> "A load balancer spreads incoming traffic across many servers and sends it only to healthy ones. It gives high availability and lets us scale out."

### L4 vs L7 load balancer?
> "L4, like AWS NLB, routes by IP and port and is very fast. L7, like AWS ALB, reads HTTP and can route by path or host, like `/api` to one service and `/` to another."

### Forward proxy vs reverse proxy?
> "A forward proxy sits in front of clients and calls the internet for them. A reverse proxy, like Nginx, sits in front of servers and receives client requests for them."

### How do you troubleshoot "connection refused" vs "timeout"?
> "Refused means the server was reached but nothing is listening on that port, so I check the service and port. Timeout usually means a firewall or security group is dropping traffic, so I check SG, NACL and routes."

---

## Say it with my project

- **Refused vs timeout:** "In RoboShop I debugged service-to-database connections hop by hop with `telnet host 27017`: a timeout points to the security group, while refused points to MongoDB still listening only on `127.0.0.1` (`bindIp`)."
- **Private apps:** "I put the ALB in public subnets and the apps and databases in private subnets, with SSH through a bastion host."
