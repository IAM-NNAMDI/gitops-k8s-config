# Application Monitoring and Observability

## Overview

The GitOps Cloud Platform implements application monitoring
and alerting using Prometheus, Grafana and Alertmanager.

Monitoring configuration is managed through Helm, GitHub
and Argo CD.

The existing kube-prometheus-stack installation is reused
to avoid unnecessary infrastructure resource consumption.

## Technology Stack

- Kubernetes
- Helm
- Argo CD
- Prometheus Operator
- Prometheus
- Grafana
- Alertmanager
- Prometheus Flask Exporter
- PromQL

## Monitoring Architecture

Flask Application
    |
    | /metrics
    v
Kubernetes Service
    |
    | ServiceMonitor discovery
    v
Prometheus
    |
    +----> Grafana Dashboards
    |
    +----> PrometheusRule Evaluation
                |
                v
           Alertmanager

## Infrastructure Configuration

- Monitoring namespace: monitoring
- Helm release: finpay-monitoring
- Application namespace: gitops-dev
- Application service: gitops-flask-dev
- Metrics endpoint: /metrics
- Scrape interval: 30 seconds
- Scrape timeout: 10 seconds
- Monitoring selector: release=finpay-monitoring

## Monitoring as Code

The following resources are version-controlled:

- charts/gitops-flask-app/templates/servicemonitor.yaml
- charts/gitops-flask-app/templates/prometheusrule.yaml
- charts/gitops-flask-app/values.yaml
- environments/dev.yaml
- monitoring/dashboards/gitops-flask-dashboard.json

ServiceMonitor and PrometheusRule resources are deployed
through Argo CD.

The Grafana dashboard is imported manually from its
version-controlled JSON definition.

## Grafana Dashboard

Dashboard: GitOps Cloud Platform - Application Observability

Panels:

1. Application Scrape Status
2. Total HTTP Requests
3. HTTP Server Error Rate
4. HTTP Request Rate
5. P95 Response Latency
6. Application Process Memory
7. HTTP Response Status Distribution

Dashboard refresh interval: 30 seconds.

## Observed Performance Metrics

The following results were collected during a lightweight
application traffic simulation:

| Metric | Observed value |
|---|---|
| Prometheus scrape status | UP |
| Total recorded requests | 625 |
| HTTP 200 responses | 565 |
| HTTP 404 responses | 60 |
| Request rate | 0.93 requests/sec |
| P95 latency | 4.79 ms |
| Process memory | 39.29 MiB |

The HTTP 404 responses were intentionally generated
to demonstrate HTTP status monitoring.

These measurements represent a laboratory workload,
not production-scale performance testing.

## Application Alerting Rules

| Alert | Condition | Duration | Severity |
|---|---|---|---|
| FlaskApplicationDown | Scrape failure or missing target | 2m | Critical |
| FlaskHighErrorRate | HTTP 5xx rate above 5% | 2m | Critical |
| FlaskHighLatency | P95 latency above 500ms | 2m | Warning |
| FlaskHighMemoryUsage | Process memory above 100MiB | 5m | Warning |

All four permanent alerting rules were successfully
loaded and evaluated by Prometheus.

Initial verification returned inactive states and
healthy rule evaluations.

## Synthetic Alert Validation

Date: 27 December 2026

A temporary PrometheusRule was created to validate
the alerting pipeline without crashing the application.

Test alert: GitOpsAlertPipelineTest

PromQL expression: vector(1)

Alert duration: 30 seconds

Severity: test

Results:

- Temporary PrometheusRule successfully created.
- Prometheus reported the alert as firing.
- Alertmanager received the alert with active status.
- Temporary PrometheusRule successfully deleted.
- Permanent alerting rules were retained.
- No application failure was intentionally introduced.

## Operational Runbook

### Application Target Unavailable

1. Check the application pods and deployment.
2. Inspect Kubernetes events.
3. Verify Service endpoints.
4. Check ServiceMonitor selectors.
5. Inspect Prometheus target status.
6. Review application logs and Argo CD status.

### High HTTP Error Rate

1. Review HTTP response metrics.
2. Inspect application logs.
3. Identify recent application releases.
4. Investigate failing endpoints.
5. Consider reverting the GitOps image tag if appropriate.

### High Response Latency

1. Inspect request rate and P95 latency.
2. Review CPU and memory utilisation.
3. Investigate application bottlenecks.
4. Review resource requests and limits.
5. Evaluate scaling requirements.

### High Memory Usage

1. Inspect application process memory.
2. Check container resource limits.
3. Review Kubernetes events for OOMKilled containers.
4. Investigate possible memory leaks.

## Known Limitations

- Monitoring and alerting are enabled for development only.
- Worker CPU capacity limits full multi-environment deployment.
- Infrastructure expansion has been deliberately deferred.
- The latest development application rollout remains unverified.
- Grafana dashboard provisioning is currently manual.
- External email and Slack notification delivery is not configured.
- Synthetic alert delivery does not prove every application
  failure condition has been independently tested.

## Future Improvements

- Automated Grafana dashboard provisioning.
- Staging and production monitoring.
- External Alertmanager notification integrations.
- Service Level Objectives and error budgets.
- Distributed tracing and centralised logging.
- Horizontal Pod Autoscaling.
- Infrastructure capacity expansion.

