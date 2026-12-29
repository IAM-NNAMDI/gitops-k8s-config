# INC-001 - Insufficient Kubernetes Worker CPU Capacity

## Incident Summary

| Field | Details |
|---|---|
| Incident ID | INC-001 |
| Category | Kubernetes Infrastructure |
| Incident Type | Resource Scheduling Failure |
| Suggested Severity | SEV-3 - Laboratory Environment |
| Status | Root Cause Identified - Remediation Deferred |
| Affected Environments | Staging and Production |
| Infrastructure | Self-managed Kubernetes Cluster |

## Executive Summary

During the implementation of a multi-environment GitOps
platform, staging and production application pods failed
to schedule on the available Kubernetes worker nodes.

Argo CD successfully reconciled the declared Kubernetes
resources, but the application workloads could not become
operational because of insufficient allocatable CPU.

The root cause was identified through Kubernetes
scheduling events and node resource allocation analysis.

Infrastructure remediation was deliberately deferred
to preserve the existing laboratory environment.

## Incident Detection

The incident was detected during application endpoint
validation following the creation of staging and
production Argo CD Applications.

Observed symptoms:

- Development application endpoints responded successfully.
- Staging application endpoints failed to respond.
- Production application endpoints failed to respond.
- Staging and production pods remained Pending.
- Kubernetes Services had no ready backend endpoints.
- Argo CD reported Progressing application health.

## Expected Behaviour

| Environment | Desired Replicas |
|---|---|
| Development | 1 |
| Staging | 2 |
| Production | 3 |

All six application replicas were expected to become
available across the Kubernetes worker nodes.

## Observed Behaviour

| Environment | Desired | Available |
|---|---|---|
| Development | 1 | 1 |
| Staging | 2 | 0 |
| Production | 3 | 0 |

Five application pods remained unscheduled.

## Infrastructure Configuration

| Node | Role | CPU Capacity |
|---|---|---|
| manager1 | Control Plane | 2 vCPU |
| worker-1 | Worker | 1 vCPU |
| worker-2 | Worker | 1 vCPU |

The control-plane node retained its existing
NoSchedule taint.

Ordinary application workloads were therefore
scheduled onto the two worker nodes.

## Incident Investigation

The investigation examined:

1. Argo CD application synchronisation and health.
2. Kubernetes Deployment status.
3. Pod scheduling status.
4. Kubernetes Service endpoints.
5. Kubernetes scheduling events.
6. Node CPU allocation.
7. Application CPU resource requests.

Diagnostic commands:

    argocd app list --core

    kubectl get deployments -A

    kubectl get pods -A -o wide

    kubectl get events -n gitops-staging

    kubectl get events -n gitops-prod

    kubectl describe node worker-1

    kubectl describe node worker-2

## Scheduling Evidence

Kubernetes scheduling events reported:

    0/3 nodes are available:
    1 node(s) had untolerated taint
    {node-role.kubernetes.io/control-plane: },
    2 Insufficient cpu.

The scheduler also reported that preemption
could not identify suitable victims.

## CPU Capacity Analysis

| Worker | Allocatable CPU | Requested CPU | Remaining |
|---|---|---|---|
| worker-1 | 1000m | 975m | 25m |
| worker-2 | 1000m | 975m | 25m |
| Total | 2000m | 1950m | 50m |

Both worker nodes had approximately 97.5 percent
of their CPU capacity already requested.

This represents allocated resource requests,
not measured CPU utilisation.

## Pending Workload Requirements

| Environment | Pending Pods | CPU Per Pod | Total CPU |
|---|---|---|---|
| Staging | 2 | 100m | 200m |
| Production | 3 | 200m | 600m |
| Total | 5 | - | 800m |

Combined remaining worker CPU capacity: 50m.

Additional requested CPU: 800m.

Aggregate CPU shortfall: 750m.

Individual node capacity must also be considered
when scheduling workloads.

## Root Cause

The Kubernetes worker nodes did not have sufficient
unallocated CPU capacity to satisfy the resource
requests of the pending application pods.

The control-plane node was unavailable for ordinary
application scheduling because of its existing taint.

The issue was not caused by an invalid Helm chart,
missing application image or failed GitOps configuration.

## Contributing Factors

- Limited virtual machine CPU allocation.
- Existing Kubernetes application workloads.
- Existing monitoring infrastructure.
- Multiple application environments sharing one cluster.
- Limited spare capacity for additional replicas.
- Lack of dedicated staging and production clusters.

## Incident Timeline

| Stage | Event |
|---|---|
| Detection | Staging and production endpoint checks failed |
| Investigation | Pending application pods identified |
| Diagnosis | Kubernetes events reported insufficient CPU |
| Analysis | Worker resource requests examined |
| Root Cause | CPU capacity shortfall confirmed |
| Decision | Infrastructure remediation deferred |
| Documentation | Incident findings recorded |

Exact timestamps were not retained for every stage.

## Impact Assessment

Development application functionality had been verified.

Staging and production application workloads could not
become operational.

The incident prevented complete multi-environment
deployment and release promotion validation.

A subsequent development image rollout also remained
unverified in the capacity-constrained cluster.

No production customer impact occurred because this
was a laboratory environment.

## Remediation Options

### Option 1 - Increase Worker CPU Capacity

Increase virtual CPU allocation on the existing
worker virtual machines.

This requires planned infrastructure maintenance
and sufficient physical host capacity.

### Option 2 - Add Worker Nodes

Expand the Kubernetes cluster by provisioning
additional worker nodes.

### Option 3 - Review Resource Requests

Review workload CPU requests against measured
application requirements.

Avoid reducing resource requests without
understanding workload performance requirements.

### Option 4 - Separate Environments

Use dedicated Kubernetes clusters or infrastructure
for staging and production workloads.

### Option 5 - Introduce Capacity Planning

Review available resources before deploying
additional application environments.

## Remediation Decision

No infrastructure changes were performed.

The existing worker nodes, workloads and control-plane
configuration were preserved.

Remediation was deferred to avoid disrupting the
existing laboratory infrastructure.

## Recommended Recovery Validation

Following an approved capacity remediation:

1. Verify Kubernetes node readiness.
2. Verify sufficient allocatable CPU.
3. Confirm pending pods are scheduled.
4. Confirm desired Deployment replicas become ready.
5. Verify Service endpoints.
6. Validate application health and readiness.
7. Confirm Argo CD application health.
8. Review monitoring metrics and alerts.

These recovery steps have not yet been executed
for this incident.

## Preventive Actions

| Action | Status |
|---|---|
| Document resource capacity limitations | Completed |
| Document environment CPU requirements | Completed |
| Establish capacity planning process | Recommended |
| Expand worker CPU capacity | Deferred |
| Introduce deployment capacity checks | Recommended |
| Review rolling update surge requirements | Recommended |
| Separate production infrastructure | Future Improvement |

## Lessons Learned

- Argo CD Synced does not necessarily mean Healthy.
- Kubernetes Services require ready application endpoints.
- Scheduling depends on resource requests.
- CPU requests are different from actual CPU utilisation.
- Aggregate cluster capacity does not guarantee scheduling.
- Rolling updates require additional capacity when
  surge replicas are configured.
- Infrastructure changes should be planned and controlled.
- Incident documentation should distinguish diagnosis
  from completed remediation.

## Final Incident Status

Root cause identified and documented.

Infrastructure remediation remains deferred.

The incident is not classified as resolved.

