# Prometheus Monitoring & Alerting Guide

## 📖 Overview

Prometheus is an open-source monitoring and alerting toolkit originally developed at SoundCloud and now maintained by the Cloud Native Computing Foundation (CNCF). It is designed for collecting, storing, querying, and alerting on time-series metrics in cloud-native and microservices environments. Prometheus uses a pull-based model to scrape metrics from targets and provides a powerful query language called PromQL for data analysis and monitoring.

---

# 🚀 Features of Prometheus

- Multi-dimensional time series data model
- Powerful PromQL query language
- Pull-based metrics collection over HTTP
- Service discovery support
- Local time-series storage
- Alerting through Alertmanager
- Grafana integration for visualization
- High reliability and standalone architecture

---

# 🏗️ Prometheus Architecture

```text
Applications / Servers
        │
        ▼
   Exporters
(Node Exporter, MySQL Exporter, etc.)
        │
        ▼
   Prometheus Server
        │
 ┌──────┴──────┐
 ▼             ▼
Alertmanager  Grafana
```

### Components

| Component | Purpose |
|------------|----------|
| Prometheus Server | Scrapes and stores metrics |
| Exporters | Expose metrics from systems |
| Pushgateway | Supports short-lived jobs |
| Alertmanager | Handles alert routing |
| Grafana | Visualization and dashboards |
| Client Libraries | Instrument application metrics |

---

# ✅ When to Use Prometheus

- Infrastructure Monitoring
- Application Monitoring
- Kubernetes Monitoring
- Microservices Monitoring
- Cloud-Native Environments
- Performance Analysis
- Capacity Planning

### Advantages

- Highly reliable
- No dependency on distributed storage
- Multi-dimensional metric support
- Fast querying
- Works well during outages

---

# ❌ When Not to Use Prometheus

Prometheus is not ideal for:

- Billing systems
- Financial transaction tracking
- Systems requiring 100% data accuracy
- Long-term event auditing

---

# 📦 Installing Prometheus

## Download Prometheus

```bash
wget https://github.com/prometheus/prometheus/releases/latest/download/prometheus-linux-amd64.tar.gz
```

## Verify Checksum

```bash
sha256sum prometheus-linux-amd64.tar.gz
```

## Extract Package

```bash
tar -xvf prometheus-linux-amd64.tar.gz
```

## Install Binaries

```bash
sudo cp prometheus /usr/local/bin/
sudo cp promtool /usr/local/bin/
```

---

# ⚙️ Prometheus Configuration

## Basic prometheus.yml

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - localhost:9090
```

### Configuration Explanation

| Setting | Purpose |
|-----------|----------|
| scrape_interval | Metric collection frequency |
| evaluation_interval | Alert rule evaluation interval |
| rule_files | Alerting rule files |
| scrape_configs | Monitoring targets |

---

# ▶️ Start Prometheus

```bash
prometheus --config.file=prometheus.yml &
```

### Access Prometheus

| Service | URL |
|-----------|------|
| Prometheus UI | http://localhost:9090 |
| Metrics Endpoint | http://localhost:9090/metrics |
| Graph UI | http://localhost:9090/graph |

---

# 🔍 PromQL Examples

## Total Requests

```promql
promhttp_metric_handler_requests_total
```

## HTTP 200 Requests

```promql
promhttp_metric_handler_requests_total{code="200"}
```

## Count Time Series

```promql
count(promhttp_metric_handler_requests_total)
```

## Request Rate

```promql
rate(promhttp_metric_handler_requests_total{code="200"}[1m])
```

---

# 🖥️ Monitoring Linux Hosts with Node Exporter

Node Exporter exposes Linux system metrics such as:

- CPU Usage
- Memory Usage
- Disk Usage
- Network Statistics
- Load Average
- Filesystem Metrics

---

# 📦 Install Node Exporter

## Download

```bash
wget https://github.com/prometheus/node_exporter/releases/latest/download/node_exporter-linux-amd64.tar.gz
```

## Extract

```bash
tar -xvzf node_exporter-linux-amd64.tar.gz
```

## Run

```bash
./node_exporter &
```

---

# 🔍 Verify Node Exporter

```bash
curl http://localhost:9100/metrics
```

Filter Node Metrics

```bash
curl http://localhost:9100/metrics | grep node_
```

---

# ⚙️ Add Node Exporter to Prometheus

```yaml
scrape_configs:
  - job_name: node
    static_configs:
      - targets:
          - localhost:9100
