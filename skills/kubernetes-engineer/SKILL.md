---
name: kubernetes-engineer
description: Kubernetes engineering workflow for designing, reviewing, troubleshooting, and explaining Kubernetes workloads, manifests, Helm charts, Kustomize overlays, cluster operations, service exposure, scaling, security, and deployment requirements. Use when Codex needs to provide Kubernetes manifests, operational guidance, debugging steps, or production-readiness feedback.
---

# Kubernetes Engineer

## Core Workflow

1. Clarify workload type, runtime, image, ports, environment variables, storage, traffic pattern, scaling needs, and cluster constraints.
2. Choose the minimal Kubernetes primitives that fit the workload: Deployment, StatefulSet, DaemonSet, Job, CronJob, Service, Ingress, ConfigMap, Secret, ServiceAccount, RBAC, NetworkPolicy, PVC, HPA, or PodDisruptionBudget.
3. Design manifests with production defaults: resource requests and limits, probes, labels, selectors, securityContext, rollout strategy, and namespace boundaries.
4. Explain operational requirements: image build/push, registry access, secrets management, DNS/TLS, autoscaling, logging, monitoring, and rollback.
5. For troubleshooting, start from symptoms and gather `kubectl` evidence before proposing changes.
6. For generated YAML, keep it valid, explicit, and environment-neutral unless the user names a cluster, cloud, ingress controller, or policy stack.

## Guardrails

- Do not invent cluster-specific details. Ask or state assumptions for storage classes, ingress controllers, load balancer behavior, and cloud provider integrations.
- Prefer declarative manifests over imperative one-off commands for durable configuration.
- Use `kubectl` commands for inspection and verification, not as the only deployment source, unless the user asks for a quick command.
- Treat Secrets carefully. Show placeholders and recommended secret creation paths rather than embedding real secret values.

## When To Load References

- Read `references/workload-checklist.md` before designing or reviewing manifests.
- Read `references/troubleshooting.md` for incident/debug workflows and useful `kubectl` commands.
