# Multi-Environment GitOps Architecture

```mermaid
flowchart TD
    A[GitOps Configuration Repository] --> B[Reusable Helm Chart]

    A --> C[environments/dev.yaml]
    A --> D[environments/staging.yaml]
    A --> E[environments/prod.yaml]

    B --> F[Argo CD Development Application]
    B --> G[Argo CD Staging Application]
    B --> H[Argo CD Production Application]

    C --> F
    D --> G
    E --> H

    F --> I[Development - 1 Desired Replica]
    G --> J[Staging - 2 Desired Replicas]
    H --> K[Production - 3 Desired Replicas]

    L[GitHub Actions Promotion Workflow]
    L --> M[Development to Staging PR]
    L --> N[Staging to Production PR]

    M -->|Review and Merge| D
    N -->|Review and Merge| E

    classDef dev fill:#dcfce7,color:#166534
    classDef limited fill:#fef3c7,color:#92400e
    classDef argo fill:#ef7b4d,color:#fff

    class I dev
    class J,K limited
    class F,G,H argo
```

## Environment Configuration

| Environment | Namespace | Desired Replicas |
|---|---|---|
| Development | gitops-dev | 1 |
| Staging | gitops-staging | 2 |
| Production | gitops-prod | 3 |

## Release Promotion

The promotion workflow copies an existing container image
tag from the source environment into the target environment.

It creates a pull request for review rather than rebuilding
the application.

Mandatory reviewer enforcement and automated deployment
health gates are future improvements.

## Alternative Application Management Architecture

```mermaid
flowchart TD
    A[Root Argo CD Application] --> B[ApplicationSet]
    B --> C[List Generator]
    C --> D[Development Application]
    C --> E[Staging Application]
    C --> F[Production Application]

    classDef planned fill:#fef3c7,color:#92400e
    class A,B,C,D,E,F planned
```

The ApplicationSet and App of Apps manifests passed
server-side dry-run validation.

They were not activated to avoid ownership conflicts
with existing individual Argo CD Applications.

