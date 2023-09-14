
---

# Monitoring & Metrics with Prometheus, Grafana, and Thanos

### Table of Contents
1. [Introduction](#introduction)
2. [Setting up the Environment](#setting-up-the-environment)
   * [Docker-Compose Configuration](#docker-compose-configuration)
   * [Prometheus Configuration](#prometheus-configuration)
3. [Integrating Your Service](#integrating-your-service)
4. [Viewing Metrics in Grafana](#viewing-metrics-in-grafana)
5. [Long-Term Storage with Thanos](#long-term-storage-with-thanos)
6. [Conclusion](#conclusion)

---

## Introduction

This guide walks you through setting up a monitoring environment integrating Prometheus with Grafana and Thanos, ensuring both real-time and long-term metrics storage and visualization.

---

## Setting up the Environment

### Docker-Compose Configuration

Using the provided `docker-compose.yml`:

1. **Volume Configuration**: Ensure persistent storage for metrics. Key volumes:
   ```yaml
   volumes:
     - prometheus-data:/prometheus # Shared Volume for Prometheus
     - minio-data:/data            # Shared Volume for MinIO (used by Thanos)
   ```

2. **Grafana Environment Variables**: Set up default login credentials.
   ```yaml
   environment:
     - GF_SECURITY_ADMIN_USER=admin
     - GF_SECURITY_ADMIN_PASSWORD=admin
   ```

### Prometheus Configuration

Within `prometheus.yml`:

1. **Scrape Interval**: Define how frequently Prometheus scrapes metrics.
   ```yaml
   global:
     scrape_interval: 15s
   ```

2. **Targets**: Add new services or endpoints for Prometheus to scrape.
   ```yaml
   scrape_configs:
     - job_name: 'your-service-name'
       static_configs:
         - targets: ['your-service:your-port']
   ```

---

## Integrating Your Service

To allow Prometheus to scrape metrics:

1. **Install & Setup Prometheus Client**: Facilitates metrics generation and exposure.

2. **Endpoints**:
   - Default metrics on `/metrics`.
   - Ensure your service exposes the metrics and is running on the defined port.

3. **Update Prometheus Config**: Add your service to `prometheus.yml` and restart Prometheus.

4. **Service Integration Example**:
   ```javascript
   const express = require('express');
   const promClient = require('prom-client');

   const app = express();
   const register = promClient.register;
   promClient.collectDefaultMetrics();

   app.get('/metrics', async (req, res) => {
       res.set('Content-Type', register.contentType);
       res.end(await register.metrics());
   });

   app.listen(3001);
   ```

---

## Viewing Metrics in Grafana

1. **Access Grafana** on `http://localhost:3000` (default login: `admin` / `admin`).

2. **Add Prometheus as Data Source**: Configure with your Prometheus instance URL.

3. **Dashboards**: Create or import dashboards to visualize metrics.

---

## Long-Term Storage with Thanos

1. **Thanos Sidecar**: Uploads Prometheus data blocks to object storage (MinIO in this setup).

2. **Thanos Store**: Enables metric retrieval from object storage.

3. **Thanos Query**: Provides unified querying for metrics from Prometheus and object storage.

---

## Conclusion

You've set up an end-to-end monitoring system with real-time and long-term metrics storage capabilities. Adjust configurations as needed and keep monitoring for any system updates.

---