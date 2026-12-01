# globally-hub-gitops

> **GitOps Repository** — Argo CD applications and environment-specific values for the globally-hub platform.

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

> **Note:** Add this line to `/etc/hosts` so staging/prod open directly in your browser:
> ```
> 127.0.0.1  staging.localhost prod.localhost grafana.doctor-on-call.com
> ```

> On AWS EC2, replace `localhost` with your EC2 public IP.

---

## Repository Structure

```
globally-hub-gitops/
├── bootstrap/
│   └── root-app.yaml                         # Argo CD App-of-Apps entry point
├── apps/
│   ├── frontend-staging.yaml                 # Frontend → staging namespace
│   ├── frontend-prod.yaml                    # Frontend → production namespace
│   ├── monitoring-kube-prometheus-stack.yaml  # Prometheus + Grafana + Alertmanager
│   ├── monitoring-loki.yaml                  # Loki log store
│   └── monitoring-alloy.yaml                 # Grafana Alloy (logs + metrics)
└── environments/
    ├── staging/app/values.yaml               # Staging image tag (auto-updated by CI)
    ├── prod/app/values.yaml                  # Production image tag (auto-updated by CI)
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
Git push to globally-hub-app
        │
        ▼
GitHub Actions builds image → pushes to ECR
        │
        ▼
Updates environments/staging/app/values.yaml (or prod)
        │
        ▼
Argo CD detects change → auto-syncs to Kubernetes
```

---

## Argo CD Applications

| Application | Namespace | Sync Wave | Chart Source |
| :--- | :--- | :--- | :--- |
| `frontend-staging` | `staging` | — | globally-hub-infra Helm |
| `frontend-prod` | `production` | — | globally-hub-infra Helm |
| `monitoring-kube-prometheus-stack` | `monitoring` | `1` | prometheus-community |
| `monitoring-loki` | `monitoring` | `2` | grafana |
| `monitoring-alloy` | `monitoring` | `3` | grafana |

> Sync waves ensure correct order: **Prometheus → Loki → Alloy**

---

## Monitoring Stack

| Component | Purpose | URL |
| :--- | :--- | :--- |
| **Prometheus** | Metrics collection & storage | http://localhost:9090 |
| **Grafana** | Dashboards & visualization | http://localhost:30300 — `admin` / `changeme123` |
| **Loki** | Log aggregation | Internal cluster only |
| **Alloy** | Log + metrics agent (DaemonSet) | Internal cluster only |
| **Alertmanager** | Alert routing | http://localhost:9093 |

### Grafana Alloy collects:
- Kubernetes pod logs (stdout/stderr) via `loki.source.kubernetes`
- File-based host logs (`/var/log/*.log`, `/var/log/syslog`) via `loki.source.file`
- Pod metrics via annotation scraping (`prometheus.io/scrape: "true"`)
- Alloy self-metrics → Prometheus remote_write

---

## CI Auto-Updates These Files

On every push to `globally-hub-app`, GitHub Actions automatically updates:

```yaml
# environments/staging/app/values.yaml  (or prod)
image:
  repository: <ECR_REGISTRY>/doctoroncall-frontend
  tag: "staging-abc1234"    # ← bumped automatically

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
