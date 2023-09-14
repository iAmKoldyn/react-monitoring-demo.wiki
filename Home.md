---

# Table of Contents

1. **[Introduction](#introduction)**
2. **[Setting up the Environment](#setting-up-the-environment)**
    - **[Docker-Compose Configuration](#docker-compose-configuration)**
    - **[Prometheus Configuration](#prometheus-configuration)**
3. **[Configuring Your Service](#configuring-your-service)**
4. **[Updating Prometheus Configuration](#updating-prometheus-configuration)**
5. **[Viewing Metrics in Grafana](#viewing-metrics-in-grafana)**
6. **[Implementing Long-Term Storage with Thanos](#implementing-long-term-storage-with-thanos)**
7. **[Conclusion](#conclusion)**

---

## Introduction

This documentation guides you on setting up a monitoring system integrating Prometheus with Grafana and Thanos, ensuring real-time and long-term metrics storage and query capabilities.

---

## Setting up the Environment

### Docker-Compose Configuration

Refer to the provided `docker-compose.yml`. Key aspects to note:

- **Volume Configuration**: Persistent storage ensures that your metrics are retained even if the container is terminated. Check the volume configurations for `prometheus` and `minio`.
  
  ```yaml
  volumes:
    - prometheus-data:/prometheus # Shared Volume
  ```

- **Environment Variables for Grafana**:
  
  ```yaml
  environment:
    - GF_SECURITY_ADMIN_USER=admin
    - GF_SECURITY_ADMIN_PASSWORD=admin
  ```

_For more details on other services, please refer to the original `docker-compose.yml`._

### Prometheus Configuration

Refer to `prometheus.yml`. Important settings include:

- **Scrape Interval**: How often Prometheus scrapes the targets.

  ```yaml
  global:
    scrape_interval: 15s
  ```

_For more details on metric sources and job configurations, see the `scrape_configs` section._

---

## Configuring Your Service

1. **Install and Configure Prometheus Client** - This allows your service to generate and expose Prometheus-friendly metrics.

2. **Default and Custom Metrics** - Ensure your service exposes metrics on a `/metrics` endpoint. Prometheus will scrape this.

3. **Service Endpoint** - Ensure your service is running and is accessible on the defined port.

[Detailed Instructions & Code](Configuring-Your-Service.md)

---

## Updating Prometheus Configuration

After setting up your service, add its metric scraping configuration to `prometheus.yml`.

1. **Add Your Service Endpoint**:

2. **Restart Prometheus**: Whenever you update the Prometheus configuration, restart the Prometheus service to reflect changes.

[Steps and Commands](Updating-Prometheus-Configuration.md)

---

## Viewing Metrics in Grafana

- **Access Grafana**
  
- **Add Prometheus as a Data Source**

- **Create Dashboards and Panels**

[Complete Guide & Screenshots](Viewing-Metrics-in-Grafana.md)

---

## Implementing Long-Term Storage with Thanos

Learn about the significance of the Thanos sidecar, store, and query components with Minio and how they ensure that your metrics are stored for the long term.

[Details & Configuration](Implementing-Long-Term-Storage.md)

---

## Conclusion

You've now set up a comprehensive monitoring system. Regularly check for updates and adjust configurations as needed.

---

**Note**: For pagination, each of the titles like "Configuring Your Service", "Viewing Metrics in Grafana", etc., should be separate pages in your GitHub Wiki. The provided links (`Configuring-Your-Service.md` etc.) should point to those respective Wiki pages.