# CI/CD Pipeline and Release Engineering

## 1. Overview

The GitOps Cloud Platform implements automated continuous
integration and declarative continuous delivery using
GitHub Actions, Docker Hub, Helm and Argo CD.

Application source code and deployment configuration
are maintained in separate repositories.

The CI pipeline does not require direct access to
the Kubernetes cluster.

GitHub Actions publishes validated application images
and updates the desired deployment configuration in Git.

Argo CD independently reconciles Kubernetes resources
against the desired state.

## 2. Repository Responsibilities

Application repository:

https://github.com/IAM-NNAMDI/gitops-flask-app

Responsibilities:

- Application source code.
- Python dependency management.
- Automated application testing.
- Docker image definition.
- Container security scanning.
- Continuous integration.
- Automated development image updates.

GitOps repository:

https://github.com/IAM-NNAMDI/gitops-k8s-config

Responsibilities:

- Kubernetes Helm charts.
- Environment-specific configuration.
- Argo CD Application manifests.
- Release promotion workflows.
- Monitoring and alerting configuration.
- Operational documentation.

Container registry:

https://hub.docker.com/r/nnamdiudeh/gitops-flask-app

## 3. Pipeline Workflow Files

Application CI workflow:

    .github/workflows/ci.yaml

Release promotion workflow in the GitOps repository:

    .github/workflows/promote.yaml

## 4. Continuous Integration Triggers

The application CI workflow supports:

- Pushes to the main branch.
- Pull requests targeting the main branch.
- Manual workflow execution.

Pull request runs perform validation without publishing
application images or updating deployment configuration.

Eligible main-branch runs can publish images and
automatically update the development environment.

Documentation-only pushes currently trigger the
application CI workflow.

## 5. Pipeline Job Dependencies

    test
      |
      v
    build-scan-publish
      |
      v
    update-gitops

Each downstream job depends on successful completion
of the preceding job.

A failed quality or security gate prevents subsequent
dependent jobs from running.

## 6. Job 1 - Automated Testing

The testing job performs:

1. Source code checkout.
2. Python 3.12 environment configuration.
3. Dependency installation.
4. Pytest execution.
5. Code coverage measurement.
6. Minimum coverage enforcement.

Test command:

    python -m pytest -v --cov=app --cov-report=term-missing --cov-fail-under=90

Recorded results:

| Metric | Result |
|---|---|
| Automated tests | 6 passed |
| Recorded coverage | 95.45 percent |
| Minimum coverage threshold | 90 percent |

Application tests cover:

- Application home endpoint.
- Application metadata endpoint.
- Health endpoint.
- Readiness endpoint.
- Prometheus metrics endpoint.
- Invalid endpoint handling.

## 7. Job 2 - Container Image Build

The application uses a multi-stage Dockerfile.

Build characteristics:

- Python 3.12 slim base image.
- Separate dependency installation stage.
- Non-root runtime user.
- Gunicorn application server.
- Container health check.
- Environment-based configuration.

Docker images are tagged using the full Git commit SHA.

Tag format:

    sha-GIT_COMMIT_SHA

Example verified image:

    nnamdiudeh/gitops-flask-app:sha-e794de38441647ce5ccc6819bee128c3d84c959c

Commit-specific tags provide traceability between
application source code and deployment configuration.

Registry-level tag immutability is not enforced.

## 8. Container Vulnerability Scanning

Trivy scans the locally built application image
before publishing.

Configured scanning policy:

| Setting | Value |
|---|---|
| Vulnerability types | OS and library |
| Severity | HIGH and CRITICAL |
| Failure exit code | 1 |
| Ignore unfixed vulnerabilities | true |

The pipeline fails when vulnerabilities covered by
the configured blocking policy are detected.

Unfixed vulnerabilities are excluded by this policy.

A successful scan does not guarantee that the
container image is free of all vulnerabilities.

## 9. Container Smoke Testing

The pipeline starts a temporary application container
on the GitHub Actions runner.

The following endpoints are validated:

- /health
- /ready
- /
- /api/info
- /metrics

Health endpoint requests use retry logic to allow
the application server sufficient startup time.

Diagnostic container logs are collected when
the smoke test fails.

The temporary container is removed after testing.

## 10. Container Image Publishing

After successful testing, image building,
vulnerability scanning and smoke testing,
eligible main-branch runs publish the image to Docker Hub.

Pull request validation runs do not publish images.

Docker Hub authentication uses GitHub Actions secrets.

The published image tag is passed to the downstream
GitOps configuration update job.

## 11. Job 3 - Automated GitOps Update

The GitOps update job performs:

1. Checkout the GitOps configuration repository.
2. Validate the generated image tag.
3. Update environments/dev.yaml.
4. Display the configuration difference.
5. Commit the new development image tag.
6. Push the updated desired state to GitHub.

The automation uses a repository-scoped GitHub token.

The automated update modifies the development
environment without changing staging or production.

Verified automated configuration commit:

    34ebb32 deploy(dev): update image to sha-e794de38441647ce5ccc6819bee128c3d84c959c

This confirmed successful CI-to-Git integration.

## 12. Continuous Delivery with Argo CD

Argo CD monitors the GitOps repository.

Application resources are rendered using Helm
and reconciled against the desired state.

Configured reconciliation capabilities:

- Automated synchronisation.
- Resource pruning.
- Self-healing.
- Environment-specific Helm values.
- Automatic namespace creation.
- Synchronisation retry policies.

