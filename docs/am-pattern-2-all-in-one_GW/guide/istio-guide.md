# Istio Configuration Guide — WSO2 APIM

This document explains the Istio setup used for WSO2 API Manager, what each resource does,
how traffic flows through it, and useful commands to inspect and debug the configuration.

---

## Table of Contents

1. [What is Istio and Why We Use It](#1-what-is-istio-and-why-we-use-it)
2. [Istio Components in This Setup](#2-istio-components-in-this-setup)
3. [Configuration File Explained](#3-configuration-file-explained)
4. [Traffic Flow — Step by Step](#4-traffic-flow--step-by-step)
5. [TLS Passthrough vs TLS Termination](#5-tls-passthrough-vs-tls-termination)
6. [Sidecar Injection](#6-sidecar-injection)
7. [Local Access Setup (Kind/Docker Cluster)](#7-local-access-setup-kinddocker-cluster)
8. [Useful Commands to Inspect Istio](#8-useful-commands-to-inspect-istio)

---

## 1. What is Istio and Why We Use It

Istio is a **service mesh** — it sits between your services and handles all network traffic going in and out of your pods. It adds:

- **Traffic routing** — control where requests go based on hostname, headers, weights etc.
- **Security** — mutual TLS between services
- **Observability** — access logs, metrics, tracing
- **Ingress control** — replace nginx ingress with Istio IngressGateway

In this setup we use Istio specifically to **replace nginx ingress** as the entry point into the cluster for browser traffic to the APIM portals and the Gateway node.

---

## 2. Istio Components in This Setup

```
                          ┌─────────────────────────────────────────────────┐
                          │                 Kubernetes Cluster               │
                          │                                                  │
  Browser                 │  ┌─────────────────────────────────────────────┐│
  https://am.wso2.com ───►│  │         Istio IngressGateway Pod            ││
                          │  │  (istio-system namespace)                   ││
                          │  │  Listens on NodePort 30137 → port 443       ││
                          │  └──────────────┬──────────────────────────────┘│
                          │                 │                                │
                          │         reads SNI hostname                       │
                          │        from TLS handshake                        │
                          │                 │                                │
                          │    ┌────────────▼────────────┐                  │
                          │    │     wso2-gateway         │                  │
                          │    │  (Gateway resource)      │                  │
                          │    │  Defines which hosts     │                  │
                          │    │  are allowed in          │                  │
                          │    └────────────┬────────────┘                  │
                          │                 │                                │
                          │    ┌────────────▼────────────┐                  │
                          │    │   VirtualService         │                  │
                          │    │  (routing rules)         │                  │
                          │    │  am.wso2.com → :9443     │                  │
                          │    │  gw.wso2.com → :8243     │                  │
                          │    └────────────┬────────────┘                  │
                          │                 │                                │
                          │    ┌────────────▼────────────┐                  │
                          │    │   APIM / GW Service     │                  │
                          │    │   (Kubernetes Service)  │                  │
                          │    └────────────┬────────────┘                  │
                          │                 │                                │
                          │    ┌────────────▼────────────┐                  │
                          │    │     APIM / GW Pod        │                  │
                          │    │  (terminates TLS itself) │                  │
                          │    └─────────────────────────┘                  │
                          └─────────────────────────────────────────────────┘
```

There are **3 Istio resources** involved:

| Resource | Kind | Purpose |
|----------|------|---------|
| `wso2-gateway` | `Gateway` | Defines the entry point — which ports and hostnames Istio listens on |
| `wso2-am-vs` | `VirtualService` | Routing rule — traffic for `am.wso2.com` goes to APIM service port 9443 |
| `wso2-gw-vs` | `VirtualService` | Routing rule — traffic for `gw.wso2.com` goes to GW service port 8243 |

---

## 3. Configuration File Explained

File: `istio/wso2-istio-gateway.yaml`

### Part 1 — Gateway

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: wso2-gateway
  namespace: wso2
spec:
  selector:
    istio: ingressgateway        # Targets the Istio IngressGateway pod in istio-system
  servers:
    - port:
        number: 443              # Listen on port 443 (HTTPS)
        name: https-am
        protocol: HTTPS
      tls:
        mode: PASSTHROUGH        # Do NOT decrypt TLS — pass raw TCP to the backend
      hosts:
        - "am.wso2.com"          # Only accept traffic for this hostname

    - port:
        number: 443
        name: https-gw
        protocol: HTTPS
      tls:
        mode: PASSTHROUGH
      hosts:
        - "gw.wso2.com"          # Only accept traffic for this hostname
```

**What this does:**
- Tells the Istio IngressGateway pod to listen on port 443
- Accepts connections for `am.wso2.com` and `gw.wso2.com`
- `PASSTHROUGH` mode means Istio does **not** decrypt the TLS traffic — it forwards the raw encrypted bytes to the backend pod, which decrypts it using its own certificate (WSO2's built-in keystore)

---

### Part 2 — VirtualService for APIM Portals

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: wso2-am-vs
  namespace: wso2
spec:
  hosts:
    - "am.wso2.com"              # This rule applies to traffic for am.wso2.com
  gateways:
    - wso2-gateway               # Only apply this rule for traffic coming through the Gateway above
  tls:
    - match:
        - port: 443
          sniHosts:
            - "am.wso2.com"      # Match based on the SNI hostname in the TLS handshake
      route:
        - destination:
            host: apim-wso2am-all-in-one-am-service   # Kubernetes service name to route to
            port:
              number: 9443       # Port on that service
```

**What this does:**
- When traffic arrives at the Gateway for `am.wso2.com` on port 443, forward it to the Kubernetes service `apim-wso2am-all-in-one-am-service` on port `9443`
- The match uses `sniHosts` — the hostname that the browser sends inside the TLS handshake

---

### Part 3 — VirtualService for Gateway Node

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: wso2-gw-vs
  namespace: wso2
spec:
  hosts:
    - "gw.wso2.com"
  gateways:
    - wso2-gateway
  tls:
    - match:
        - port: 443
          sniHosts:
            - "gw.wso2.com"      # Match traffic for gw.wso2.com
      route:
        - destination:
            host: apim-gw-wso2am-universal-gw-service   # GW Kubernetes service
            port:
              number: 8243       # Gateway HTTPS port
```

**What this does:**
- Same pattern as above, but routes `gw.wso2.com` traffic to the Universal Gateway service on port `8243`

---

## 4. Traffic Flow — Step by Step

When you open `https://am.wso2.com/publisher` in a browser:

```
Step 1 — DNS
  Browser looks up am.wso2.com
  /etc/hosts returns 127.0.0.1

Step 2 — TCP connection
  Browser connects to 127.0.0.1:443

Step 3 — iptables redirect (local machine)
  iptables NAT rule redirects :443 → :30137

Step 4 — port-forward tunnel
  kubectl port-forward forwards :30137 → Istio IngressGateway inside the cluster

Step 5 — TLS Client Hello (SNI)
  Browser starts TLS handshake
  Sends SNI = "am.wso2.com" inside the Client Hello packet

Step 6 — Istio Gateway matches
  Gateway resource sees the connection on port 443
  SNI = "am.wso2.com" matches the hosts list → allowed in

Step 7 — VirtualService routes
  VirtualService wso2-am-vs matches sniHosts: am.wso2.com
  Routes to → apim-wso2am-all-in-one-am-service:9443

Step 8 — APIM Pod
  APIM pod receives the raw TLS bytes
  Decrypts using its own wso2carbon.jks keystore
  Serves the Publisher/DevPortal page
```

---

## 5. TLS Passthrough vs TLS Termination

This is an important concept to understand.

| Mode | Who decrypts TLS? | Certificate lives where? |
|------|-------------------|--------------------------|
| **PASSTHROUGH** (what we use) | The backend pod (APIM) | Inside APIM's keystore (`wso2carbon.jks`) |
| **TERMINATE** | Istio IngressGateway | A Kubernetes TLS Secret mounted on Istio |

**Why we use PASSTHROUGH:**
- WSO2 APIM manages its own TLS certificate and keystore internally
- We don't need to extract and manage certificates separately in Kubernetes Secrets
- Simpler setup — APIM handles everything end-to-end

**The trade-off:**
- Istio cannot inspect the traffic (it's still encrypted when it passes through)
- You cannot apply HTTP-level Istio features (like header-based routing, retries) since Istio never sees the decrypted HTTP

---

## 6. Sidecar Injection

When Istio is installed, it automatically injects a **sidecar proxy** (`istio-proxy` / Envoy) into every pod in namespaces labelled `istio-injection=enabled`.

```bash
# Check if the wso2 namespace has injection enabled
kubectl get namespace wso2 --show-labels
# Look for: istio-injection=enabled
```

This is why `kubectl get pods -n wso2` shows `2/2` — two containers per pod:

| Container | Role |
|-----------|------|
| `wso2am` | The actual APIM application |
| `istio-proxy` | Envoy sidecar — handles all inbound/outbound network traffic for the pod |

### MySQL sidecar disabled

MySQL has the sidecar explicitly disabled:

```yaml
# In mysql.yaml StatefulSet spec
annotations:
  sidecar.istio.io/inject: "false"
```

**Why:** The MySQL init scripts run during container startup via `/docker-entrypoint-initdb.d/`. If the Istio sidecar is injected, it initializes after the app container starts, causing a brief window where the init scripts try to make network calls before the sidecar is ready — leading to failures.

---

## 7. Local Access Setup (Kind/Docker Cluster)

On a Kind cluster the Istio IngressGateway gets no real external IP (`EXTERNAL-IP: <pending>`). Use these steps every time you restart the cluster or the port-forward dies:

### Step 1 — Verify /etc/hosts

```bash
cat /etc/hosts | grep wso2
# Must show:
# 127.0.0.1  am.wso2.com gw.wso2.com
```

If missing or wrong:
```bash
sudo sed -i '/am.wso2.com\|gw.wso2.com/d' /etc/hosts
sudo bash -c 'echo "127.0.0.1  am.wso2.com gw.wso2.com" >> /etc/hosts'
```

### Step 2 — Start port-forward

```bash
kubectl port-forward -n istio-system svc/istio-ingressgateway 30137:443 --address 0.0.0.0 &
```

### Step 3 — Add iptables redirect

```bash
sudo iptables -t nat -A OUTPUT -p tcp -d 127.0.0.1 --dport 443 -j REDIRECT --to-port 30137
```

> **Why iptables?** APIM generates redirect URLs without a port number (e.g. `https://am.wso2.com/publisher/`).
> The browser follows the redirect to port 443. Without the iptables rule, nothing listens on 443 and
> the connection fails. The iptables rule transparently maps 443 → 30137 on loopback.

### Check the iptables rule is active

```bash
sudo iptables -t nat -L OUTPUT -n --line-numbers | grep 30137
```

### Remove the iptables rule (cleanup)

```bash
sudo iptables -t nat -D OUTPUT -p tcp -d 127.0.0.1 --dport 443 -j REDIRECT --to-port 30137
```

---

## 8. Useful Commands to Inspect Istio

### Check Istio system pods

```bash
kubectl get pods -n istio-system
# istiod and istio-ingressgateway should be Running
```

### Check Gateway and VirtualServices are applied

```bash
kubectl get gateway,virtualservice -n wso2
```

### Describe Gateway (see full config)

```bash
kubectl describe gateway wso2-gateway -n wso2
```

### Describe VirtualServices

```bash
kubectl describe virtualservice wso2-am-vs -n wso2
kubectl describe virtualservice wso2-gw-vs -n wso2
```

### Check sidecar injection per pod

```bash
kubectl get pods -n wso2 -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].name}{"\n"}{end}'
# APIM/GW pods: two containers (wso2am + istio-proxy)
# MySQL pod: one container (mysql only)
```

### Check all pods synced with Istio control plane

```bash
istioctl proxy-status
# All pods should show SYNCED across CDS, LDS, EDS, RDS columns
```

### Detect misconfigurations automatically

```bash
istioctl analyze -n wso2
# Reports issues like wrong hostnames, missing services, port mismatches
```

### View Istio sidecar logs for a pod

```bash
kubectl logs -n wso2 <pod-name> -c istio-proxy --tail=50
```

### View Istio IngressGateway logs (see incoming traffic)

```bash
kubectl logs -n istio-system deployment/istio-ingressgateway --tail=50
```

### Inspect how Istio routes traffic for a specific pod

```bash
istioctl proxy-config routes <pod-name> -n wso2
```
