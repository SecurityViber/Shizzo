# Kubernetes Workload Checklist

## Required Inputs

- Workload type, image, command/args, exposed ports, protocol, environment variables, secrets, config, storage, expected replicas, and traffic source.
- Cluster details: namespace, ingress controller, storage class, cloud provider, node architecture, policy requirements, and existing labels/annotations.

## Production Manifest Defaults

- Labels and selectors that remain stable across releases.
- Resource requests and limits.
- Readiness, liveness, and startup probes when applicable.
- Pod security context and container security context.
- Rolling update strategy and max unavailable/surge.
- ServiceAccount and least-privilege RBAC when the pod uses the Kubernetes API.
- ConfigMap and Secret separation.
- NetworkPolicy when the cluster enforces network isolation.
- HPA when scaling by CPU, memory, or external metrics is needed.
- PodDisruptionBudget for highly available services.

## Review Questions

- Can the workload start without hidden local state?
- What happens during node drain, rollout, crash loop, image pull failure, and dependency outage?
- Are secrets supplied securely and rotated outside the manifest?
- Is there a clear rollback path?
