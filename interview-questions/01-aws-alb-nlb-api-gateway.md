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

### Explain ALB.
**Say it like this:**
> "An ALB, or Application Load Balancer, works at Layer 7, so it understands web traffic: HTTP and HTTPS. Because it can read the request, it can send it to the right place. For example, `/cart` goes to the cart service and `/user` goes to the user service, or `api.shop.com` goes to the API. It also handles HTTPS with an ACM certificate and can redirect HTTP to HTTPS. In Kubernetes, the AWS Load Balancer Controller creates an ALB from an Ingress. So we use an ALB for websites, microservices and EKS Ingress."

**Short version:** "An ALB is a Layer 7 load balancer for HTTP and HTTPS. It reads the request and routes by path or host. We use it for web apps and EKS Ingress."

### Explain NLB.
**Say it like this:**
> "An NLB, or Network Load Balancer, works at Layer 4, so it only looks at the IP address and port. It doesn't read the request. That's why it's very fast and can handle millions of requests with very low delay. It also gives a static IP, which an ALB can't, and it keeps the client's real IP address. So we use an NLB for databases, gaming, IoT, gRPC and other TCP or UDP apps, or whenever we need a fixed IP."

**Short version:** "An NLB is a Layer 4 load balancer for TCP and UDP. It doesn't read the request, so it's very fast, gives a static IP and keeps the client IP."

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
**Say it like this:**
> "API Gateway is a fully managed front door for APIs. Every request comes to API Gateway first. It checks who the user is, using Cognito, IAM or JWT. It controls how many requests each user can send, using rate limits and API keys. It can also cache responses and check that the request is valid. Then it forwards the request to the backend: usually Lambda, but it can also be an ALB, an NLB or any HTTP service. AWS manages it, so there's no server to run, and we pay per request. So we use it for public APIs, serverless apps, and any API that needs login or limits per user."

**Short version:** "API Gateway is like a security guard in front of my backend. It checks who you are and how many requests you send, then forwards the request to my app or Lambda."

- 🔐 **Checks identity:** Cognito, IAM or JWT login.
- 🚦 **Controls traffic:** rate limits, API keys and usage plans.
- ➡️ **Forwards the request:** to Lambda, a private ALB/NLB or any HTTP backend. You pay per request.

```
 User ─► API Gateway (auth, limits) ─► VPC Link ─► private NLB/ALB ─► EKS pods
```

### Why do you choose API Gateway for Lambda?
**Answer:** "Lambda has no endpoint of its own, so I use API Gateway to give it an HTTPS URL. Both are serverless and pay-per-request, so the cost stays low and it scales automatically. API Gateway also handles auth, API keys and rate limiting before Lambda runs, which protects both the function and the bill."

- **Gives Lambda a URL:** it turns the HTTP request into an event, calls Lambda and returns the response.
- **Both serverless:** no servers, auto scaling, pay per request. An ALB costs money every hour, even with no traffic.
- **Security and limits:** login, API keys and throttling happen before Lambda runs.

```
 User ─► API Gateway (URL, auth, limits) ─► Lambda ─► DynamoDB
```

| Option | When to use |
|---|---|
| **API Gateway** | Public APIs with auth, API keys, rate limits, many routes (most common) |
| **Lambda Function URL** | One simple function, no API keys or rate limits |
| **ALB → Lambda** | Already have an ALB, or very high steady traffic |

> **Tip:** explain any AWS service in this order: **what it is → how it works → key features → when we use it.**
