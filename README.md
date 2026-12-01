# DoctorOnCall — GitOps Repository

Declarative Kubernetes & Monitoring state managed entirely by **Argo CD**.

---

## Structure

- **`bootstrap/root-app.yaml`**: Argo CD App-of-Apps entry point watching `apps/`.
- **`apps/`**: Argo CD `Application` manifests for:
  - `frontend-staging` (`staging` namespace)
  - `frontend-prod` (`production` namespace)
  - `monitoring-kube-prometheus-stack` (Prometheus, Grafana, Alertmanager, Node Exporter, Kube State Metrics in `monitoring` namespace)
  - `monitoring-loki` (Loki log store in `monitoring` namespace)
  - `monitoring-alloy` (Grafana Alloy DaemonSet for stdout logs, file logs, and Prometheus metrics in `monitoring` namespace)
- **`environments/`**: Environment-specific Helm values:
  - `staging/app/values.yaml` (updated automatically by GitHub Actions on `staging`/`develop` push)
  - `prod/app/values.yaml` (updated automatically by GitHub Actions on `prod`/`main` push)
  - `monitoring/*` (Grafana, Prometheus, Loki, Alloy configuration)

---

## Accessing Services (Single-Node EC2 Defaults)

| Service | NodePort URL | Ingress Host | Credentials |
| :--- | :--- | :--- | :--- |
| **Argo CD** | `http://<EC2_PUBLIC_IP>:30080` | `argocd.local` | `admin` / initial secret |
| **Staging Frontend** | `http://<EC2_PUBLIC_IP>:30081` | `staging.doctoroncall.local` | — |
| **Production Frontend** | `http://<EC2_PUBLIC_IP>:30082` | `doctoroncall.local` | — |
| **Grafana** | `http://<EC2_PUBLIC_IP>:30300` | `grafana.local` | `admin` / `admin` |

> **Important:** Before pushing to GitHub, update `repoURL` in `bootstrap/root-app.yaml` and `apps/*.yaml` to match your actual GitHub repository URLs, and update `image.repository` in `environments/*/app/values.yaml` if needed (CI/CD also updates `image.repository` and `image.tag` automatically on push).
