# GitOps Kubernetes Configuration

GitOps configuration repository for the GitOps Cloud Platform.

## Architecture

GitHub Actions -> Docker Hub -> GitOps Repository -> Argo CD -> Kubernetes

## Application Repository

https://github.com/IAM-NNAMDI/gitops-flask-app

## Container Registry

https://hub.docker.com/r/nnamdiudeh/gitops-flask-app

## Technologies

- Kubernetes
- Helm
- Argo CD
- CRI-O
- Calico
- Prometheus
- Grafana

## Environments

| Environment | Namespace | Replicas |
|-------------|-----------|----------|
| Development | gitops-dev | 1 |
| Staging | gitops-staging | 2 |
| Production | gitops-prod | 3 |

## GitOps Features

- Automated synchronisation
- Automated pruning
- Self-healing
- Environment-specific Helm values
- Versioned container images
- Kubernetes health probes
- Non-root containers
- Read-only root filesystem
- Resource requests and limits

## Helm Validation

helm lint charts/gitops-flask-app -f environments/dev.yaml

## Deployment Strategy

Argo CD manages Kubernetes deployments using Git as the
single source of truth.