The initial development deployment and self-healing
experiment were successfully verified.

The latest development image rollout remains unverified
because of the existing cluster capacity limitation.

## 13. Environment Management

| Environment | Configuration | Desired replicas |
|---|---|---|
| Development | environments/dev.yaml | 1 |
| Staging | environments/staging.yaml | 2 |
| Production | environments/prod.yaml | 3 |

Each environment maintains an independent image tag.

Development receives automated image updates.

Staging and production use controlled promotion
through pull requests.

The production environment is a simulated environment
within the laboratory Kubernetes cluster.

## 14. Controlled Release Promotion

The GitOps repository contains a manually triggered
release promotion workflow.

Supported promotion paths:

- Development to staging.
- Staging to production.

The workflow reads the source environment image tag
and copies it into the target environment configuration.

It then creates a promotion branch and pull request.

The same previously built container image tag is
promoted rather than rebuilding the application.

The workflow does not automatically merge the
promotion pull request.

Promotion pull request creation was demonstrated.

Full promotion rollout validation remains incomplete.

Mandatory reviewer enforcement and automated
deployment health gates are future improvements.

## 15. Pipeline Secrets and Permissions

| Secret | Purpose |
|---|---|
| DOCKERHUB_USERNAME | Container registry username |
| DOCKERHUB_TOKEN | Container registry authentication |
| GITOPS_TOKEN | GitOps repository configuration updates |

Secret values are stored in GitHub Actions secrets
and must never be committed to Git.

The application CI workflow uses read-only default
repository permissions.

The cross-repository GitOps token is scoped to the
deployment configuration repository.

The promotion workflow requires repository contents
and pull request write permissions.

## 16. Concurrency Management

Application CI runs use workflow concurrency controls.

The release promotion workflow also uses a dedicated
concurrency group.

These controls reduce conflicting workflow executions.

However, independent workflows and manual Git operations
can still update the GitOps repository concurrently.

A non-fast-forward push rejection was encountered
during portfolio documentation updates.

The remote changes were integrated before pushing
the local documentation commit.

Force-pushing was avoided to preserve Git history.

## 17. Rollback Strategy

The preferred GitOps rollback approach is to restore
a previously validated application image tag in the
affected environment configuration.

Recommended procedure:

1. Identify the affected environment.
2. Review the recent GitOps configuration changes.
3. Identify the last known working image tag.
4. Create a corrective Git commit or pull request.
5. Allow Argo CD to reconcile the restored desired state.
6. Verify application rollout and endpoint health.
7. Review Prometheus metrics and application alerts.

Manual Kubernetes rollback can conflict with
Argo CD self-healing when Git still declares
the faulty application version.

This procedure represents the intended Flask
application rollback strategy.

A complete Flask rollback exercise has not yet
been independently validated.

## 18. Pipeline Failure Runbook

### Automated Test Failure

- Review the failed test output.
- Reproduce the test locally.
- Correct the application or test.
- Commit and rerun the pipeline.

### Coverage Threshold Failure

- Review uncovered application code.
- Add meaningful automated tests.
- Maintain the configured coverage threshold.

### Trivy Scan Failure

- Review reported vulnerabilities.
- Update affected dependencies or base images.
- Rebuild and rescan the application.
- Document any approved security exceptions.

### Container Smoke Test Failure

- Inspect container startup logs.
- Review application dependencies.
- Verify Gunicorn configuration.
- Check health and readiness endpoints.
- Investigate application startup timing.

### Docker Hub Authentication Failure

- Verify the registry username.
- Check token validity and permissions.
- Rotate expired credentials securely.

### GitOps Update Failure

- Verify the GitOps token permissions.
- Confirm repository access.
- Check the target environment file.
- Review concurrent Git updates.
- Avoid force-pushing over remote changes.

### Kubernetes Rollout Failure

- Inspect Argo CD application health.
- Review Deployment and pod status.
- Inspect Kubernetes scheduling events.
- Check image availability and resource requests.
- Review application probes and logs.
- Consider a Git-based rollback if appropriate.

## 19. Verified Implementation Results

| Capability | Status |
|---|---|
| Automated testing | Verified |
| Coverage enforcement | Configured and passing |
| Docker image build | Verified |
| Trivy vulnerability scanning | Verified |
| Container smoke testing | Verified |
| Docker Hub publishing | Verified |
| Automated GitOps image update | Verified |
| Initial development deployment | Verified |
| GitOps self-healing | Verified |
| Latest development rollout | Unverified |
| Promotion pull request creation | Demonstrated |
| Full staging and production rollout | Capacity limited |
| Complete Flask rollback | Not independently tested |

## 20. Future Improvements

- Documentation-only workflow path filtering.
- Container image digest-based deployment.
- Registry-level tag immutability.
- Software Bill of Materials generation.
- Container image signing and verification.
- GitHub Actions dependency pinning by commit SHA.
- Enforced branch protection and required reviewers.
- Automated deployment health gates.
- Automated release notifications.
- Canary or blue-green deployment strategies.
- Infrastructure capacity expansion.

## 21. Related Documentation

- [Platform Architecture](architecture/platform.md)
- [CI/CD Architecture](architecture/cicd-pipeline.md)
- [Multi-Environment Architecture](architecture/multi-environment.md)
- [Application Observability](observability.md)

