# 10 · Kubernetes

[← All topics](README.md)

### What is Kubernetes (K8s)?
> "Kubernetes is an open-source platform for orchestrating containers across a cluster of machines. It handles scheduling, scaling, self-healing, rolling updates and service discovery."

### Kubernetes architecture?
> "The control plane has the API server (the front door), etcd (the cluster database), the scheduler (picks a node for each pod) and the controller manager (keeps desired state). Each worker node runs the kubelet, kube-proxy and a container runtime like containerd."

### What happens when you run `kubectl apply`?
> "kubectl sends the YAML to the API server, which validates it and saves it in etcd. The scheduler assigns the pod to a node, and that node's kubelet tells the container runtime to start it."

### What is a pod?
> "A pod is the smallest deployable unit in Kubernetes. It wraps one or more containers that share network and storage and are scheduled together on the same node."

### What is a sidecar?
> "A helper container in the same pod as the main app, like a log shipper or a proxy such as Envoy. It shares the pod's network (localhost) and volumes."

### ReplicaSet vs Deployment?
> "A ReplicaSet keeps N identical pods running. A Deployment manages ReplicaSets and adds rolling updates and rollbacks, so in practice we always create Deployments."

### What is a Service? What types?
> "A Service gives pods a stable name and IP and load-balances to them by label. ClusterIP is internal only and the default; NodePort opens a port on every node; LoadBalancer creates a cloud load balancer."

### What is Ingress?
> "Ingress is a set of HTTP routing rules (host and path) that sends external traffic to Services. An Ingress controller, like the AWS Load Balancer Controller, implements it, so one ALB serves many apps."

### Labels vs annotations?
> "Labels are key-value tags used by selectors to connect Services and Deployments to pods. Annotations hold extra info for tools and people, and aren't used for selecting."

### ConfigMap vs Secret?
> "Both inject config into pods as env vars or files. ConfigMap is for non-secret config; Secret is for passwords and keys, base64-encoded (not encrypted by default), so in production we enable KMS encryption or use AWS Secrets Manager."

### Requests vs limits?
> "Requests are the guaranteed minimum CPU and memory, used for scheduling. Limits are the hard maximum: CPU above it is throttled, and memory above it gets the container OOMKilled."

### Liveness vs readiness vs startup probe?
> "Liveness restarts a stuck container. Readiness removes a pod from the Service until it's ready for traffic. Startup gives slow apps time to boot before the other probes begin."

### What is a namespace?
> "A virtual cluster inside a cluster that isolates resources per team or environment. Quotas and RBAC can be set per namespace."

### StatefulSet vs Deployment?
> "A StatefulSet gives each pod a stable name (`mysql-0`, `mysql-1`) and its own persistent volume, and starts pods in order, which databases need. Deployment pods are interchangeable."

### What is a DaemonSet?
> "It runs one copy of a pod on every node, for things like log agents (Fluent Bit) or monitoring agents (node exporter)."

### PV, PVC and StorageClass?
> "A PersistentVolume is the actual storage, like an EBS disk. A PersistentVolumeClaim is a pod's request for storage. A StorageClass creates PVs dynamically when a PVC asks."

### What is HPA?
> "The Horizontal Pod Autoscaler adds or removes pod replicas based on metrics like CPU, using metrics-server. Cluster Autoscaler or Karpenter adds nodes when pods can't fit."

### What is RBAC?
> "Role-Based Access Control. A Role or ClusterRole lists allowed actions, and a RoleBinding gives that role to a user, group or ServiceAccount."

### Taints/tolerations vs node affinity?
> "A taint on a node repels pods unless they have a matching toleration. Node affinity attracts pods to nodes with certain labels. Together they keep certain pods on certain nodes."

### Rolling update vs blue-green vs canary?
> "Rolling replaces pods gradually, the default for Deployments. Blue-green runs the new version alongside the old one and switches all traffic at once. Canary sends a small percentage of traffic to the new version first."

### How do you roll back a Deployment?
> "`kubectl rollout undo deployment/app`, and I check history with `kubectl rollout history`."

---

## Say it with my project

- "I created EKS clusters from a workstation with `eksctl`, using a YAML config with Spot managed node groups, then worked with pods, Services, ConfigMaps, Secrets and ReplicaSets on it."
- "In my production-style EKS project I'm building the cluster with Terraform in `eu-north-1`, step by step."
