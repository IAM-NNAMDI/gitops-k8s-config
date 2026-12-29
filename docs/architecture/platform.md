# End-to-End GitOps Platform Architecture

## Architecture Diagram

```mermaid
flowchart TD
    A[Developer] --> B[Application GitHub Repository]
    B --> C[GitHub Actions CI]

    C --> D[Automated Tests and Coverage]
    D --> E[Docker Image Build]
    E --> F[Trivy Security Scan]
    F --> G[Container Smoke Tests]
    G --> H[Docker Hub Registry]
    H --> I[Automated GitOps Image Update]
    I --> J[GitOps Configuration Repository]

    J --> K[Argo CD]
    K --> L[Kubernetes Cluster]
    H -->|Image Pull| L

    L --> M[Development]
    L --> N[Staging - Capacity Limited]
    L --> O[Production - Capacity Limited]

    M --> P[Prometheus]
    P --> Q[Grafana]
    P --> R[Alertmanager]

    classDef github fill:#24292e,color:#fff
    classDef docker fill:#2496ed,color:#fff
    classDef argo fill:#ef7b4d,color:#fff
    classDef k8s fill:#326ce5,color:#fff
    classDef monitor fill:#e6522c,color:#fff
    classDef limited fill:#fff3cd,color:#664d03

    class B,C,J github
    class E,H docker
    class K argo
    class L,M k8s
    class P,R monitor
    class N,O limited
```

## Design Principles

- Separation of application and deployment repositories.
- Git as the source of truth.
- Automated testing and security scanning.
- Commit-specific container image tags.
- Declarative Kubernetes configuration.
- Continuous reconciliation through Argo CD.
- Independent environment configuration.
- Application monitoring and alerting.

## Implementation Status

Development application functionality, automated CI-to-Git
updates, self-healing and monitoring were practically verified.

Staging and production are capacity limited.

The latest development image rollout remains unverified.

