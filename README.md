# Monitoring with Prometheus and Grafana

This repository contains two complete monitoring stacks using **Prometheus**, **Grafana**, and different exporters:

## Projects

### [monitoring-nginx](./monitoring-nginx)
Monitors an NGINX server using:
- NGINX stub_status + Prometheus Exporter
- Prometheus
- Grafana Dashboard `12708`
- cAdvisor for system-level metrics

### [monitoring-stack](./monitoring-stack)
Monitors a host system and containers using:
- Node Exporter
- cAdvisor
- Prometheus
- Grafana Dashboard `1860`

---

Each folder contains its own `docker-compose.yml`, Prometheus configuration, and screenshots for documentation.

## Requirements

- Docker
- Docker Compose

## Getting Started

Navigate into either folder and run:

```bash
docker compose up -d
