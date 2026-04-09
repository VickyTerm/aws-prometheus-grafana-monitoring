# aws-prometheus-grafana-monitoring
Monitoring EC2 using Prometheus, Grafana and Node Exporter
# AWS EC2 Monitoring with Prometheus + Grafana + Node Exporter

## Project Overview
This project demonstrates setting up a complete monitoring stack on AWS EC2 using Prometheus, Grafana, and Node Exporter.

## Tech Stack
- AWS EC2 (Ubuntu 22.04)
- Prometheus
- Grafana
- Node Exporter

## Features
- Real-time system metrics monitoring (CPU, Memory, Disk, Load)
- Prometheus scraping Node Exporter and itself
- Beautiful Grafana dashboard

## Dashboard Screenshots

![Final Dashboard](08-final-dashboard-with-cpu-spike.png)

## Setup Steps
1. Launched t3.micro EC2 instance
2. Installed Node Exporter, Prometheus, and Grafana
3. Configured Prometheus to scrape metrics
4. Created Grafana dashboard with multiple panels

## Files Included
- `prometheus.yml` - Prometheus configuration
- Service files for systemd
- All setup screenshots

## Access Links (at the time of submission)
- Prometheus: http://your-ip:9090
- Grafana: http://your-ip:3000

---

Submitted by: [Your Full Name]
Date: April 2026
