# 13 · Monitoring & Logging

[← All topics](README.md)

### Monitoring vs observability?
> "Monitoring tells you *when* something is wrong, through dashboards and alerts on known metrics. Observability lets you find *why*, using metrics, logs and traces together."

### What are the three pillars of observability?
> "Metrics (numbers over time, like CPU or request rate), logs (event records) and traces (the path of one request across services)."

### What is Prometheus?
> "An open-source monitoring system that pulls (scrapes) metrics from targets over HTTP, stores them as time series, and is queried with PromQL. Alertmanager sends the alerts."

### What is Grafana?
> "A dashboard tool that visualizes data from Prometheus, CloudWatch, Loki and others, and can send alerts."

### What is an exporter?
> "A small service that exposes metrics in Prometheus format, like node exporter for server CPU, memory and disk."

### What is the ELK / EFK stack?
> "Elasticsearch stores and searches logs, Logstash or Fluentd/Fluent Bit collects and ships them, and Kibana shows them. It's centralized logging for all servers and pods."

### What is CloudWatch?
> "AWS's monitoring service: metrics, logs, alarms and dashboards for AWS resources and apps, using the CloudWatch agent or Container Insights for EKS."

### What are the golden signals?
> "Latency, traffic, errors and saturation, the four key things to watch for any service."

### SLI, SLO, SLA?
> "An SLI is a measured value, like 99.95% of requests succeeding. An SLO is the target we set, like 99.9%. An SLA is the contract with customers, with penalties if it's missed."

### What is an error budget?
> "The failure the SLO allows. A 99.9% SLO allows about 43 minutes of downtime a month. If the budget is used up, we slow releases and focus on reliability."

### What makes a good alert?
> "It's actionable, based on user impact (errors, latency) rather than just CPU, has a clear runbook, and doesn't fire so often that people ignore it."

### How do you monitor Kubernetes?
> "kube-prometheus-stack (Prometheus, Grafana, Alertmanager, node exporter, kube-state-metrics), plus Fluent Bit shipping pod logs to ELK or CloudWatch."

---

## Say it with my project

- "While debugging RoboShop services on EC2 I checked `systemctl status` and `journalctl -u <service>` on each server to find the failing hop."
