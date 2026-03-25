# MySQL Monitoring and Logging Stack

This workspace sets up a local observability stack for MySQL using:
- MySQL (sample database and seed data)
- mysqld-exporter (MySQL metrics exporter)
- Prometheus (metrics collection)
- Loki (log storage)
- Promtail (log shipping)
- Grafana (dashboards)

All services are connected through a shared Docker network named monitoring-net.

## What Is Already Configured

### 1) MySQL
Location: mysql/docker-compose.yml

- Runs MySQL 8 in a container named mysql
- Exposes host port 3307 mapped to container port 3306
- Creates database demo
- Loads initial schema/data from mysql/init.sql
- Persists data in Docker volume mysql_data

### 2) Metrics Pipeline (Monitoring)
Location: monitoring/

- mysqld-exporter reads credentials from monitoring/exporter.cnf
- Exporter connects to MySQL at mysql:3306
- Prometheus scrapes exporter at mysqld-exporter:9104
- Scrape interval is set to 5 seconds in monitoring/prometheus.yml

### 3) Logs Pipeline (Logging)
Location: logging/

- Promtail reads Docker container logs from /var/lib/docker/containers
- Promtail pushes logs to Loki at http://loki:3100
- Loki stores indexes/chunks on local Loki volume
- Grafana is available for viewing both metrics and logs

## Start Everything

Run these commands from the workspace root:

1. docker compose -f mysql/docker-compose.yml up -d
2. docker compose -f monitoring/docker-compose.yml up -d
3. docker compose -f logging/docker-compose.yml up -d

Recommended order is MySQL, then monitoring, then logging.

## Access URLs and Ports

- MySQL: localhost:3307
- mysqld-exporter metrics: http://localhost:9104/metrics
- Prometheus UI: http://localhost:9090
- Loki API: http://localhost:3100
- Grafana UI: http://localhost:3000

Grafana default login is usually admin / admin unless changed.

## Configure the Setup

### A) Change MySQL credentials for exporter
File: monitoring/exporter.cnf

Update:
- user
- password

If you change MySQL credentials in mysql/docker-compose.yml, keep monitoring/exporter.cnf in sync.

### B) Tune Prometheus scraping
File: monitoring/prometheus.yml

You can change:
- global.scrape_interval
- scrape_configs targets

Example use cases:
- Lower scrape_interval for less load
- Add more scrape jobs for additional services

### C) Change MySQL connection details
Files:
- monitoring/docker-compose.yml
- mysql/docker-compose.yml

If MySQL host/port/container name changes, update exporter command:
- --mysqld.address=mysql:3306

### D) Configure log collection labels and paths
File: logging/promtail-config.yml

You can modify:
- labels.job
- __path__ for log file discovery
- additional scrape_configs for custom log sources

### E) Configure Loki storage behavior
File: logging/loki-config.yml

You can tune:
- schema and index period
- storage locations
- compactor settings

### F) Change exposed ports
Files:
- mysql/docker-compose.yml
- monitoring/docker-compose.yml
- logging/docker-compose.yml

Update host-side ports if they conflict with other local services.

## Basic Validation Checklist

1. MySQL container is healthy and demo database exists.
2. Open Prometheus and query: up
3. Verify target mysqld-exporter is UP in Prometheus targets page.
4. Open Grafana and add data sources:
   - Prometheus URL: http://prometheus:9090
   - Loki URL: http://loki:3100
5. In Grafana Explore, confirm logs appear from job=docker.

## Stop Everything

Run from workspace root:

1. docker compose -f logging/docker-compose.yml down
2. docker compose -f monitoring/docker-compose.yml down
3. docker compose -f mysql/docker-compose.yml down

Add -v if you also want to remove named volumes.
