# GitOps Cloud Platform — Kubernetes Continuous Delivery

![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5)
![Helm](https://img.shields.io/badge/Helm-Package_Management-0F1689)
![ArgoCD](https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C)
![Grafana](https://img.shields.io/badge/Grafana-Observability-F46800)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Automation-2088FF)

## Executive Summary

A production-style GitOps continuous delivery platform
demonstrating automated application delivery, environment
management, container security, Kubernetes orchestration,
release promotion and application observability.

The platform implements a two-repository GitOps architecture
that separates application development from deployment
configuration.

Git serves as the source of truth for Kubernetes application
configuration, while Argo CD continuously reconciles the
cluster against the desired state.

This project was implemented in a self-managed Kubernetes
laboratory environment.

## Related Repositories

| Repository | Purpose |
|---|---|
| [gitops-flask-app](https://github.com/IAM-NNAMDI/gitops-flask-app) | Application source code and CI pipeline |
| [gitops-k8s-config](https://github.com/IAM-NNAMDI/gitops-k8s-config) | GitOps configuration and continuous delivery |
| [Docker Hub](https://hub.docker.com/r/nnamdiudeh/gitops-flask-app) | Application container images |

## Project Objectives

- Implement automated CI/CD using GitOps principles.
- Separate application code from deployment configuration.
- Build reusable Kubernetes Helm charts.
- Manage independent application environments.
- Implement automated deployment reconciliation.
- Demonstrate controlled application release promotion.
- Integrate application security controls.
- Implement monitoring, dashboards and alerting.
- Investigate Kubernetes operational incidents.
- Produce professional operational documentation.

## Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu | Linux operating system |
| VMware Workstation | Virtualisation |
| Kubernetes | Container orchestration |
| kubeadm | Kubernetes cluster provisioning |
| CRI-O | Container runtime |
| Calico | Kubernetes networking |
| Helm | Kubernetes package management |
| Argo CD | GitOps continuous delivery |
| ApplicationSet | Declarative application generation |
| GitHub Actions | CI and release automation |
| Docker | Application containerisation |
| Docker Hub | Container registry |
| Trivy | Container vulnerability scanning |
| Prometheus | Metrics collection and alerting |
| Grafana | Application dashboards |
| Alertmanager | Alert management |
| Python and Flask | Application workload |
| Git | Version control |

## End-to-End Architecture

    Developer
        |
        v
    Application GitHub Repository
        |
        v
    GitHub Actions CI
        |
        +-- Automated Testing
        +-- Coverage Enforcement
        +-- Docker Build
        +-- Trivy Security Scan
        +-- Container Smoke Testing
        |
        +--------------------------+
        |                          |
        v                          v
    Docker Hub             GitOps Repository
    Image Registry         Environment Values
        |                          |
        |                          v
        |                       Argo CD
        |                          |
        +-----------> Kubernetes <-+
                           |
               +-----------+-----------+
               |           |           |
               v           v           v
             Dev        Staging       Prod
               |
               v
           Prometheus
               |
         +-----+------+
         |            |
         v            v
      Grafana     Alertmanager

## Kubernetes Infrastructure

The laboratory cluster consists of one control-plane
node and two worker nodes.

| Node | Role | CPU capacity |
|---|---|---|
| manager1 | Control plane | 2 vCPU |
| worker-1 | Worker | 1 vCPU |
| worker-2 | Worker | 1 vCPU |

Infrastructure components:

- Kubernetes cluster provisioned using kubeadm.
- Calico container network interface.
- CRI-O container runtime.
- Existing Argo CD installation.
- Existing kube-prometheus-stack installation.

Existing infrastructure was reused to minimise resource
consumption and avoid unnecessary disruption.

## Repository Structure

    gitops-k8s-config/
    |
    |-- .github/
    |   |-- workflows/
    |       |-- promote.yaml
    |
    |-- argocd/
    |   |-- applications/
    |   |   |-- gitops-flask-dev.yaml
    |   |   |-- gitops-flask-staging.yaml
    |   |   |-- gitops-flask-prod.yaml
    |   |-- applicationsets/
    |   |   |-- flask-appset.yaml
    |   |-- bootstrap/
    |       |-- root-app.yaml
    |
    |-- charts/
    |   |-- gitops-flask-app/
    |       |-- Chart.yaml
    |       |-- values.yaml
    |       |-- templates/
    |           |-- deployment.yaml
    |           |-- service.yaml
    |           |-- servicemonitor.yaml
    |           |-- prometheusrule.yaml
    |
    |-- environments/
    |   |-- dev.yaml
    |   |-- staging.yaml
    |   |-- prod.yaml
    |
    |-- monitoring/
    |   |-- dashboards/
    |       |-- gitops-flask-dashboard.json
    |
    |-- docs/
    |   |-- observability.md
    |
    |-- README.md

## Continuous Integration

The application repository implements a multi-job
GitHub Actions pipeline.

Pipeline stages:

1. Application dependency installation.
2. Automated unit testing.
3. Code coverage enforcement.
4. Multi-stage Docker image build.
5. Trivy vulnerability scanning.
6. Container smoke testing.
7. Docker Hub image publishing.
8. Automated GitOps development image update.

Recorded application test results:

- Six automated tests passed.
- Code coverage: 95.45 percent.
- Minimum coverage threshold: 90 percent.

The application pipeline publishes commit-specific
container image tags.

The configured Trivy policy blocks covered HIGH and
CRITICAL vulnerabilities, excluding unfixed vulnerabilities.

## Helm Chart Design

A reusable Helm chart manages the application resources.

The chart supports:

- Configurable replica counts.
- Independent application image versions.
- Environment-specific application settings.
- Configurable Kubernetes Services.
- CPU and memory requests and limits.
- Startup, liveness and readiness probes.
- Pod and container security contexts.
- Optional Prometheus ServiceMonitor resources.
- Optional PrometheusRule resources.

Validate the development configuration:

    helm lint charts/gitops-flask-app -f environments/dev.yaml

Render the development Kubernetes manifests:

    helm template gitops-flask-dev charts/gitops-flask-app -n gitops-dev -f environments/dev.yaml

Equivalent Helm lint validation was completed for
development, staging and production.

## Multi-Environment Strategy

| Environment | Namespace | Desired replicas | CPU request per pod | Memory request per pod |
|---|---|---|---|---|
| Development | gitops-dev | 1 | 50m | 64Mi |
| Staging | gitops-staging | 2 | 100m | 128Mi |
| Production | gitops-prod | 3 | 200m | 128Mi |

Each environment maintains independent configuration
and container image tags.

Development application functionality was verified.

Staging and production resources were created, but
their pods could not be scheduled because of
insufficient worker CPU capacity.

The production namespace represents a simulated
production environment within the laboratory cluster.

## Argo CD Continuous Delivery

Argo CD manages Kubernetes application resources
using declarative Application manifests.

Implemented reconciliation capabilities:

- Automated synchronisation.
- Resource pruning.
- Self-healing.
- Environment-specific Helm values.
- Automatic namespace creation.
- Configured synchronisation retry policies.

Inspect the development application:

    argocd app get gitops-flask-dev --core --refresh

Inspect Kubernetes resources:

    kubectl get all -n gitops-dev

## GitOps Self-Healing

A controlled configuration drift experiment was performed
against the development Deployment.

Desired replica count in Git: 1

Manually requested replica count: 3

Observed result:

Argo CD restored the desired replica count to 1
within approximately two seconds between observations.

This demonstrated automatic reconciliation of
unauthorised configuration drift.

## Automated Development Image Updates

Following successful application testing, image building,
security scanning and publishing, GitHub Actions updates
the development image tag in environments/dev.yaml.

The automation uses repository-scoped GitHub credentials.

The configuration update is committed and pushed to
the GitOps repository.

Argo CD then reconciles the desired application version.

The automated CI-to-Git update was successfully verified.

The latest application image rollout remains unverified
because of the existing cluster capacity limitation.

## Controlled Release Promotion

A manually triggered GitHub Actions workflow implements
pull-request-based release promotion.

Promotion path:

    Development
        |
        v
    Staging Promotion Pull Request
        |
        v
    Review and Merge
        |
        v
    Staging
        |
        v
    Production Promotion Pull Request
        |
        v
    Review and Merge
        |
        v
    Production

The workflow promotes an existing container image tag
rather than rebuilding the application.

The workflow supports:

- Independent environment image versions.
- Development-to-staging promotion.
- Staging-to-production promotion.
- Automated promotion branch creation.
- Pull request creation.
- Version-controlled release history.

Promotion workflow configuration and pull request
creation were demonstrated.

Full staging and production rollout validation,
mandatory reviewer enforcement and automated health
gates remain future improvements.

## ApplicationSet Architecture

An ApplicationSet manifest defines a reusable
application template for three environments.

The list generator defines:

- Development.
- Staging.
- Production.

The template generates environment-specific:

- Application names.
- Helm release names.
- Environment value files.
- Destination namespaces.

The ApplicationSet manifest passed Kubernetes
server-side dry-run validation.

It was not activated to avoid ownership conflicts
with the existing individual Argo CD Applications.

## App of Apps Architecture

A root Argo CD Application is configured to manage
the ApplicationSet definition.

Intended architecture:

    Root Application
           |
           v
      ApplicationSet
           |
     +-----+-----+
     |     |     |
     v     v     v
    Dev  Stage  Prod

The root Application manifest passed server-side
dry-run validation.

Live activation was deliberately deferred.

## Security and DevSecOps

Application and deployment security controls include:

- Multi-stage Docker builds.
- Non-root application execution.
- Automated container vulnerability scanning.
- Read-only container root filesystem.
- Disabled privilege escalation.
- Dropped Linux capabilities.
- RuntimeDefault seccomp profile.
- Disabled service account token automount.
- Repository-scoped deployment credentials.
- Kubernetes CPU and memory resource controls.
- Application startup, readiness and liveness probes.

GitHub credentials are managed through repository secrets
rather than being committed to source control.

## Monitoring Architecture

The platform reuses an existing kube-prometheus-stack
installation.

    Flask Application
           |
           v
      Metrics Endpoint
           |
           v
      ServiceMonitor
           |
           v
       Prometheus
           |
     +-----+------+
     |            |
     v            v
    Grafana   Alert Evaluation
                  |
                  v
             Alertmanager

Monitoring and alerting are currently enabled for
the development environment.

ServiceMonitor and PrometheusRule resources are
managed through Helm and Argo CD.

## Grafana Dashboard

The version-controlled dashboard contains seven panels:

1. Application scrape status.
2. Total HTTP requests.
3. HTTP server error rate.
4. HTTP request rate.
5. P95 response latency.
6. Application process memory.
7. HTTP response status distribution.

The dashboard was successfully imported into Grafana
and populated with live application metrics.

Dashboard definition:

[Grafana Dashboard JSON](monitoring/dashboards/gitops-flask-dashboard.json)

Dashboard import is currently manual.

## Application Alerting

| Alert | Threshold | Duration | Severity |
|---|---|---|---|
| FlaskApplicationDown | Failed scrape or missing target | 2m | Critical |
| FlaskHighErrorRate | HTTP 5xx above 5 percent | 2m | Critical |
| FlaskHighLatency | P95 latency above 500ms | 2m | Warning |
| FlaskHighMemoryUsage | Process memory above 100MiB | 5m | Warning |

All four permanent application alerting rules were
successfully loaded and evaluated by Prometheus.

A synthetic alert was created using vector(1).

Prometheus reported the alert as firing, and
Alertmanager successfully received it.

The temporary alerting resource was subsequently removed.

## Verified Monitoring Results

| Metric | Recorded result |
|---|---|
| Application scrape status | UP |
| Sample HTTP requests | 625 |
| HTTP 200 responses | 565 |
| Intentional HTTP 404 responses | 60 |
| Sample request rate | 0.93 requests/sec |
| Sample P95 response latency | 4.79 ms |
| Sample process memory | 39.29 MiB |
| Permanent alerting rules | 4 loaded |
| Synthetic alert evaluation | Firing |
| Alertmanager reception | Active |

These measurements represent a lightweight laboratory
workload rather than production performance benchmarking.

## Incident Management

Incident: INC-001

Title: Insufficient Kubernetes worker CPU capacity.

Symptoms:

- Staging and production pods remained Pending.
- Application Services had no ready backend endpoints.
- Argo CD reported progressing application health.
- Kubernetes scheduling events reported insufficient CPU.

Root cause:

Both worker nodes had approximately 97.5 percent
of their allocatable CPU already requested.

Each worker had approximately 25m of unallocated
CPU requests remaining.

The five pending staging and production replicas
required an additional 800m of CPU requests.

The combined remaining worker CPU capacity was
approximately 50m, leaving a shortfall of 750m.

The control-plane node was excluded from ordinary
workload scheduling by its existing taint.

Remediation options identified:

- Increase worker CPU capacity.
- Add additional worker nodes.
- Review workload resource requests.
- Review environment deployment requirements.

Infrastructure changes were deliberately deferred
to preserve the existing laboratory environment.

The incident remains unresolved.

## Implementation Status

| Capability | Status |
|---|---|
| Automated application testing | Verified |
| Docker image build and publishing | Verified |
| Trivy security scanning | Verified |
| Helm chart validation | Verified |
| Initial development deployment | Verified |
| GitOps self-healing | Verified |
| Automated CI-to-Git image update | Verified |
| Latest development image rollout | Unverified |
| Staging and production deployment | Capacity limited |
| ApplicationSet | Configured and dry-run validated |
| App of Apps | Configured and dry-run validated |
| Release promotion | Partially demonstrated |
| Prometheus metrics collection | Verified |
| Grafana dashboard | Verified |
| Permanent alerting rules | Verified |
| Synthetic Alertmanager delivery | Verified |
| External alert notifications | Not implemented |

## Operational Documentation

- [Application Observability and Monitoring Runbook](docs/observability.md)

Additional architecture documentation, incident reports
and portfolio evidence will be maintained in docs/.

## Known Limitations

- Limited Kubernetes worker CPU capacity.
- Full staging and production rollout not verified.
- Latest development image rollout not verified.
- ApplicationSet and App of Apps not activated.
- Release approval policies are not enforced.
- Automated deployment health gates not implemented.
- Grafana dashboard provisioning is manual.
- External alert notification delivery not configured.
- Production-scale load testing not performed.

## Future Improvements

- Terraform-based infrastructure provisioning.
- Additional Kubernetes worker capacity.
- ApplicationSet and App of Apps activation.
- Digest-based container image promotion.
- Enforced release approval and deployment health gates.
- Horizontal Pod Autoscaling.
- Automated Grafana dashboard provisioning.
- Centralised application logging.
- Distributed tracing.
- Service Level Objectives and error budgets.
- External Alertmanager notification integrations.
- Kubernetes disaster recovery and backup automation.

## Skills Demonstrated

- Linux administration.
- Kubernetes administration.
- Container orchestration.
- Infrastructure configuration management.
- Continuous integration and continuous delivery.
- GitOps architecture.
- Helm chart development.
- DevSecOps.
- Release engineering.
- Application observability.
- PromQL.
- Kubernetes troubleshooting.
- Incident management.
- Technical documentation.

## Project Summary

This project demonstrates the implementation of a
production-style GitOps delivery platform using
industry-standard DevOps tools.

The platform integrates application development,
automated testing, container security, continuous
delivery, environment management and observability.

Practical implementation results and infrastructure
limitations are documented transparently.


## Architecture Documentation

Detailed architecture diagrams are available below:

| Architecture | Documentation |
|---|---|
| End-to-End Platform | [View Architecture](docs/architecture/platform.md) |
| CI/CD Pipeline | [View Pipeline](docs/architecture/cicd-pipeline.md) |
| Multi-Environment GitOps | [View Environment Architecture](docs/architecture/multi-environment.md) |
| Monitoring and Alerting | [View Observability Architecture](docs/architecture/observability.md) |



## CI/CD and Release Engineering Documentation

[CI/CD Pipeline and Release Engineering](docs/cicd-pipeline.md)


## Incident Management and Operational Runbooks

| Document | Purpose |
|---|---|
| [INC-001 Root Cause Analysis](docs/incidents/INC-001-insufficient-cpu.md) | Kubernetes CPU scheduling incident |
| [Kubernetes Troubleshooting](docs/runbooks/kubernetes-troubleshooting.md) | Application and infrastructure diagnostics |
| [Argo CD Troubleshooting](docs/runbooks/argocd-troubleshooting.md) | GitOps synchronisation and health diagnostics |
| [Application Rollback](docs/runbooks/application-rollback.md) | Git-based application recovery |

