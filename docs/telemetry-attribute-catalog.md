# Telemetry Attribute & Correlation Catalog

## 1. Resource & Correlation Attributes

| Attribute Key | Source Processor / Receiver | Signals | Purpose |
| :--- | :--- | :--- | :--- |
| `service.name` | `k8sattributes` / OTel SDK | Traces, Metrics, Logs | Primary service identity across Tempo, Prometheus, and Loki |
| `k8s.namespace.name` | `k8sattributes` / `kubeletstats` | Traces, Metrics, Logs | Namespace-level grouping, isolation, and dashboard filtering |
| `k8s.pod.name` | `k8sattributes` / `kubeletstats` | Traces, Metrics, Logs | Direct trace-to-pod-log and resource correlation in Grafana |
| `k8s.pod.uid` | `k8sattributes` | Traces, Metrics, Logs | Unambiguous pod lifecycle identity across restarts |
| `k8s.deployment.name` | `k8sattributes` | Traces, Metrics, Logs | Aggregates replica pod telemetry to the owning Deployment |
| `k8s.node.name` | `k8sattributes` / `kubeletstats` | Traces, Metrics, Logs | Correlates workload latency and saturation with bare-VM node metrics |
| `host.name` | `resourcedetection` (`env`, `system`) | Metrics, Logs | Identifies bare-VM OS hosts (`control-01`, `worker-01`, `worker-02`) |
| `deployment.environment` | `resource` processor | Traces, Metrics, Logs | Separates cluster environments cleanly |
| `trace_id` / `span_id` | W3C `tracecontext` | Traces, Logs | Links NGINX edge spans to Python backend spans and structured logs |

## 2. Live Prometheus Metric Series (Phase 2 Production Baseline)

Exported by `otel-cluster-gateway` via `prometheusremotewrite` and consumed by `dashboards/kubernetes-unified-telemetry.json` (`UID: devops-13-5-k8s`):

| Prometheus Metric Name | Source Receiver | Labels Used | Dashboard Panel |
| :--- | :--- | :--- | :--- |
| `k8s_node_memory_working_set_bytes` | `kubeletstats` | `k8s_node_name` | Panels 1, 3, 6 (Node Count, Cluster RAM, Node RAM) |
| `k8s_pod_memory_working_set_bytes` | `kubeletstats` | `k8s_namespace_name`, `k8s_pod_name` | Panels 2, 7 (Pod Count, Namespace RAM) |
| `k8s_pod_cpu_utilization_ratio` | `kubeletstats` | `k8s_namespace_name`, `k8s_pod_name` | Panel 8 (Top 10 Pods by CPU) |
| `k8s_node_filesystem_usage_bytes` / `_capacity_bytes` | `kubeletstats` | `k8s_node_name` | Panel 10 (Node Filesystem Usage %) |
| `system_cpu_utilization_ratio` | `hostmetrics` | `host_name` | Panels 4, 5 (Cluster Avg CPU, Node CPU %) |
| `system_network_io_bytes_total` | `hostmetrics` | `host_name`, `direction` | Panel 9 (Node Network RX/TX Bytes/sec) |
