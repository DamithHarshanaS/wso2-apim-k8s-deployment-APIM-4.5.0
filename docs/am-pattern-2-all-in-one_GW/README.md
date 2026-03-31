# Pattern 2: WSO2 API Manager — All-in-One + Universal Gateway

Deploys WSO2 API Manager 4.5 with:
- **All-in-one node** — Control Plane, Traffic Manager, Key Manager, Publisher, DevPortal
- **Universal Gateway node** — Separate gateway for API traffic
- **MySQL** — Persistent database with auto-initialized schemas
- **Istio** — TLS passthrough ingress (replaces nginx)

---

## Files

| File | Purpose |
|------|---------|
| `default_values.yaml` | Helm values for all-in-one chart |
| `default_gw_values.yaml` | Helm values for Gateway chart |
| `mysql.yaml` | MySQL StatefulSet + PVC + init scripts + DB schemas |
| `guide/quickstart.md` | Step-by-step deployment guide |
| `guide/deployment-guide.md` | Full detailed guide |
| `guide/istio-guide.md` | Istio configuration explained |

---

## Deploy

```bash
# 1. Deploy MySQL
kubectl apply -f mysql.yaml

# 2. Deploy All-in-one
helm install apim ../../all-in-one \
  -f default_values.yaml \
  -n wso2

# 3. Deploy Gateway
helm install apim-gw ../../distributed/gateway \
  -f default_gw_values.yaml \
  -n wso2
```

For the full guide including custom image builds, local browser access setup, and troubleshooting,
see [guide/quickstart.md](guide/quickstart.md).

---

## Access

| Portal | URL |
|--------|-----|
| Publisher | `https://am.wso2.com/publisher` |
| Developer Portal | `https://am.wso2.com/devportal` |
| Carbon Console | `https://am.wso2.com/carbon` |
| Gateway | `https://gw.wso2.com/` |

Default credentials: `admin` / `admin`
