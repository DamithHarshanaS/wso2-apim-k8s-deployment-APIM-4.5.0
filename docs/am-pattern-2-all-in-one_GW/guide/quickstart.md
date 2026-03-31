# WSO2 APIM 4.5 — Quick Start Deployment

This is the step-by-step deployment summary for WSO2 API Manager 4.5 (All-in-One + Gateway)
on a Kubernetes cluster using Helm and Istio.

For detailed explanations refer to:
- [`deployment-guide.md`](./deployment-guide.md) — full deployment guide
- [`istio-guide.md`](./istio-guide.md) — Istio configuration explained

---

## Prerequisites

- Kubernetes cluster with Istio installed
- `kubectl` configured, namespace `wso2` set as default
- Helm 3 installed
- Docker Hub account (to push custom images)
- Local clone of this repo

```bash
# Set wso2 as default namespace
kubectl config set-context --current --namespace=wso2

# Verify Istio is running
kubectl get pods -n istio-system
```

---

## Step 1 — Build Custom Docker Images

The base WSO2 images do not include the MySQL JDBC driver. Build and push custom images that bundle it in.

### All-in-One image

```bash
cd helm-apim/all-in-one/Docker/Docker

docker build -t <your-dockerhub-username>/wso2am:4.5.0-custom .
docker push <your-dockerhub-username>/wso2am:4.5.0-custom

# Get the image digest (needed in values.yaml)
docker pull <your-dockerhub-username>/wso2am:4.5.0-custom
# Note the: Digest: sha256:xxxx...
```

### Gateway image

```bash
cd helm-apim/all-in-one/Docker

docker build -f Dockerfile-gw -t <your-dockerhub-username>/wso2am-universal-gw:4.5.0-custom .
docker push <your-dockerhub-username>/wso2am-universal-gw:4.5.0-custom

# Get the image digest
docker pull <your-dockerhub-username>/wso2am-universal-gw:4.5.0-custom
# Note the: Digest: sha256:xxxx...
```

Update the digests in the values files:

| File | Field | Value |
|------|-------|-------|
| `default_values.yaml` | `wso2.deployment.image.digest` | digest from all-in-one image |
| `default_gw_values.yaml` | `wso2.deployment.image.digest` | digest from GW image |

---

## Step 2 — Deploy MySQL

MySQL is deployed as a StatefulSet with a persistent volume. Init scripts automatically create
the required databases, users, and schemas on first boot.

```bash
kubectl apply -f helm-apim/docs/am-pattern-2-all-in-one_GW/mysql.yaml

# Wait for MySQL to be ready
kubectl get pods -n wso2 -w
# mysql-0   2/2   Running   0   — ready when 2/2
```

> MySQL only runs the init scripts on the **first boot** (when the PVC is empty).
> On subsequent restarts the data is preserved from the PVC.

---

## Step 3 — Deploy All-in-One APIM

This Helm install deploys:
- APIM all-in-one pod (Publisher, DevPortal, Key Manager, Traffic Manager)
- Istio `Gateway` resource (entry point for `am.wso2.com` and `gw.wso2.com`)
- Istio `VirtualService` routing `am.wso2.com` → APIM service port 9443

```bash
helm install apim helm-apim/all-in-one \
  -f helm-apim/docs/am-pattern-2-all-in-one_GW/default_values.yaml \
  -n wso2
```

---

## Step 4 — Deploy Gateway

This Helm install deploys:
- Universal Gateway pod
- Istio `VirtualService` routing `gw.wso2.com` → Gateway service port 8243

```bash
helm install apim-gw helm-apim/distributed/gateway \
  -f helm-apim/docs/am-pattern-2-all-in-one_GW/default_gw_values.yaml \
  -n wso2
```

---

## Step 5 — Verify All Pods Are Running

```bash
kubectl get pods -n wso2
```

Expected output:

```
NAME                                                      READY   STATUS    RESTARTS   AGE
apim-gw-wso2am-universal-gw-deployment-xxxx               2/2     Running   0          2m
apim-wso2am-all-in-one-am-deployment-1-xxxx               2/2     Running   0          9m
mysql-0                                                   2/2     Running   0          12m
```

