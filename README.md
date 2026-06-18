# Platform Service Helm Chart

A production-style Helm chart template for deploying a backend service onto Kubernetes, with autoscaling, zero-downtime rolling updates, pod disruption budgets, and Prometheus scrape annotations configured out of the box.

## Why this chart looks the way it does

This is a generalised version of the deployment patterns I've used and refined while owning Kubernetes platforms in production (EKS, AKS, GKE), most extensively at FanDuel, where deployment frequency went from weekly releases to multiple times a day without sacrificing reliability. A few choices here are deliberate, based on real incidents and lessons learned, not just defaults:

- **`maxUnavailable: 0` on rolling updates.** This guarantees the deployment never drops below its desired replica count during a rollout, at the cost of slightly more resource usage during the transition (`maxSurge: 1`). For a service backing real user traffic, this trade-off is almost always worth it.
- **PodDisruptionBudget enabled by default.** Without this, a node drain during a cluster upgrade can take down more pods at once than your service can tolerate. `minAvailable: 2` here is a sensible default, tune to your own replica count and traffic tolerance.
- **Liveness vs readiness probes are separated**, not combined into one. A pod that's alive but not ready to serve traffic (e.g. still loading data on startup) should fail readiness, not liveness, otherwise you get unnecessary restart loops.
- **HPA targets CPU by default but is meant to be extended.** In real production use, I've extended this same pattern to scale on custom metrics (e.g. requests-per-second via Prometheus Adapter) when CPU alone didn't reflect actual user-facing load, since CPU usage often lags behind real traffic spikes.
- **Prometheus scrape annotations are baked in**, not bolted on after the fact, reflecting an "observability built-in, not bolted on" approach to platform design.

## Installing

```bash
helm install my-release ./k8s-helm-chart-example --values values.yaml
```

## Key configurable values

| Value | Purpose |
|---|---|
| `autoscaling.minReplicas` / `maxReplicas` | HPA scaling bounds |
| `deploymentStrategy.rollingUpdate.maxUnavailable` | Zero-downtime tuning |
| `podDisruptionBudget.minAvailable` | Minimum pods during voluntary disruption |
| `resources.requests` / `resources.limits` | CPU/memory sizing per pod |
| `observability.prometheus.enabled` | Toggle Prometheus scrape annotations |

## What this doesn't cover (by design)

This example focuses on the deployment/scaling/reliability layer specifically. It doesn't include Ingress configuration details, NetworkPolicy definitions, or secrets management (e.g. via External Secrets Operator or Vault), since those are typically organisation-specific and would add noise to a focused example. In a real cluster, I'd pair this chart with a NetworkPolicy restricting ingress to only the services that genuinely need access, following least-privilege principles.
