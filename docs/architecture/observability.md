cat > docs/architecture/observability.md <<'EOF'
# Monitoring and Alerting Architecture

```mermaid
flowchart TD
    A[Flask Application] --> B[Metrics Endpoint]
    B --> C[Kubernetes Service]
    D[ServiceMonitor] -->|Target Discovery| E[Prometheus]
    E -->|Scrape Metrics| C

    E --> F[Grafana Dashboard]
    E --> G[PrometheusRule Evaluation]

    F --> H[Availability and Request Metrics]
    F --> I[Latency and Memory Metrics]

    G --> J[Application Down]
    G --> K[High Error Rate]
    G --> L[High Latency]
    G --> M[High Memory Usage]

    J --> N[Alertmanager]
    K --> N
    L --> N
    M --> N

    O[GitOps Repository] --> P[Argo CD]
    P --> D
    P --> G

    classDef prometheus fill:#e6522c,color:#fff
    classDef grafana fill:#f46800,color:#fff
    classDef argo fill:#ef7b4d,color:#fff
    classDef kubernetes fill:#326ce5,color:#fff

    class E,N prometheus
    class F grafana
    class P argo
    class C,D kubernetes
```

## Monitoring Configuration

- Monitoring namespace: monitoring.
- Application namespace: gitops-dev.
- Prometheus scrape interval: 30 seconds.
- Grafana dashboard: seven application monitoring panels.
- Permanent alerting rules: four.

## Verified Results

| Metric | Recorded Result |
|---|---|
| Application scrape status | UP |
| Sample HTTP requests | 625 |
| P95 response latency | 4.79 ms |
| Application process memory | 39.29 MiB |
| Permanent alerting rules | 4 loaded |
| Synthetic alert evaluation | Firing |
| Alertmanager reception | Active |

## Alert Validation

A temporary synthetic alert was created using vector(1).

Prometheus successfully evaluated the alert and
Alertmanager received it.

The temporary rule was deleted after validation.

External notification delivery is not configured.

## Operational Documentation

See the monitoring runbook:

[Application Observability](../observability.md)

