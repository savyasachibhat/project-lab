# Report Jobs (Cloud-Hardened)

The same Hangfire-based report generator as the API portfolio's version, reused as the "evolving
app" for the cloud/DevOps portfolio leg — now with hardened multi-stage Docker images, Kubernetes
manifests, CI quality gates, and Prometheus/Grafana monitoring layered on top.

**Stack:** ASP.NET Core 10, Hangfire, SQL Server, Angular, Docker, Kubernetes

**Repo:** https://github.com/savyasachibhat/cloud-report-jobs

![screenshot](screenshot.png)

**Gap in this environment:** no Docker and no Azure/Kubernetes cluster are available here, so the
container builds, `docker-compose.yml`, and `k8s/` manifests were authored and validated offline
(e.g. `kubeconform`) but never run against a real cluster — same constraint documented in every
flagship's own DEPLOY.md. The app itself (screenshot above) runs natively and genuinely.
