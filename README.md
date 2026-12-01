# globally-hub-gitops — GitOps Repository

Declarative Kubernetes deployment state managed entirely by **Argo CD** using the App-of-Apps pattern.

---

## Live Access URLs (Local)

| Service | URL | Username | Password |
| :--- | :--- | :--- | :--- |
| **Frontend** (Docker Compose) | http://localhost:3001 | — | — |
| **Frontend Staging** (Kubernetes) | http://staging.localhost | — | — |
| **Frontend Production** (Kubernetes) | http://prod.localhost | — | — |
| **ArgoCD UI** | http://localhost:30080 | `admin` | `E1fRDk6L1Oqg0wb-` |
| **Grafana** | http://localhost:30300 | `admin` | `changeme123` |
| **Prometheus** | http://localhost:9090 | — | — |
| **AlertManager** | http://localhost:9093 | — | — |

> Add this line to `/etc/hosts` to open staging/prod directly in browser:
> ```
> 127.0.0.1  staging.localhost prod.localhost grafana.doctor-on-call.com
> ```

> On AWS EC2, replace `localhost` with your EC2 public IP.

---

## Repository Structure

```
globally-hub-gitops/
├── bootstrap/
│   └── root-app.yaml                        # Argo CD App-of-Apps entry point
├── apps/
│   ├── frontend-staging.yaml                # Frontend → staging namespace
│   ├── frontend-prod.yaml                   # Frontend → production namespace
│   ├── monitoring-kube-prometheus-stack.yaml # Prometheus + Grafana + Alertmanager
│   ├── monitoring-loki.yaml                 # Loki log store
│   └── monitoring-alloy.yaml               # Grafana Alloy (logs + metrics)
└── environments/
    ├── staging/app/values.yaml              # Staging image tag + config (auto-updated by CI)
    ├── prod/app/values.yaml                 # Production image tag + config (auto-updated by CI)
    └── monitoring/
        ├── kube-prometheus-stack-values.yaml
        ├── loki-values.yaml
        └── alloy-values.yaml
```

---

## Bootstrap — First Time Setup

Apply the root App-of-Apps to Argo CD once:

```bash
kubectl apply -f bootstrap/root-app.yaml
```

Argo CD will automatically discover and deploy everything in `apps/`.

---

## Deployment Flow

```
GitHub Actions (CI) pushes new image tag
        │
        ▼
environments/staging/app/values.yaml  (or prod)
        │
        ▼
Argo CD detects change (60s reconciliation)
        │
        ▼
Auto-sync → rolling update in Kubernetes
```

---

## Argo CD Applications

| Application | Namespace | Sync Wave | Source |
| :--- | :--- | :--- | :--- |
| `frontend-staging` | `staging` | — | globally-hub-infra Helm chart |
| `frontend-prod` | `production` | — | globally-hub-infra Helm chart |
| `monitoring-kube-prometheus-stack` | `monitoring` | `1` | prometheus-community Helm chart |
| `monitoring-loki` | `monitoring` | `2` | grafana Helm chart |
| `monitoring-alloy` | `monitoring` | `3` | grafana Helm chart |

Sync waves ensure correct deployment order: **Prometheus → Loki → Alloy**

---

## Monitoring Stack

| Component | Purpose | Access |
| :--- | :--- | :--- |
| **Prometheus** | Metrics collection & storage | http://localhost:9090 |
| **Grafana** | Dashboards & visualization | http://localhost:30300 |
| **Loki** | Log aggregation & storage | Internal (port 3100) |
| **Alloy** | Log + metrics collection agent | Internal (port 12345) |
| **Alertmanager** | Alert routing | http://localhost:9093 |

### Grafana Alloy collects:
- Kubernetes pod logs (stdout/stderr) via `loki.source.kubernetes`
- File-based host logs (`/var/log/*.log`, `/var/log/syslog`) via `loki.source.file`
- Pod metrics via annotation-based scraping (`prometheus.io/scrape: "true"`)
- Alloy self-metrics forwarded to Prometheus remote_write

---

## Environment Values — Updated Automatically by CI/CD

`environments/staging/app/values.yaml` and `environments/prod/app/values.yaml` are automatically updated by GitHub Actions on every push:

```yaml
image:
  repository: <ECR_REGISTRY>/doctoroncall-frontend
  tag: "staging-abc1234"   # ← updated automatically

appConfig:
  env: "staging"
  version: "staging-abc1234"
```

---

## Related Repositories

| Repository | URL |
| :--- | :--- |
| Application (React frontend + CI/CD) | https://github.com/phuyalsandeep10/globally-hub-app |
| Infrastructure (Terraform + Ansible + Helm) | https://github.com/phuyalsandeep10/globally-hub-infra |
