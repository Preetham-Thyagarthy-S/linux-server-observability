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
- Grafana
<img width="1357" height="686" alt="g1" src="https://github.com/user-attachments/assets/a0a3b88b-6e08-46fe-86e7-154b46fe00eb" />
<img width="1295" height="685" alt="g3" src="https://github.com/user-attachments/assets/24999af1-b0c8-4aa3-a92b-a7f5a51f0fce" />
<img width="1346" height="630" alt="g4" src="https://github.com/user-attachments/assets/281ada1e-8196-4f97-aa7a-013b7161be77" />
<img width="1362" height="641" alt="g5" src="https://github.com/user-attachments/assets/4b617708-3838-4d24-8a74-0dfc4f518100" />
<img width="1364" height="682" alt="g7" src="https://github.com/user-attachments/assets/7ff3efc2-bbf2-4d97-96f7-afab9ff010c2" />

- Prometheus
<img width="1363" height="638" alt="p1" src="https://github.com/user-attachments/assets/ea830500-7dde-42bd-86ef-2bfcb6f218ec" />
<img width="1364" height="642" alt="p2" src="https://github.com/user-attachments/assets/f5222dfd-0590-4088-84ff-d2d79af46cb5" />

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
