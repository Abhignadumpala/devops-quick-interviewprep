# 17 · Disaster Recovery & Cloud Migration

[← All topics](README.md)

## ⭐ Very Important (asked in class)

### Explain the 4 DR strategies.
**Definition:** Disaster Recovery (DR) is the plan to bring the app back when a whole region or data center fails.

| Strategy | What we keep ready | Recovery speed | Cost |
|---|---|---|---|
| **Backup & Restore** | Only backups; rebuild after the disaster | Slow (hours) | Low |
| **Pilot Light** | Small core parts ready, like a database copy | Medium | Medium |
| **Warm Standby** | A smaller working copy of the app; scale it up | Fast (minutes) | High |
| **Active-Active** | Both regions serve users all the time | Very fast (almost none) | Very high |

Faster recovery = higher cost.

### How do you choose a DR strategy?
**Answer:** Start from what the business needs, then the budget.

- **RTO:** how long can the app be down?
- **RPO:** how much data can we lose?
- Choose the **cheapest** strategy that meets both targets.
- Don't choose one just because it sounds impressive.

### What are the 6 R's of migration?
**Definition:** 6 ways to move an app to the cloud.

| R | Meaning |
|---|---|
| **Rehost** | Move as it is ("lift and shift") |
| **Replatform** | Move with small upgrades, like a managed database |
| **Refactor** | Rebuild for the cloud, like microservices on Kubernetes |
| **Repurchase** | Switch to a SaaS product |
| **Retire** | Turn it off; it's not needed |
| **Retain** | Keep it where it is for now |

AWS now lists 7: + **Relocate** (move VMware to AWS as it is).

### Rehost vs Replatform vs Refactor?
| Rehost | Replatform | Refactor |
|---|---|---|
| Move as it is | Move + small upgrades | Redesign for the cloud |
| Fastest | Medium | Slowest, most benefit |
| EC2 instead of the old server | RDS instead of our own MySQL | Microservices on EKS |

## Other Questions

### What are RTO and RPO?
| RTO | RPO |
|---|---|
| Recovery **Time** Objective | Recovery **Point** Objective |
| How long the app can be down | How much data we can lose (in time) |
| Example: 1 hour | Example: 15 minutes |

### Backup vs replication?
| Backup | Replication |
|---|---|
| A copy saved at a point in time | A live copy that is always updated |
| Protects against deletes and mistakes | Protects against a server or region failing |
| Restore takes time | Switch over quickly |

### High availability vs disaster recovery?
| High availability | Disaster recovery |
|---|---|
| Keeps the app running when **one server or AZ** fails | Brings the app back when a **whole region** fails |
| Many AZs, load balancer, Auto Scaling | Backups, a second region |

---

## Say it with my project

- "In my notes I compared the 4 DR strategies and the 6 R's. When asked, I always start from the business RTO and RPO, then pick the cheapest strategy that meets them."
