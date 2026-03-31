# WSO2 API Manager 4.5 — All-in-One + Gateway Deployment Guide

This guide covers the full end-to-end deployment of WSO2 API Manager 4.5 on Kubernetes using:

- **Pattern**: All-in-one node (Control Plane + Traffic Manager + Key Manager + Publisher/DevPortal) + Separate Universal Gateway node
- **Database**: MySQL 8.0 (StatefulSet with persistent storage, auto-initialized schemas)
- **Ingress**: Istio (TLS passthrough) — **not** nginx
- **Custom images**: Built with MySQL JDBC driver bundled in (required since the base WSO2 images do not include it)

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Prerequisites](#2-prerequisites)
3. [Custom Docker Image Build](#3-custom-docker-image-build)
4. [MySQL Deployment (Persistent + Auto-Init)](#4-mysql-deployment-persistent--auto-init)
5. [Istio Gateway Setup](#5-istio-gateway-setup)
6. [All-in-One APIM Deployment](#6-all-in-one-apim-deployment)
7. [Gateway Deployment](#7-gateway-deployment)
8. [Access the Portals](#8-access-the-portals)
9. [Helm Upgrade Reference](#9-helm-upgrade-reference)
10. [Troubleshooting](#10-troubleshooting)
11. [Understanding kubectl get pods Output](#11-understanding-kubectl-get-pods-output)

---

## 1. Architecture Overview

```
                    ┌─────────────────────────────────────────┐
                    │           Kubernetes Cluster             │
                    │                                          │
  Client            │  Istio IngressGateway (NodePort :30137) │
  ──────────────────►  am.wso2.com ──► APIM All-in-One :9443  │
  https://am.wso2.com│  gw.wso2.com ──► Gateway Node  :8243   │
  https://gw.wso2.com│                                         │
                    │  ┌──────────────────────────────────┐   │
                    │  │  APIM All-in-One Pod              │   │
                    │  │  (Publisher, DevPortal, KM, TM)  │──►│──► MySQL :3306
                    │  └──────────────────────────────────┘   │       │
                    │  ┌──────────────────────────────────┐   │       │
                    │  │  Gateway Pod (Universal GW)       │   │   shared_db
                    │  │  Pulls artifacts from All-in-One  │   │   apim_db
                    │  └──────────────────────────────────┘   │
                    └─────────────────────────────────────────┘
```

**Namespace**: `wso2` (set as default)

---

## 2. Prerequisites

- Kubernetes cluster with Istio installed
- `kubectl` configured and namespace `wso2` set as default
- Helm 3 installed
- Docker Hub account (to push custom images)
- Local clone of the helm chart repo at `/home/wso2/RMM/helm-apim`
- Storage class `rancher.io/local-path` available (for MySQL PVC)

### Set default namespace

```bash
kubectl config set-context --current --namespace=wso2
```

### Verify Istio is installed

```bash
kubectl get pods -n istio-system
# istio-ingressgateway and istiod should be Running
```

---

## 3. Custom Docker Image Build

The base WSO2 APIM images from `docker.wso2.com` do **not** include the MySQL JDBC driver. Since we use MySQL as the database, we must build custom images that include `mysql-connector-java-8.0.28.jar`.

### 3.1 All-in-One Image

**Dockerfile** (`all-in-one/Docker/Docker/Dockerfile`):

```dockerfile
FROM docker.wso2.com/wso2am:4.5.0.0

ARG USER=wso2carbon
ARG USER_HOME=/home/${USER}
ARG WSO2_SERVER_NAME=wso2am
ARG WSO2_SERVER_VERSION=4.5.0
ARG WSO2_SERVER=${WSO2_SERVER_NAME}-${WSO2_SERVER_VERSION}
ARG WSO2_SERVER_HOME=${USER_HOME}/${WSO2_SERVER}

# Copy JDBC MySQL driver
ADD --chown=wso2carbon:wso2 \
  https://repo1.maven.org/maven2/mysql/mysql-connector-java/8.0.28/mysql-connector-java-8.0.28.jar \
  ${WSO2_SERVER_HOME}/repository/components/lib/
```

**Build and push:**

```bash
cd /home/wso2/RMM/helm-apim/all-in-one/Docker/Docker

docker build -t harshana0815/wso2am:4.5.0-custom .
docker push harshana0815/wso2am:4.5.0-custom

# Get the digest after push (needed for values.yaml)
docker inspect --format='{{index .RepoDigests 0}}' harshana0815/wso2am:4.5.0-custom
# OR
docker pull harshana0815/wso2am:4.5.0-custom
# Look for "Digest: sha256:..." in pull output
```

> **Image digest used**: `sha256:22690be9ac184edb7c2ee0cb74f0d53c487ab7809104a162787a92da91151ccc`
> **Docker Hub repo**: `harshana0815/wso2am`

### 3.2 Gateway Image

**Dockerfile** (`all-in-one/Docker/Dockerfile-gw`):

```dockerfile
FROM docker.wso2.com/wso2am-universal-gw:4.5.0.41

ARG USER_HOME=/home/wso2carbon
ARG WSO2_SERVER_NAME=wso2am-universal-gw
ARG WSO2_SERVER_VERSION=4.5.0
ARG WSO2_SERVER=${WSO2_SERVER_NAME}-${WSO2_SERVER_VERSION}
ARG WSO2_SERVER_HOME=${USER_HOME}/${WSO2_SERVER}

# Add MySQL JDBC Driver
ADD --chown=wso2carbon:wso2 \
  https://repo1.maven.org/maven2/mysql/mysql-connector-java/8.0.28/mysql-connector-java-8.0.28.jar \
  ${WSO2_SERVER_HOME}/repository/components/lib
```

**Build and push:**

```bash
cd /home/wso2/RMM/helm-apim/all-in-one/Docker

docker build -f Dockerfile-gw -t harshana0815/wso2am-universal-gw:4.5.0.41-custom .
docker push harshana0815/wso2am-universal-gw:4.5.0.41-custom

# Get digest
docker pull harshana0815/wso2am-universal-gw:4.5.0.41-custom
```

> **Image digest used**: `sha256:45303c232180f8c4cd98372b58406a8d947a215b83d63ae5eb7e9a8f6ff93a7e`
> **Docker Hub repo**: `harshana0815/wso2am-universal-gw`

---

## 4. MySQL Deployment (Persistent + Auto-Init)

MySQL is deployed as a StatefulSet with:
- A 5Gi PVC so data survives pod restarts
- Init scripts in `/docker-entrypoint-initdb.d/` that run **only on first startup** (when `/var/lib/mysql` is empty)
- Both `shared_db` and `apim_db` schemas auto-created on first boot
- Istio sidecar **disabled** on the MySQL pod (prevents init script deadlocks)

### Deploy MySQL

The single file `mysql.yaml` in this directory contains: Secret, headless Service, ConfigMap (init scripts + SQL schemas), and StatefulSet.

```bash
kubectl apply -f /home/wso2/RMM/helm-apim/docs/am-pattern-2-all-in-one_GW/mysql.yaml
```

### Verify MySQL is up

```bash
kubectl get pods -n wso2
# mysql-0   2/2   Running   0   ...

# Check init logs (first startup only)
kubectl logs mysql-0 -c mysql -n wso2 | grep -E "Creating|Running|complete"
```

### MySQL credentials

| Purpose       | Database    | Username      | Password      |
|---------------|-------------|---------------|---------------|
| Shared DB     | `shared_db` | `sharedadmin` | `sharedadmin` |
| APIM DB       | `apim_db`   | `apimadmin`   | `apimadmin`   |
| Root          | —           | `root`        | `root`        |

### JDBC URL format (in values YAML)

> **Important**: The APIM all-in-one chart converts `deployment.toml` → `master-datasources.xml`.
> `master-datasources.xml` is XML, so `&` in JDBC URLs **must** be written as `&amp;`.

```yaml
url: "jdbc:mysql://mysql.wso2.svc.cluster.local:3306/apim_db?useSSL=false&amp;allowPublicKeyRetrieval=true"
url: "jdbc:mysql://mysql.wso2.svc.cluster.local:3306/shared_db?useSSL=false&amp;allowPublicKeyRetrieval=true"
```

---

## 5. Istio Gateway Setup

We use Istio instead of nginx ingress. The Gateway is configured for TLS passthrough on port 443, so APIM terminates TLS itself using its built-in keystore.

### Apply Istio resources

```bash
kubectl apply -f /home/wso2/RMM/helm-apim/istio/wso2-istio-gateway.yaml
```

This creates:
- `Gateway` resource: TLS passthrough on port 443 for `am.wso2.com` and `gw.wso2.com`
- `VirtualService` for `am.wso2.com` → `apim-wso2am-all-in-one-am-service:9443`
- `VirtualService` for `gw.wso2.com` → `apim-gw-wso2am-universal-gw-service:8243`

### Get Istio NodePort

```bash
kubectl get svc istio-ingressgateway -n istio-system
# Note the NodePort for port 443 (e.g. 30137)
```

### Making the Portal Accessible from a Local Browser (Kind/Docker cluster)

When running on a Kind cluster, the Kubernetes node IP (e.g. `172.18.0.2`) lives inside a Docker bridge network and is **not reachable** from the host browser directly. The following steps expose Istio to the host machine properly.

#### Why this matters — the full traffic flow

```
Browser (https://am.wso2.com)
        │
        │ DNS resolves am.wso2.com → 127.0.0.1  (/etc/hosts)
        ▼
localhost:443
        │
        │ iptables NAT rule redirects 443 → 30137
        ▼
localhost:30137
        │
        │ kubectl port-forward tunnel
        ▼
Istio IngressGateway (inside cluster)
        │
        │ TLS passthrough — SNI=am.wso2.com matched → routes to APIM service
        ▼
apim-wso2am-all-in-one-am-service:9443
        │
        ▼
APIM Pod (terminates TLS, serves Publisher/DevPortal)
```

> **Why iptables?** APIM internally generates redirect URLs using just the hostname without a port
> (e.g. `https://am.wso2.com/publisher/`). If the port-forward is on `:30137`, the browser follows
> the redirect to port 443 and fails. The iptables rule silently redirects port 443 → 30137 on the
> loopback interface so all traffic (including redirects) reaches the port-forward.

> **Why SNI matters?** Istio uses TLS passthrough with SNI-based routing. It reads the hostname from
> the TLS handshake (`am.wso2.com`) to decide which backend to route to. The `/etc/hosts` entry must
> point to `127.0.0.1` (not the node IP) so the browser connects through the port-forward tunnel
> while still sending `SNI=am.wso2.com` that Istio can match.

#### Step 1 — Set /etc/hosts to localhost

```bash
# Remove any existing wso2 entries and add fresh ones pointing to 127.0.0.1
sudo sed -i '/am.wso2.com\|gw.wso2.com/d' /etc/hosts
sudo bash -c 'echo "127.0.0.1  am.wso2.com gw.wso2.com" >> /etc/hosts'

# Verify
cat /etc/hosts | grep wso2
# Expected: 127.0.0.1  am.wso2.com gw.wso2.com
```

#### Step 2 — Start Istio port-forward

```bash
kubectl port-forward -n istio-system svc/istio-ingressgateway 30137:443 --address 0.0.0.0 &
```

#### Step 3 — Redirect port 443 to 30137 via iptables

```bash
sudo iptables -t nat -A OUTPUT -p tcp -d 127.0.0.1 --dport 443 -j REDIRECT --to-port 30137
```

#### Step 4 — Verify from terminal

```bash
curl -sk -o /dev/null -w "%{http_code}" --resolve am.wso2.com:443:127.0.0.1 https://am.wso2.com/publisher
# Expected: 302 (redirect to login page — means it's working)
```

---

## 6. All-in-One APIM Deployment

We use the **local Helm chart** (not `wso2/wso2am-all-in-one` from the Helm repo) so that the custom `log4j2.properties` file in `all-in-one/confs/` is picked up automatically.

### Install

```bash
helm install apim /home/wso2/RMM/helm-apim/all-in-one \
  -f /home/wso2/RMM/helm-apim/docs/am-pattern-2-all-in-one_GW/default_values.yaml \
  -n wso2
```

### Key settings in `default_values.yaml`

| Setting | Value |
|---|---|
| Image | `docker.io/harshana0815/wso2am@sha256:22690be9...` |
| `apim_db` URL | `jdbc:mysql://mysql.wso2.svc.cluster.local:3306/apim_db?useSSL=false&amp;allowPublicKeyRetrieval=true` |
| `shared_db` URL | `jdbc:mysql://mysql.wso2.svc.cluster.local:3306/shared_db?useSSL=false&amp;allowPublicKeyRetrieval=true` |
| Startup probe | `initialDelaySeconds: 60`, `periodSeconds: 15`, `failureThreshold: 20` |
| Ingress | Disabled (Istio handles routing) |

> **Startup probe note**: APIM takes ~3–5 minutes to start. The startup probe is set to
> `60 + (20 × 15) = 360 seconds` maximum, which is sufficient.
> The original helm chart default (`failureThreshold: 5, periodSeconds: 10` = 110s) was too tight and caused restart loops.

### Verify

```bash
kubectl get pods -n wso2
# apim-wso2am-all-in-one-am-deployment-1-xxxxxx   2/2   Running   0   ...

kubectl logs -f deployment/apim-wso2am-all-in-one-am-deployment-1 -c wso2am -n wso2 | grep "API Manager started"
```

---

## 7. Gateway Deployment

### Install

```bash
helm install apim-gw /home/wso2/RMM/helm-apim/distributed/gateway \
  -f /home/wso2/RMM/helm-apim/docs/am-pattern-2-all-in-one_GW/default_gw_values.yaml \
  -n wso2
```

### Key settings in `default_gw_values.yaml`

| Setting | Value |
|---|---|
| Image | `docker.io/harshana0815/wso2am-universal-gw@sha256:45303c23...` |
| `km.serviceUrl` | `apim-wso2am-all-in-one-am-service` |
| `throttling.serviceUrl` | `apim-wso2am-all-in-one-am-service` |
| `eventhub.enabled` | `true` |
| `eventhub.serviceUrl` | `apim-wso2am-all-in-one-am-service` |
| `shared_db` URL | `jdbc:mysql://mysql.wso2.svc.cluster.local:3306/shared_db?useSSL=false&amp;allowPublicKeyRetrieval=true` |
| `websocket.enabled` | `false` |
| `websub.enabled` | `false` |
| Replicas | `1` |

### Verify

```bash
kubectl get pods -n wso2
# apim-gw-wso2am-universal-gw-deployment-xxxxxx   2/2   Running   0   ...
```

---

## 8. Access the Portals

Once both pods are `2/2 Running` and the steps in Section 5 (port-forward + iptables) are done:

| Portal | URL |
|--------|-----|
| Publisher | `https://am.wso2.com/publisher` |
| Developer Portal | `https://am.wso2.com/devportal` |
| Carbon Console | `https://am.wso2.com/carbon` |
| Gateway endpoint | `https://gw.wso2.com/` |

Default credentials: `admin` / `admin`

> Accept the self-signed certificate warning in your browser (click Advanced → Proceed).

### Checklist before opening browser

- [ ] `kubectl get pods -n wso2` — all pods `2/2 Running`
- [ ] `/etc/hosts` has `127.0.0.1  am.wso2.com gw.wso2.com`
- [ ] `kubectl port-forward` running for Istio IngressGateway on port 30137
- [ ] `iptables` rule redirecting `443 → 30137` is active

---

## 9. Helm Upgrade Reference

### Upgrade all-in-one (e.g. after changing default_values.yaml)

```bash
helm upgrade apim /home/wso2/RMM/helm-apim/all-in-one \
  -f /home/wso2/RMM/helm-apim/docs/am-pattern-2-all-in-one_GW/default_values.yaml \
  -n wso2
```

### Upgrade gateway

```bash
helm upgrade apim-gw /home/wso2/RMM/helm-apim/distributed/gateway \
  -f /home/wso2/RMM/helm-apim/docs/am-pattern-2-all-in-one_GW/default_gw_values.yaml \
  -n wso2
```

### Uninstall everything

```bash
helm uninstall apim -n wso2
helm uninstall apim-gw -n wso2
kubectl delete -f /home/wso2/RMM/helm-apim/docs/am-pattern-2-all-in-one_GW/mysql.yaml
kubectl delete -f /home/wso2/RMM/helm-apim/istio/wso2-istio-gateway.yaml
# To also wipe MySQL data:
kubectl delete pvc mysql-data-mysql-0 -n wso2
```

---

## 10. Troubleshooting

### Pod keeps restarting (CrashLoopBackOff)

Check if the startup probe is timing out before APIM finishes starting:

```bash
kubectl describe pod <pod-name> -n wso2 | grep -A5 "Startup\|Liveness\|Events"
```

Fix: ensure `startupProbe.failureThreshold: 20` and `periodSeconds: 15` in `default_values.yaml`.

---

### DB connection refused / Access denied

```bash
# Check MySQL is running
kubectl get pods -n wso2 | grep mysql

# Verify users exist
kubectl exec -it mysql-0 -n wso2 -- mysql -uroot -proot -e "SELECT user, host FROM mysql.user;"

# Verify grants
kubectl exec -it mysql-0 -n wso2 -- mysql -uroot -proot -e "SHOW GRANTS FOR 'apimadmin'@'%';"
kubectl exec -it mysql-0 -n wso2 -- mysql -uroot -proot -e "SHOW GRANTS FOR 'sharedadmin'@'%';"
```

If grants are missing (only possible if PVC was deleted and MySQL re-initialized incorrectly), re-apply:

```bash
kubectl exec -it mysql-0 -n wso2 -- mysql -uroot -proot -e "
  GRANT ALL PRIVILEGES ON shared_db.* TO 'sharedadmin'@'%';
  GRANT ALL PRIVILEGES ON apim_db.* TO 'apimadmin'@'%';
  FLUSH PRIVILEGES;
"
```

---

### `&allowPublicKeyRetrieval=true` XML parse error in GW logs

The Gateway reads `master-datasources.xml`, which is XML. A bare `&` in a JDBC URL is invalid XML.
Always use `&amp;` in the `url:` fields inside `default_gw_values.yaml` and `default_values.yaml`.

```yaml
# WRONG
url: "jdbc:mysql://mysql:3306/shared_db?useSSL=false&allowPublicKeyRetrieval=true"

# CORRECT
url: "jdbc:mysql://mysql:3306/shared_db?useSSL=false&amp;allowPublicKeyRetrieval=true"
```

---

### Ingress hostname conflicts on upgrade

If upgrading from a version that had nginx ingress resources, conflicts can occur.
Disable ingress in the all-in-one chart (Istio handles routing):

```bash
helm upgrade apim /home/wso2/RMM/helm-apim/all-in-one \
  -f default_values.yaml \
  --set kubernetes.ingress.active=false \
  -n wso2
```

---

### log4j2.properties not picked up

The custom `log4j2.properties` at `all-in-one/confs/log4j2.properties` is only mounted when using the **local chart path**.
Using `wso2/wso2am-all-in-one` from the Helm repo will **not** pick up local conf files.

Always install/upgrade using:
```bash
helm install apim /home/wso2/RMM/helm-apim/all-in-one ...   # local path, not wso2/wso2am-all-in-one
```

---

### Check APIM startup logs

```bash
kubectl logs -f -n wso2 deployment/apim-wso2am-all-in-one-am-deployment-1 -c wso2am 2>&1 | tail -100
```

---

## 11. Understanding `kubectl get pods` Output

When you run `kubectl get pods -n wso2` you will see output like:

```
NAME                                                      READY   STATUS    RESTARTS   AGE
apim-gw-wso2am-universal-gw-deployment-5bc8bd78c5-plrjx   2/2     Running   0          2m
apim-wso2am-all-in-one-am-deployment-1-856ddd9679-9qtjl   2/2     Running   0          9m
mysql-0                                                   2/2     Running   0          17m
```

### What does `2/2` mean?

`2/2` means **2 containers running inside 1 pod** — not 2 pods.

Each pod has 2 containers running side by side:

| Container | What it is |
|-----------|-----------|
| `wso2am` / `wso2am-universal-gw` | The actual WSO2 APIM / Gateway application |
| `istio-proxy` | The Istio sidecar (Envoy proxy) automatically injected by Istio |

Istio automatically injects a sidecar proxy into every pod in namespaces labelled `istio-injection=enabled`. You don't configure it manually — Istio does it automatically.

To confirm the container names inside a pod:

```bash
kubectl get pod <pod-name> -n wso2 -o jsonpath='{.spec.containers[*].name}'
# Output: wso2am-universal-gw istio-proxy
```

### What does `1/2` mean?

If a pod shows `1/2` it means one container has started but the other hasn't yet. This is normal briefly during startup — the app container typically takes longer than the Istio sidecar to become ready.

> **Note**: MySQL pods also show `2/2` for the same reason — the MySQL container + the Istio sidecar.
> However, MySQL has `sidecar.istio.io/inject: "false"` set in `mysql.yaml` to prevent the sidecar from
> interfering with the DB init scripts. If MySQL shows `2/2` it means the annotation wasn't applied — verify with:
> ```bash
> kubectl get pod mysql-0 -n wso2 -o jsonpath='{.spec.containers[*].name}'
> # Should return: mysql  (only 1 container)
> ```

---

## File Reference

| File | Purpose |
|------|---------|
| `docs/am-pattern-2-all-in-one_GW/default_values.yaml` | All-in-one Helm values |
| `docs/am-pattern-2-all-in-one_GW/default_gw_values.yaml` | Gateway Helm values |
| `docs/am-pattern-2-all-in-one_GW/mysql.yaml` | Complete MySQL setup (Secret + Service + ConfigMap + StatefulSet) |
| `istio/wso2-istio-gateway.yaml` | Istio Gateway + VirtualServices |
| `all-in-one/Docker/Docker/Dockerfile` | All-in-one custom image (adds MySQL JDBC jar) |
| `all-in-one/Docker/Dockerfile-gw` | Gateway custom image (adds MySQL JDBC jar) |
| `all-in-one/confs/log4j2.properties` | Custom log4j2 config (mounted by local chart) |
