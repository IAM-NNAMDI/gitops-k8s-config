# GitOps Application Rollback Runbook

## Purpose

Restore a previously validated application version
using GitOps principles.

## Rollback Triggers

- Failed application rollout.
- Persistent application errors.
- Failed readiness or liveness checks.
- Significant performance degradation.
- Confirmed application regression.
- Newly identified security issue.

## Step 1 - Identify the Affected Environment

Determine whether the incident affects development,
staging or production.

Review Argo CD application health and recent changes.

    argocd app list --core

    git log --oneline -- environments/dev.yaml

## Step 2 - Identify the Last Known Working Version

Review historical environment configuration.

    git show COMMIT_SHA:environments/dev.yaml

Confirm that the selected image version was
previously validated and remains available.

## Step 3 - Prepare the Rollback

Create a corrective branch.

Restore only the affected application image tag
in the appropriate environment values file.

Review the configuration difference.

    git diff -- environments/dev.yaml

Validate the Helm configuration.

    helm lint charts/gitops-flask-app \
      -f environments/dev.yaml

## Step 4 - Submit the Rollback Change

Commit the corrective configuration.

Push the rollback branch.

Create a pull request where required.

Review and merge the approved rollback change.

## Step 5 - Argo CD Reconciliation

Argo CD detects the corrected desired state
and reconciles Kubernetes resources.

Inspect application status.

    argocd app get gitops-flask-dev --core --refresh

## Step 6 - Validate Recovery

    kubectl get pods -n gitops-dev

    kubectl get deployment -n gitops-dev

    kubectl rollout status deployment/gitops-flask-dev \
      -n gitops-dev --timeout=120s

Validate:

- Expected application image.
- Desired and available replicas.
- Application health endpoint.
- Application readiness endpoint.
- Application metadata endpoint.
- Prometheus scrape status.
- HTTP error rate and response latency.
- Active application alerts.

## Important GitOps Considerations

A manual Kubernetes rollout undo may conflict
with Argo CD self-healing.

The preferred rollback approach restores the
desired application version in Git.

Avoid reverting unrelated configuration changes.

A rollback may still require additional scheduling
capacity during a rolling update.

## Validation Status

This runbook documents the recommended operational
rollback procedure.

A complete rollback of the Flask application has
not yet been independently validated.

