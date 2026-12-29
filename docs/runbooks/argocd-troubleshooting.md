# Argo CD Troubleshooting Runbook

## Purpose

Provide operational procedures for investigating
GitOps synchronisation and application health issues.

## Initial Assessment

    APP=gitops-flask-dev

    argocd app list --core

    argocd app get "$APP" --core --refresh

    argocd app diff "$APP" --core

## Scenario 1 - OutOfSync

Possible causes:

- New Git configuration changes.
- Manual Kubernetes configuration drift.
- Missing Kubernetes resources.
- Failed synchronisation.

Review the application difference and desired state.

Confirm that automated synchronisation is configured.

If manual synchronisation is required, review the
changes and operational impact before proceeding.

## Scenario 2 - Synced but Degraded

Synchronisation confirms that the live configuration
matches the desired configuration.

It does not guarantee that application workloads
are operational.

Inspect:

    kubectl get pods -n gitops-dev

    kubectl get deployments -n gitops-dev

    kubectl get events -n gitops-dev

Review application health, scheduling events,
container startup and readiness probes.

## Scenario 3 - Progressing Application

Possible causes:

- Pending pod scheduling.
- Ongoing rolling update.
- Slow application startup.
- Unavailable replicas.

Inspect Deployment and ReplicaSet status.

Review Kubernetes events for resource constraints.

## Scenario 4 - Repository Access Failure

Review:

- Repository URL.
- Target revision.
- Repository credentials.
- Repository connectivity.
- Argo CD repository server logs.

Diagnostic command:

    kubectl logs -n argocd deployment/argocd-repo-server \
      --tail=100

Do not expose repository credentials in logs
or operational documentation.

## Scenario 5 - Helm Manifest Generation Failure

Validate the Helm chart:

    helm lint charts/gitops-flask-app \
      -f environments/dev.yaml

Render the desired manifests:

    helm template gitops-flask-dev \
      charts/gitops-flask-app \
      -n gitops-dev \
      -f environments/dev.yaml

Review Helm templates, values and file paths.

## Scenario 6 - Synchronisation Operation in Progress

Argo CD may reject another synchronisation request
while an existing operation is running.

Inspect the current application operation.

Avoid repeatedly issuing synchronisation commands.

Allow the current operation to complete unless
termination is explicitly required and approved.

## Scenario 7 - Argo CD Component Availability

    kubectl get pods -n argocd

    kubectl get svc -n argocd

    kubectl get events -n argocd

Investigate component readiness and logs before
considering any restart or reinstallation.

## Recovery Validation

- Application synchronisation status is Synced.
- Application health status is Healthy.
- Desired Kubernetes resources are available.
- Application endpoints respond successfully.
- Monitoring metrics confirm normal operation.

## Operational Safety

Git remains the source of truth.

Avoid manual configuration changes that conflict
with Argo CD self-healing.

Do not activate overlapping ApplicationSet or
App of Apps configurations without reviewing
resource ownership.

