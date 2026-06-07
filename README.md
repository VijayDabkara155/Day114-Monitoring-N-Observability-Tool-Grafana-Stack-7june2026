# Kubernetes Observability Stack with Kustomize

This project demonstrates how to build a production-style observability platform on Kubernetes using Kustomize.

## Components

* Prometheus for metrics collection
* Grafana for visualization and dashboards
* Node Exporter for node-level metrics
* Kustomize for environment management
* Separate Base and Overlay configurations

## Features

* Dedicated monitoring namespace
* Modular Kustomize structure
* Prometheus ConfigMap-based configuration
* Grafana deployment with custom admin credentials
* Node Exporter DaemonSet for cluster-wide monitoring

## Project Structure

```text
observability/
├── base/
│   ├── prometheus/
│   ├── grafana/
│   ├── node-exporter/
│   ├── namespace.yaml
│   └── kustomization.yaml
│
└── overlays/
    ├── dev/
    └── prod/
```

## Deploy

```bash
kubectl apply -k overlays/dev
```

## Verify

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
kubectl get ingress -n monitoring
```

This repository is part of my 365 Days DevOps Challenge.
