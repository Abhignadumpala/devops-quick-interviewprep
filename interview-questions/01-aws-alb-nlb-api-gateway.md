# 01 · AWS: ALB vs NLB vs API Gateway

[← Interview questions](README.md) · [← All topics](../README.md)

## ⭐ Very Important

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
