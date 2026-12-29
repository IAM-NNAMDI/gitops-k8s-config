# Kubernetes Application Troubleshooting Runbook

## Purpose

Provide a structured procedure for investigating
Kubernetes application availability and deployment issues.

## Initial Assessment

Set the affected namespace:

    NS=gitops-dev

Inspect application resources:

    kubectl get all -n "$NS"

    kubectl get pods -n "$NS" -o wide

    kubectl get events -n "$NS" --sort-by=.lastTimestamp

## Scenario 1 - Pending Pods

Possible causes:

- Insufficient CPU.
- Insufficient memory.
- Node taints.
- Node affinity restrictions.
- Unavailable persistent storage.

Diagnostic commands:

    kubectl describe pod POD_NAME -n "$NS"

    kubectl get nodes

    kubectl describe nodes

Review scheduling events and allocated resources.

Recommended remediation:

- Review workload resource requests.
- Review node scheduling restrictions.
- Increase infrastructure capacity where appropriate.

Do not remove control-plane taints or delete unrelated
workloads without approval.

## Scenario 2 - CrashLoopBackOff

Possible causes:

- Application startup failure.
- Invalid environment variables.
- Missing configuration.
- Application dependency errors.
- Failed liveness probes.

Diagnostic commands:

    kubectl describe pod POD_NAME -n "$NS"

    kubectl logs POD_NAME -n "$NS"

    kubectl logs POD_NAME -n "$NS" --previous

Review application logs and container termination reasons.

Correct the application or configuration through Git.

## Scenario 3 - ImagePullBackOff

Possible causes:

- Incorrect image repository.
- Invalid image tag.
- Missing container image.
- Registry authentication failure.
- Registry connectivity failure.

Diagnostic commands:

    kubectl describe pod POD_NAME -n "$NS"

    kubectl get deployment -n "$NS" -o wide

Verify the desired image tag in the GitOps repository.

Confirm the image exists in Docker Hub.

Correct invalid image configuration through Git.

## Scenario 4 - Service Unavailable

Possible causes:

- No ready application pods.
- Incorrect Service selectors.
- Incorrect target port.
- Failed readiness probes.
- Network connectivity issues.

Diagnostic commands:

    kubectl get svc -n "$NS"

    kubectl get endpointslices -n "$NS"

    kubectl get pods -n "$NS" --show-labels

    kubectl describe svc SERVICE_NAME -n "$NS"

Compare Service selectors with pod labels.

Verify application readiness and container ports.

## Scenario 5 - Deployment Rollout Failure

Diagnostic commands:

    kubectl get deployment -n "$NS"

    kubectl get replicasets -n "$NS"

    kubectl get pods -n "$NS"

    kubectl rollout status deployment/DEPLOYMENT_NAME \
      -n "$NS" --timeout=60s

Review new ReplicaSet pods and scheduling events.

Check whether the rolling update requires additional
CPU or memory capacity.

## Scenario 6 - OOMKilled Containers

Diagnostic commands:

    kubectl describe pod POD_NAME -n "$NS"

    kubectl logs POD_NAME -n "$NS" --previous

Review container termination reasons and memory limits.

Investigate application memory usage before changing
resource limits.

## Recovery Validation

After an approved remediation:

1. Confirm pods are Running and Ready.
2. Confirm desired Deployment replicas are available.
3. Confirm Service endpoints are populated.
4. Validate application health and readiness.
5. Confirm Argo CD synchronisation and health.
6. Review Prometheus metrics.
7. Review active alerts.

## Operational Safety

Use read-only diagnostic commands first.

Make application configuration changes through Git.

Avoid unnecessary infrastructure changes.

Do not force-delete workloads or restart cluster nodes
without understanding the operational impact.

## Related Incident

[INC-001 - Insufficient CPU Capacity](../incidents/INC-001-insufficient-cpu.md)

