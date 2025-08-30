# System Monitoring Stack with Prometheus and Grafana

This project sets up a basic monitoring system for host and containers using:

- **Node Exporter** (system metrics)
- **cAdvisor** (container metrics)
- **Prometheus**
- **Grafana** (Dashboard ID: `1860`)

## Components

- `node-exporter`: Collects CPU, memory, disk metrics
- `cadvisor`: Collects metrics from Docker containers
- `prometheus`: Central metrics store
- `grafana`: Visualization

## Run the Stack

```bash
docker compose up -d
Services:

Prometheus: http://localhost:9090

Grafana: http://localhost:3000

Default Grafana Login:

pgsql
Copy code
User: admin
Pass: admin
Grafana Dashboard

Screenshots
Prometheus Targets

Node Exporter

cAdvisor

Tested On
Ubuntu via WSL2
Docker Desktop (Windows)
Docker Compose v2