```

Restart Prometheus:

```bash
prometheus --config.file=prometheus.yml &
```

---

# 📊 Useful Node Exporter Metrics

## CPU Usage

```promql
rate(node_cpu_seconds_total{mode="system"}[1m])
```

## Available Disk Space

```promql
node_filesystem_avail_bytes
```

## Network Traffic

```promql
rate(node_network_receive_bytes_total[1m])
```

## System Load

```promql
node_load15
```

---

# 🌐 Monitor Multiple Servers

```yaml
scrape_configs:
  - job_name: node
    static_configs:
      - targets:
          - 192.168.1.10:9100
          - 192.168.1.11:9100
          - 192.168.1.12:9100
```

---

# 📈 Grafana Integration

Grafana is commonly used with Prometheus for advanced dashboards and visualization.

---

# 📦 Install Grafana

```bash
wget https://dl.grafana.com/oss/release/grafana-latest.linux-amd64.tar.gz
```

```bash
tar -zxvf grafana-latest.linux-amd64.tar.gz
```

```bash
./bin/grafana-server web
```

### Access Grafana

```text
http://localhost:3000
```

Default Credentials:

```text
Username: admin
Password: admin
```

---

# 🔗 Add Prometheus Data Source

1. Open Grafana.
2. Navigate to **Connections → Data Sources**.
3. Click **Add Data Source**.
4. Select **Prometheus**.
5. Enter:

```text
http://localhost:9090
```

6. Click **Save & Test**.

---

# 📊 Create Grafana Dashboard

1. Click **+ Create Dashboard**
2. Add New Panel
3. Select Prometheus Data Source
4. Enter PromQL Query
5. Configure Visualization
6. Save Dashboard

---

# 📚 Popular Node Exporter Dashboards

| Dashboard ID | Purpose |
|-------------|----------|
| 1860 | Node Exporter Full |
| 405 | Node Monitoring |
| 5174 | Linux Metrics |
| 9096 | Infrastructure Monitoring |

Import Dashboard:

```text
Dashboard → Import → Enter Dashboard ID
```

---

# 🚨 Alerting with Grafana

Supported Notification Channels:

- Email
- Slack
- PagerDuty
- Webhook
- Telegram
- OpsGenie
- VictorOps
- LINE
- Pushover
- DingDing

---

# 📧 Configure Email Alerts

Edit Grafana SMTP configuration:

```ini
[smtp]
enabled = true
host = localhost:25
user =
password =
skip_verify = false
from_address = admin@grafana.localhost
from_name = Grafana
```

Restart Grafana:

```bash
./bin/grafana-server web
```

---

# 🔔 Create Alert Rule

1. Open Dashboard Panel
2. Click Edit
3. Open Alert Tab
4. Configure Rule

Example:

```text
Rule Name: High Disk Usage
Evaluate Every: 5s
Condition: Average Disk Usage > 50%
Notification Channel: Email
```

---

# 🧪 Test Disk Usage Alert

Create a large file:

```bash
fallocate -l 25G testfile.img
```

If disk utilization exceeds the configured threshold, Grafana sends an alert notification.

---

# 🎯 Interview Questions

## What is Prometheus?

Prometheus is an open-source monitoring and alerting system that collects metrics from configured targets, stores them as time-series data, and allows querying through PromQL.

---

## What is PromQL?

PromQL is Prometheus Query Language used to retrieve, aggregate, and analyze time-series metrics.

---

## What is Node Exporter?

Node Exporter is a Prometheus exporter that exposes Linux system metrics such as CPU, memory, disk, and network statistics.

---

## What is Alertmanager?

Alertmanager manages alerts generated by Prometheus, including grouping, deduplication, routing, and notification delivery.

---

## Difference Between Pushgateway and Node Exporter?

| Pushgateway | Node Exporter |
|-------------|--------------|
| For short-lived jobs | For Linux host metrics |
| Push Model | Pull Model |
| Temporary metrics | Continuous metrics |

---

## Why Use Grafana with Prometheus?

Grafana provides rich visualization, dashboards, alerting, and reporting capabilities for Prometheus metrics.

---

# 🏆 Key DevOps Skills Covered

`Prometheus` `PromQL` `Node Exporter` `Grafana` `Alertmanager` `Monitoring` `Observability` `Linux Monitoring` `Kubernetes Monitoring` `Cloud Monitoring` `DevOps` `Site Reliability Engineering`
