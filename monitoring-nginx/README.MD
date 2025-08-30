# NGINX Monitoring with Prometheus and Grafana

This monitoring stack collects metrics from an NGINX web server and visualizes them in Grafana. It uses:

- **NGINX Prometheus Exporter**
- **cAdvisor**
- **Prometheus**
- **Grafana** (Dashboard ID: `12708`)

## Stack Overview

- `nginx`: NGINX server with `stub_status` exposed
- `nginx-exporter`: Extracts metrics from `stub_status`
- `cadvisor`: Container-level metrics
- `prometheus`: Scrapes and stores metrics
- `grafana`: Visualizes everything via dashboards

## How to Run

```bash
docker compose up -d

Prometheus: http://localhost:9090

Grafana: http://localhost:3000

NGINX: http://localhost:8081

Login credentials (Grafana):

User: admin
Pass: admin

Grafana Dashboard

Import dashboard ID 12708 from Grafana.com.

Screenshots

Prometheus Targets
NGINX Exporter
cAdvisor


 Tested On

Ubuntu via WSL2

Docker Desktop (Windows)

Docker Compose v2