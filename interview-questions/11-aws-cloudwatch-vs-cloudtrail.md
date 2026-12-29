# 11 · AWS: CloudWatch vs CloudTrail

[← Interview questions](README.md) · [← All topics](../README.md)

## ⭐ Very Important

### What is the difference between CloudWatch and CloudTrail?

> "Both are AWS services, but they solve different problems.
>
> **CloudWatch is for monitoring.** It collects metrics and logs, and it can trigger alarms. For example, if EC2 CPU goes above 80%, CloudWatch can send me an alert through SNS.
>
> **CloudTrail is for auditing.** It records the API calls made in the account: who did it, what they did, when, and from which IP. For example, if someone deletes a security group rule, I can find out who did it in CloudTrail.
>
> So if an application goes down, I check CloudWatch first to see what is failing. If I suspect someone changed something, I check CloudTrail to see who changed it.
>
> In short, CloudWatch tells me **what is happening**, and CloudTrail tells me **who did it**."
