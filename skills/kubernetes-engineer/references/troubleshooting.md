# Kubernetes Troubleshooting

## First Commands

```bash
kubectl get pods -n <namespace> -o wide
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --all-containers
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl get deploy,rs,pod,svc,ingress -n <namespace>
```

## Common Paths

- Pending pods: inspect scheduling events, node selectors, taints/tolerations, resource requests, PVC binding, and image pull secrets.
- CrashLoopBackOff: inspect previous logs, command/args, env vars, mounted config, probes, and application startup assumptions.
- Service unreachable: check selectors, endpoints, targetPort, NetworkPolicy, DNS, ingress routing, TLS, and backend health.
- Rollout stuck: inspect Deployment conditions, ReplicaSets, unavailable replicas, readiness probe failures, and image pull failures.
- Autoscaling issues: inspect HPA metrics availability, requests, metrics-server, external metrics adapters, and stabilization windows.

## Verification

```bash
kubectl rollout status deploy/<name> -n <namespace>
kubectl get endpoints <service> -n <namespace>
kubectl exec -n <namespace> <pod> -- printenv
kubectl auth can-i <verb> <resource> --as system:serviceaccount:<namespace>:<serviceaccount>
```
