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




## 🛠️ 14-Tool DevOps Tech Stack

| #      | Layer                  | Tool / Technology                |Role in Architecture |
| :-     | :---                   | :---                             | :--- |
| **1**  | **Application**        | FastAPI, React, PostgreSQL       | REST API backend, SPA frontend, relational database |
| **2**  | **Version Control**    | Git & GitHub                     | Source code, Helm charts, and Ansible playbooks |
| **3**  | **Containerization**   | Docker (Multi-Stage Builds)      | Optimized lightweight production images (`api` & `web`) |
| **4**  | **Container Registry** | Docker Hub                       | Automated image tagging & artifact hosting |
| **5**  | **CI Automation**      | GitHub Actions                   | Automated build, scan, push & Helm tag updates |
| **6**  | **DevSecOps**          | Trivy (`v0.28.0`)                | Automated container image vulnerability scanning |
| **7**  | **Orchestration**      | Kubernetes (`v1.36.3` `kubeadm`) | 1 Master + 2 Worker nodes on Ubuntu 24.04.4 LTS |
| **8**  | **Cluster CLI**        | `kubectl`                        | Workload, StatefulSet, PVC, Secret & namespace ops |
| **9**  | **Packaging**          | Helm                             | Parameterized Kubernetes manifests & `values.yaml` |
| **10** | **GitOps CD**          | Argo CD                          | Declarative continuous deployment & drift healing |
| **11** | **Ingress Routing**    | NGINX Ingress Controller         | Host-based HTTP routing (`http://expense.local:30081`) |
| **12** | **Metrics & Dashboards** | Prometheus & Grafana           | Real-time cluster, node & pod resource monitoring (`:30300`) |
| **13** | **Centralized Logging** | Loki & Promtail                 | Cluster-wide log aggregation & LogQL querying |
| **14** | **Infra Automation**   | Ansible (`v2.16.3`)              | Agentless SSH playbook for K8s node prerequisites |

## 🖥️ Cluster Topology

| Node Name     | Role                               | OS & Runtime                            | Private IP        |
| :---          | :---                               | :---                                    | :---              |
| `k8s-master`  | Control Plane & Ansible Controller | Ubuntu 24.04.4 LTS / `containerd 2.2.1` | `192.168.175.141` |
| `k8s-worker1` | Worker Node                        | Ubuntu 24.04.4 LTS / `containerd 2.2.1` | `192.168.175.144` |
| `k8s-worker2` | Worker Node                        | Ubuntu 24.04.4 LTS / `containerd 2.2.1` | `192.168.175.146` |

## ⚡ Quick Start & Operations

### 1. Provision Cluster Nodes via Ansible

```bash
ansible -i ansible/inventory.ini k8s_cluster -m ping
ansible-playbook -i ansible/inventory.ini ansible/k8s-node-setup.yml -K


2. Access Endpoints
Expense Tracker Web UI: http://expense.local:30081

Grafana Dashboards & Loki Logs: http://192.168.175.144:30300

🧠 Key Engineering Challenges Solved
Prevented CI/CD Infinite Loops: Configured GitHub Actions manifest commits with [skip ci] so Helm tag updates trigger Argo CD sync without re-triggering CI builds.

Stateful Data Persistence: Deployed PostgreSQL as a Kubernetes StatefulSet backed by local-path PersistentVolumeClaims (PVC) to survive pod restarts.

Resolved Loki Read-Only Root Filesystem Crash: Configured single-binary Loki with a writable emptyDir volume mounted at /var/loki and disabled unused ruler sidecars to fit resource-constrained lab nodes.