> `2/2` = application container + Istio sidecar (`istio-proxy`). See `deployment-guide.md` Section 11.

Also verify Istio resources were created:

```bash
kubectl get gateway,virtualservice -n wso2
```

---

## Step 6 — Local Browser Access Setup (Kind/Docker cluster only)

> Skip this step if you are on a cloud cluster with a real LoadBalancer — Istio will have an EXTERNAL-IP.

On a Kind cluster the node IP is inside Docker and not reachable from the host browser.
These three steps expose the portal to your browser through Istio properly.

### 6a — Update /etc/hosts

```bash
# Remove any old wso2 entries and add localhost mapping
sudo sed -i '/am.wso2.com\|gw.wso2.com/d' /etc/hosts
sudo bash -c 'echo "127.0.0.1  am.wso2.com gw.wso2.com" >> /etc/hosts'
```

### 6b — Start Istio port-forward

```bash
kubectl port-forward -n istio-system svc/istio-ingressgateway 30137:443 --address 0.0.0.0 &
```

### 6c — Redirect port 443 to 30137

```bash
sudo iptables -t nat -A OUTPUT -p tcp -d 127.0.0.1 --dport 443 -j REDIRECT --to-port 30137
```

> **Why iptables?** APIM generates redirect URLs without a port number (e.g. `https://am.wso2.com/publisher/`).
> The browser follows the redirect to port 443. The iptables rule transparently maps 443 → 30137
> so all traffic reaches the port-forward tunnel and goes through Istio with the correct SNI hostname.

---

## Step 7 — Access the Portals

Open in your browser:

| Portal | URL |
|--------|-----|
| Publisher | `https://am.wso2.com/publisher` |
| Developer Portal | `https://am.wso2.com/devportal` |
| Carbon Console | `https://am.wso2.com/carbon` |
| Gateway | `https://gw.wso2.com/` |

- Accept the self-signed certificate warning (Advanced → Proceed)
- Login with `admin` / `admin`

---

## Upgrade Commands

```bash
# Upgrade all-in-one
helm upgrade apim helm-apim/all-in-one \
  -f helm-apim/docs/am-pattern-2-all-in-one_GW/default_values.yaml \
  -n wso2

# Upgrade gateway
helm upgrade apim-gw helm-apim/distributed/gateway \
  -f helm-apim/docs/am-pattern-2-all-in-one_GW/default_gw_values.yaml \
  -n wso2
```

---

## Uninstall

```bash
helm uninstall apim -n wso2
helm uninstall apim-gw -n wso2
kubectl delete -f helm-apim/docs/am-pattern-2-all-in-one_GW/mysql.yaml

# Remove iptables rule
sudo iptables -t nat -D OUTPUT -p tcp -d 127.0.0.1 --dport 443 -j REDIRECT --to-port 30137

# To also delete MySQL data permanently
kubectl delete pvc mysql-data-mysql-0 -n wso2
```

---

## File Reference

```
helm-apim/
├── all-in-one/                          # All-in-one Helm chart (local)
│   ├── confs/log4j2.properties          # Custom log4j2 config
│   ├── templates/am/wso2am-istio.yaml   # Istio Gateway + VirtualService (am.wso2.com)
│   └── Docker/
│       ├── Docker/Dockerfile            # All-in-one custom image (adds MySQL JDBC jar)
│       └── Dockerfile-gw               # Gateway custom image (adds MySQL JDBC jar)
├── distributed/gateway/                 # Gateway Helm chart (local)
│   └── templates/gateway/
│       └── wso2am-gateway-istio-vs.yaml # Istio VirtualService (gw.wso2.com)
├── istio/
│   └── wso2-istio-gateway.yaml          # Standalone Istio config (reference only — now managed by Helm)
└── docs/am-pattern-2-all-in-one_GW/
    ├── default_values.yaml              # All-in-one Helm values
    ├── default_gw_values.yaml           # Gateway Helm values
    ├── mysql.yaml                       # MySQL StatefulSet + PVC + init schemas
    └── guide/
        ├── quickstart.md                # This file — deployment steps
        ├── deployment-guide.md          # Full detailed deployment guide
        └── istio-guide.md              # Istio configuration explained
```
