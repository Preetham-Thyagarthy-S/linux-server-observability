# Linux Server Observability using Prometheus and Grafana

## 📌 Project Overview

This project demonstrates a basic observability solution for monitoring a Linux server using Prometheus, Grafana, and Node Exporter. It collects system metrics such as CPU, memory, disk, and network usage, stores them in Prometheus, and visualizes them through Grafana dashboards.

---

## 🛠️ Tech Stack

- Linux (Ubuntu)
- Prometheus
- Grafana
- Node Exporter

---

## 📂 Project Architecture

```
Linux Server
      │
      ▼
Node Exporter
      │
      ▼
Prometheus
      │
      ▼
Grafana Dashboard
```

---

## ✨ Features

- Monitor CPU utilization
- Monitor memory usage
- Monitor disk usage
- Monitor network statistics
- Real-time dashboards
- Infrastructure observability

---

## 📊 Metrics Collected

- CPU Usage
- Memory Usage
- Disk Usage
- File System Usage
- Network Traffic
- System Uptime

---

## 🚀 Setup Steps

1. Install Node Exporter.
2. Configure and start Prometheus.
3. Add Node Exporter as a scrape target in `prometheus.yml`.
4. Install Grafana.
5. Add Prometheus as a Grafana data source.
6. Import the Node Exporter dashboard (ID: 1860).

---

## 📷 Screenshots

Add screenshots of:
- Grafana Dashboard

- Prometheus Targets

- Prometheus UI

---

## 📚 Skills Demonstrated

- Linux Administration
- Monitoring & Observability
- Prometheus Configuration
- Grafana Dashboarding
- Infrastructure Monitoring
- DevOps Fundamentals

---

## 🔮 Future Enhancements

- Monitor Docker containers
- Add Kubernetes monitoring
- Configure Alertmanager
- Send email/Slack alerts
- Monitor application metrics
