# Dev-Ops-13.5 Build Plan & Phase Tracking

- [ ] **Phase 1:** Operator & PKI Foundation (`00-observability-namespace.yaml`, `01-otel-operator.yaml`, `certificate.yaml`, `values.yaml`)
- [ ] **Phase 2:** Node Agent DaemonSet & Single-Replica Cluster Collector (`node-agent-daemonset.yaml`, `cluster-collector.yaml`)
- [ ] **Phase 3:** Tier-1 LB & Tier-2 Tail-Sampling Gateway (`lb-tier-deployment.yaml`, `gateway-headless-svc.yaml`, `gateway-statefulset.yaml`)
- [ ] **Phase 4:** Tempo, Loki, & Prometheus Integration (`tempo.yaml`, `loki.yaml`, `grafana-datasources.yaml`)
- [ ] **Phase 5:** Python Auto-Instrumentation, NGINX Edge Tracing, & Governance (`python-instrumentation.yaml`, `nginx-otel-config.yaml`, `network-policies.yaml`, `otel-ingress.yaml`)
