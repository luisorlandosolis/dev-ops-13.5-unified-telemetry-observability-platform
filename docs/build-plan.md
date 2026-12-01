# Dev-Ops-13.5 Build Plan & Phase Tracking

## Phase Checklist & Status

- [x] **Phase 1 — Operator & PKI Foundation (Completed & Verified):**
  - **Active Manifests:** `argocd/apps/00-observability-namespace.yaml`, `argocd/apps/00-otel-foundation.yaml`, `argocd/apps/01-otel-operator.yaml`, `manifests/foundation/*`, `manifests/operator/*`
  - **Staged Blueprint Equivalents:** `argocd/applications/00-observability-namespace.yaml`, `argocd/applications/01-otel-operator.yaml`, `gitops/operator/*`
  - **Verification:** `cert-manager` self-signed and webhook PKI certificates `Ready=True`; `opentelemetry.io/v1beta1` CRDs reconciled cleanly in `observability`.

- [x] **Phase 2 — Edge Node Agent, Gateway & Unified Metrics (Completed & Verified):**
  - **Active Manifests:** `argocd/apps/02-otel-collectors.yaml`, `manifests/collectors/00-rbac.yaml`, `manifests/collectors/01-cluster-gateway.yaml`, `manifests/collectors/02-node-agent.yaml`, `manifests/collectors/otlp-ingress.yaml`, `dashboards/kubernetes-unified-telemetry.json`
  - **Staged Blueprint Equivalents:** `argocd/applications/02-otel-collectors.yaml`, `gitops/collectors/node-agent-daemonset.yaml`, `gitops/collectors/cluster-collector.yaml`
  - **Verification:** `otel-node-agent` DaemonSet `3/3` across `control-01`, `worker-01`, and `worker-02` scraping `/hostfs` (`hostmetrics`) and `https://${env:K8S_NODE_IP}:10250` (`kubeletstats`); `otel-cluster-gateway` StatefulSet `1/1` pushing via `prometheusremotewrite` (`3` active nodes, `72` active pods, `~7.32 GiB` cluster RAM, `~12.5%` avg CPU verified in Grafana).

- [ ] **Phase 3 — Tier-1 Load Balancing & Tier-2 Tail-Sampling Gateway (Staged):**
  - **Staged Manifests:** `gitops/collectors/lb-tier-deployment.yaml`, `gitops/collectors/gateway-headless-svc.yaml`, `gitops/collectors/gateway-statefulset.yaml`
  - **Activation Scope:** Deploy Headless Service (`clusterIP: None`) and Tier-1 `loadbalancing` exporter (`routing_key: traceID`) feeding the multi-replica Tier-2 `tail_sampling` gateway (100% ERROR/slow spans; 10% healthy HTTP 200 spans).

- [ ] **Phase 4 — Grafana Tempo, Loki & `spanmetrics` RED Integration (Staged):**
  - **Staged Manifests:** `argocd/applications/03-telemetry-backends.yaml`, `gitops/backends/tempo.yaml`, `gitops/backends/loki.yaml`, `gitops/backends/grafana-datasources.yaml`
  - **Activation Scope:** Stand up Tempo (traces) and Loki (logs via `filelog` receiver) on the external monitoring host, enable `traces_spanmetrics_calls_total` RED metric generation, and link correlated datasources in Grafana.

- [ ] **Phase 5 — Zero-Code Auto-Instrumentation, Edge Tracing & `Dev-Ops-12` Governance (Staged):**
  - **Staged Manifests:** `argocd/applications/04-instrumentation-governance.yaml`, `gitops/instrumentation/python-instrumentation.yaml`, `gitops/instrumentation/nginx-otel-config.yaml`, `gitops/governance/network-policies.yaml`, `gitops/governance/otel-ingress.yaml`
  - **Activation Scope:** Enable Python OTel SDK auto-injection (`parentbased_always_on`), NGINX Ingress W3C `traceparent` propagation, and namespace-scoped `NetworkPolicy` enforcement on `:4317` / `:4318`.
