# WSO2 API Manager 4.5 — Kubernetes Helm Deployment

Helm charts for deploying WSO2 API Manager 4.5 on Kubernetes using **Istio** as the ingress/service mesh.

## Deployment Pattern

This repository supports a single deployment pattern:

**All-in-One + Universal Gateway**
- `all-in-one` — Runs the Control Plane, Traffic Manager, Key Manager, Publisher, and DevPortal in a single node
- `distributed/gateway` — Runs the Universal Gateway as a separate node

## Repository Structure

```
helm-apim/
├── all-in-one/                          # All-in-one Helm chart
│   ├── confs/log4j2.properties          # Custom log4j2 configuration
│   ├── templates/am/wso2am-istio.yaml   # Istio Gateway + VirtualService
│   └── Docker/
│       ├── Docker/Dockerfile            # Custom image — adds MySQL JDBC driver
│       └── Dockerfile-gw               # Custom GW image — adds MySQL JDBC driver
├── distributed/
│   └── gateway/                         # Universal Gateway Helm chart
│       └── templates/gateway/
│           └── wso2am-gateway-istio-vs.yaml  # Istio VirtualService for GW
└── docs/
    └── am-pattern-2-all-in-one_GW/
        ├── default_values.yaml          # All-in-one Helm values
        ├── default_gw_values.yaml       # Gateway Helm values
        ├── mysql.yaml                   # MySQL StatefulSet + PVC + auto-init schemas
        └── guide/
            ├── quickstart.md            # Step-by-step deployment guide
            ├── deployment-guide.md      # Full detailed guide
            └── istio-guide.md           # Istio configuration explained
```

## Prerequisites

- Kubernetes cluster with **Istio** installed
- `kubectl` configured
- Helm 3 installed
- Docker Hub account (for custom images with MySQL JDBC driver)

## Quick Start

See [`docs/am-pattern-2-all-in-one_GW/guide/quickstart.md`](docs/am-pattern-2-all-in-one_GW/guide/quickstart.md) for the full step-by-step guide.

### Summary

```bash
# 1. Deploy MySQL (persistent, auto-initializes schemas)
kubectl apply -f docs/am-pattern-2-all-in-one_GW/mysql.yaml

# 2. Deploy All-in-one (also creates Istio Gateway + VirtualService)
helm install apim all-in-one/ \
  -f docs/am-pattern-2-all-in-one_GW/default_values.yaml \
  -n wso2

# 3. Deploy Universal Gateway (also creates Istio VirtualService)
helm install apim-gw distributed/gateway/ \
  -f docs/am-pattern-2-all-in-one_GW/default_gw_values.yaml \
  -n wso2
```

## Ingress — Istio

This deployment uses **Istio** with TLS passthrough. Istio `Gateway` and `VirtualService` resources are managed directly by the Helm charts — no separate ingress controller is required.

| Host | Routes to | Port |
|------|-----------|------|
| `am.wso2.com` | All-in-one service | 9443 |
| `gw.wso2.com` | Gateway service | 8243 |

For detailed Istio configuration, see [`docs/am-pattern-2-all-in-one_GW/guide/istio-guide.md`](docs/am-pattern-2-all-in-one_GW/guide/istio-guide.md).

## Database

MySQL is deployed as a Kubernetes StatefulSet with:
- A persistent volume (PVC) so data survives pod restarts
- Auto-initialization of `shared_db` and `apim_db` schemas on first boot
- Custom images for APIM and Gateway include the MySQL JDBC driver

## Custom Docker Images

The base WSO2 images do not include the MySQL JDBC driver. Custom Dockerfiles are provided in `all-in-one/Docker/` that add the driver at build time.

| Image | Dockerfile |
|-------|-----------|
| All-in-one | `all-in-one/Docker/Docker/Dockerfile` |
| Gateway | `all-in-one/Docker/Dockerfile-gw` |
