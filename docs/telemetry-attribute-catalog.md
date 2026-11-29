# Telemetry Attribute & Correlation Catalog

| Attribute Key | Source Processor | Signals | Purpose |
| :--- | :--- | :--- | :--- |
| `service.name` | `k8sattributes` / SDK | Traces, Metrics, Logs | Primary service identity across Tempo, Prometheus, and Loki |
| `k8s.namespace.name` | `k8sattributes` | Traces, Metrics, Logs | Namespace isolation and `Dev-Ops-13` domain mapping |
| `k8s.pod.name` | `k8sattributes` | Traces, Logs | Direct trace-to-pod-log correlation in Grafana |
| `k8s.node.name` | `k8sattributes` | Traces, Metrics, Logs | Correlates workload latency with node-level host metrics |
| `deployment.environment` | `resource` processor | Traces, Metrics, Logs | Separates cluster environments cleanly |
| `trace_id` / `span_id` | W3C `tracecontext` | Traces, Logs | Links NGINX edge spans to Python backend spans and structured logs |
