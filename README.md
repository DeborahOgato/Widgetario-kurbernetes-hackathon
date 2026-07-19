# Widgetario Kubernetes Hackathon — Group Solution

Implementation of the Widgetario Kubernetes Hackathon completed using Docker Desktop Kubernetes. This repository contains our solutions for all seven parts of the hackathon, covering application deployment, Kubernetes resources, networking, storage, Helm, and CI/CD.

## Group Members

| Name | Registration Number |
|------|----------------------|
| 1. Deborah Ogato | 145768 |
| 2. Nathan Maganga| 150460 |
| 3. Alvin Muriithi| 166326 |
| 4. Leon Munene| 150767 |

---

## Walkthrough

| Part | Topic |
|------|-------|
| Part-1 | Deploying the Widgetario application using Kubernetes Deployments and Services |
| Part-2 | Managing application configuration with ConfigMaps and Secrets |
| Part-3 | Stateful applications using PostgreSQL replication and StatefulSets |
| Part-4 | Exposing applications with Kubernetes Ingress |
| Part-5 | Application improvements including resource management and production configuration |
| Part-6 | Monitoring and logging with Prometheus, Grafana, Elasticsearch, Fluent Bit and Kibana |
| Part-7 | CI/CD pipeline using Jenkins, Gogs, BuildKit and Helm |

---

## Repository Structure

```
Part-1/
Part-2/
Part-3/
Part-4/
Part-5/
Part-6/
Part-7/
helm/
```

The `helm/` directory contains the Widgetario Helm chart used for Kubernetes deployments.

---

## Technologies Used

- Kubernetes
- Docker Desktop
- Docker Hub
- Helm
- Jenkins
- Gogs
- BuildKit
- Prometheus
- Grafana
- Elasticsearch
- Fluent Bit
- Kibana

---

## Features Implemented

- Multi-service Kubernetes application deployment
- Service discovery using Kubernetes Services
- Configuration management with ConfigMaps and Secrets
- PostgreSQL StatefulSet deployment
- Kubernetes Ingress configuration
- Helm chart packaging for application deployment
- Monitoring with Prometheus and Grafana
- Centralized logging using the EFK stack
- Jenkins-based CI/CD pipeline with BuildKit image builds

---

## Running the Project

Deploy the infrastructure:

```bash
kubectl apply -f Part-7/infrastructure/
```

Deploy the application using Helm:

```bash
helm install widgetario ./helm/widgetario --create-namespace -n widgetario
```

---

This project was completed as part of the **Widgetario Kubernetes Hackathon (2026)**.