# Continuous Integration and Delivery Pipeline

```mermaid
flowchart TD
    A[Git Push or Pull Request] --> B[GitHub Actions]
    B --> C[Install Python Dependencies]
    C --> D[Run Pytest]
    D --> E{Tests Pass and Coverage at Least 90 Percent?}

    E -->|No| X[Pipeline Failed]
    E -->|Yes| F[Build Docker Image]

    F --> G[Trivy Vulnerability Scan]
    G --> H{Scan Policy Passed?}

    H -->|No| X
    H -->|Yes| I[Container Smoke Tests]

    I --> J{Smoke Tests Passed?}
    J -->|No| X
    J -->|Yes| K{Eligible Main Branch Run?}

    K -->|No| Y[Validation Completed]
    K -->|Yes| L[Publish Image to Docker Hub]

    L --> M[Update Development Image Tag]
    M --> N[Commit and Push GitOps Configuration]
    N --> O[Argo CD Reconciliation]
    O --> P[Kubernetes Rollout]

    classDef success fill:#dcfce7,color:#166534
    classDef failure fill:#fee2e2,color:#991b1b
    classDef decision fill:#fef3c7,color:#92400e
    classDef automation fill:#dbeafe,color:#1e40af

    class X failure
    class Y success
    class E,H,J,K decision
    class B,L,M,N,O automation
```

## Pipeline Quality Gates

- Six automated application tests.
- Recorded coverage of 95.45 percent.
- Minimum coverage threshold of 90 percent.
- HIGH and CRITICAL vulnerability scanning.
- Unfixed vulnerabilities excluded by scan policy.
- Container endpoint smoke testing.

## Deployment Automation

Successful eligible main-branch builds publish an image
using a commit-specific SHA tag.

The CI pipeline updates environments/dev.yaml in the
GitOps configuration repository.

Argo CD reconciles the updated desired state.

## Verification Status

CI execution, image publishing and automated GitOps
configuration updates were verified.

