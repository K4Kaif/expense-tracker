# 🚀 Cloud-Native Expense Tracker — End-to-End DevOps & GitOps Platform

A production-grade, full-stack **Expense Tracker** web application (**FastAPI + React + PostgreSQL**) architected, secured, deployed, monitored, and automated across a **14-tool Cloud-Native DevOps toolchain** on a self-hosted 3-node Kubernetes cluster.

## 🏗️ End-to-End Architecture Flow

```text
Developer (git push)
       │
       ▼
GitHub Actions (CI) ──► Trivy Security Scan ──► Docker Hub (Multi-Stage Images)
       │
       ▼ (Updates Helm image tag with [skip ci])
GitHub Repository (Helm Charts + Ansible IaC)
       │
       ▼ (Continuous Auto-Sync)
Argo CD (GitOps CD) ──► 3-Node Kubernetes Cluster (v1.36.3)
                             │
                             ├── NGINX Ingress ([http://expense.local:30081](http://expense.local:30081))
                             │      ├── /      ──► React Frontend (NGINX)
                             │      └── /api   ──► FastAPI Backend
                             │                        └── PostgreSQL (StatefulSet + PVC)
                             │
                             └── Observability & Automation
                                    ├── Prometheus + Grafana (Metrics & Dashboards)
                                    ├── Loki + Promtail (Centralized Log Aggregation)
                                    └── Ansible (Multi-Node Server Provisioning)
