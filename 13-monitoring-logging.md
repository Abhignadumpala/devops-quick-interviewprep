# 13 · Monitoring, Logging & Observability

[← All topics](README.md)

## ⭐ Very Important (asked in class)

### What problem does OpenTelemetry solve?
**Answer:** In microservices, one request passes through many services. When it's slow, we can't see which service is the problem.

- Example path: frontend → order → payment → inventory → database.
- OpenTelemetry follows each request from start to end with a **trace ID**.
- It shows the time spent in each service, like "payment took 6.5 s of 8 s".
- In one word: **visibility**.

### What is observability? How is it different from monitoring?
**Definition:** Observability is the ability to understand what is happening inside a system from the data it produces: logs, metrics and traces.

| Monitoring | Observability |
|---|---|
| Tells us **what** is wrong | Tells us **why** it's wrong |
| Alerts: CPU above 90%, errors going up | Finds the cause: a slow database query |

### What is OpenTelemetry?
**Definition:** OpenTelemetry (OTel) is a standard, free way to collect traces, metrics and logs from apps.

- It works with any tool (vendor-neutral).
- It gives SDKs, auto-instrumentation and the **Collector**.
- It sends the data to tools like Prometheus, Jaeger or Grafana.

### What are traces, metrics and logs?
| Signal | Tells us | Example |
|---|---|---|
| **Metrics** | **What** is happening, as numbers over time | Request rate, error rate, CPU |
| **Traces** | **Where** the time is spent | The path of one request across services |
| **Logs** | **What happened in detail** | Time, level, service, message |

### Is OpenTelemetry a monitoring dashboard?
**Answer:** No. It only collects and sends the data.

- Other tools store it, show it and send alerts: Prometheus, Grafana, Jaeger, Tempo, Loki.

### What is the OpenTelemetry flow?
1. **Instrument** the app (SDK or auto-instrumentation).
2. **Collect** the data (the Collector receives it, using OTLP).
3. **Process** it (batch, sample, add Kubernetes info, remove secrets).
4. **Export** it to the backends.

### Explain the OpenTelemetry architecture.
| Part | Job |
|---|---|
| **Application** | Our app |
| **Instrumentation** | Adds tracing to the code (automatic or manual) |
| **SDK** | Inside the app: samples, batches and sends the data |
| **Collector** | Receives, processes and exports the data |
| **Backend** | Stores and shows it: Prometheus, Grafana, Jaeger |

### What is a span? Root span vs child span vs span event?
**Definition:** A span is **one operation** inside a trace, like an HTTP request, a SQL query or a payment API call.

- **Root span:** the first operation, with no parent (the incoming request).
- **Child span:** an operation done for the parent, like a database call.
- **Span event:** something that happened inside a span, like a retry or an error. It's not a separate span.

### What is the OpenTelemetry Collector and why use it?
**Definition:** The Collector is a "traffic controller" between apps and backends.

- **Receivers** take in the data.
- **Processors** batch, add info, filter and change it.
- **Exporters** send it to one or more backends.
- Apps send to one place, so we can change backends without changing the apps.

### What is OTLP? Which ports?
**Definition:** OTLP (OpenTelemetry Protocol) is the standard way to send telemetry.

- **gRPC:** port **4317**.
- **HTTP:** port **4318**, with paths `/v1/traces`, `/v1/metrics`, `/v1/logs`.

### OpenTelemetry vs Prometheus vs Grafana vs Jaeger?
| Tool | Job |
|---|---|
| **OpenTelemetry** | **Collects** and sends the data |
| **Prometheus** | Stores and queries **metrics** |
| **Grafana** | **Shows** dashboards; stores nothing |
| **Jaeger** | Stores and shows **traces** |

They work together: OTel sends traces to Jaeger and metrics to Prometheus, and Grafana shows them all.

## Other Questions

### What is Prometheus?
**Definition:** Prometheus is a free monitoring tool that collects metrics.

- It **pulls** (scrapes) metrics from apps and servers over HTTP.
- It saves them as numbers over time.
- We query them with **PromQL**; **Alertmanager** sends the alerts.

### What is Grafana?
**Definition:** Grafana is a dashboard tool.

- It shows data from Prometheus, CloudWatch, Loki and others.
- It can also send alerts.

### What is an exporter?
**Definition:** A small program that shows metrics in Prometheus format.

- Example: **node exporter** gives a server's CPU, memory and disk.

### What is the ELK / EFK stack?
**Definition:** A set of tools to collect all logs in one place.

| Tool | Job |
|---|---|
| **Elasticsearch** | Stores and searches logs |
| **Logstash / Fluentd / Fluent Bit** | Collects and sends logs |
| **Kibana** | Shows the logs |

### What is CloudWatch?
**Definition:** AWS's monitoring service.

- Metrics, logs, alarms and dashboards for AWS and our apps.
- For EKS, **Container Insights** gives pod and node metrics.

### What are the golden signals?
**Definition:** The 4 most important things to watch for any service.

- **Latency:** how slow.
- **Traffic:** how many requests.
- **Errors:** how many fail.
- **Saturation:** how full (CPU, memory, disk).

### SLI, SLO, SLA?
| Word | Meaning | Example |
|---|---|---|
| **SLI** | What we measure | 99.95% of requests succeed |
| **SLO** | Our target | 99.9% |
| **SLA** | Promise to customers, with a penalty | 99.5% or money back |

### What is an error budget?
**Definition:** The amount of failure the SLO allows.

- A 99.9% SLO allows about **43 minutes** of downtime a month.
- If the budget is used up, we slow down releases and fix reliability first.

### What makes a good alert?
- Someone can **act** on it.
- It's based on **user impact** (errors, slowness), not only CPU.
- It has a clear **runbook** (steps to fix).
- It doesn't fire so often that people ignore it.

### How do you monitor Kubernetes?
- **kube-prometheus-stack:** Prometheus, Grafana, Alertmanager, node exporter, kube-state-metrics.
- **Fluent Bit** sends pod logs to ELK or CloudWatch.

---

## Say it with my project

- "While debugging RoboShop services on EC2 I checked `systemctl status` and `journalctl -u <service>` on each server to find the failing step."
