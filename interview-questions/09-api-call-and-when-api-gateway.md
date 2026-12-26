# 09 · What is an API call? Do we use API Gateway for everything?

[← Interview questions](README.md) · [← All topics](../README.md)

## ⚡ Short version (quick revision)

**What is an API call?** An API lets one program talk to another. An **API call** is one request and its response: the app asks the server for data or an action, and gets an answer back, usually as JSON.

```
 App ──► GET /cart ──► Server
     ◄── 200 OK + JSON ◄──
```

- **Method:** GET (read), POST (create), PUT (update), DELETE (remove)
- **Status code:** 200 OK, 401 not logged in, 404 not found, 500 server error
- **DevOps examples:** `kubectl get pods`, `aws s3 ls`, `terraform apply` are all API calls

**Do we use API Gateway for everything?** No.
- **API Gateway** → Lambda / serverless and public APIs that need login and rate limits
- **ALB + Ingress** → apps on EKS
- **NLB** → TCP/UDP apps
- **ClusterIP Service** → calls between services inside the cluster

> "An API call is a request from a client to a server that returns a response. API Gateway is used for serverless and public APIs, but EKS apps usually use an ALB with Ingress, and internal calls go through Kubernetes Services."

---

## ⭐ Very Important

### What is an API call?
**Definition:** An **API** is a set of rules that lets one program ask another program for data or an action. An **API call** is one request sent to it, and the response that comes back.

- The client sends a request to a **URL** with a **method** (GET, POST, PUT, DELETE).
- The server does the work and sends back a **response**, usually **JSON**, with a **status code**.
- **Analogy:** in a restaurant, the menu is the API, and the waiter taking your order and bringing food is the API call.

```
 Weather app ──► GET https://api.weather.com/today?city=Lamego   (request)
             ◄── { "temp": 12, "sky": "cloudy" }                 (response)
```

| Part | Example | Meaning |
|---|---|---|
| **URL (endpoint)** | `https://api.shop.com/cart` | Where to send the request |
| **Method** | `GET` read, `POST` create, `PUT` update, `DELETE` remove | What you want to do |
| **Headers** | `Authorization: Bearer <token>` | Extra info, like who you are |
| **Body** | `{ "item": "shoes", "qty": 1 }` | Data you send (POST/PUT) |
| **Status code** | `200` OK, `401` not logged in, `404` not found, `500` server error | Did it work? |

**API calls in DevOps work:**
- `kubectl get pods` → a call to the Kubernetes API server.
- `aws s3 ls`, `boto3`, `terraform apply` → calls to AWS APIs.
- Almost everything in the cloud is an API call underneath.

**One-liner:** "An API call is one request from a client to a server, with a URL, a method and headers, and it returns a response with a status code, usually as JSON."

### Do we use API Gateway for everything nowadays?
**Answer:** No. It's the usual choice for serverless and public APIs, but other setups use other tools.

| Situation | What's commonly used |
|---|---|
| Serverless app (Lambda) | **API Gateway** |
| Public API with login, API keys, rate limits | **API Gateway** |
| Microservices on EKS / containers | **ALB + Ingress** |
| Websites | **CloudFront + ALB** |
| TCP/UDP apps, databases, gaming | **NLB** |
| Service-to-service inside the cluster | **Kubernetes Service (ClusterIP)** or a service mesh |
| One simple Lambda | **Lambda Function URL** |

**Why not everywhere:**
- **Cost per request** gets high at very large traffic. An ALB can be cheaper.
- It adds a **little delay**.
- **Limits:** e.g. a 29-second default timeout for REST APIs, and payload size limits.
- Inside Kubernetes, teams often use an **in-cluster gateway** (Kong, NGINX, Envoy Gateway).

**One-liner:** "API Gateway is the go-to for serverless and public APIs that need auth and rate limiting, but containers on EKS usually use an ALB with Ingress, TCP apps use an NLB, and internal calls go through Kubernetes Services."
