# Azure App Services, Web Architecture & Container Deployments

This repository details my implementations of enterprise web hosting, zero-downtime deployment strategies, and isolated container instances within Microsoft Azure.

---

## 🏗️ 1. High-Level Web Architecture
* **Objective:** Deploy a secure, scalable web app backend infrastructure.
* **Implementation:** Structured multi-tier resources, configured application parameters, and mapped structural listening pathways across network interfaces.

### Architecture Blueprint & Deployment:
![Infrastructure Blueprint Architecture](Architecture.jfif)
![Resource Group Status](Resources.png)

---

## 🚀 2. Zero-Downtime Deployments (Deployment Slots)
* **Objective:** Test and stage application source code modifications without risking active runtime disruption or user-facing downtime.
* **Key Tasks:** Provisioned a dedicated **Staging Deployment Slot**. 
* **The Swap Logic:** Validated the application performance in isolation, followed by a warm **Deployment Slot Swap** to instantly promote the staging build to the live production slot seamlessly.

![Deployment Config Matrix](app-config.png)
![Deployment Slot Swap Logic](<swap staging production.png>)

---

## 📊 3. Traffic Monitoring & Performance Metrics
* **Objective:** Observe container and application telemetries to verify active workload health profiles under traffic constraints.

![Traffic Monitoring Metrics](traffic-monitor.png)
![Service Validation Configuration](Verify-online.png)
![Port Listening Diagnostics](port-listen.png)
![Instance Console Log Capture](Screenshot_3.png)

---

## 📦 4. Serverless Containerization (Azure Container Instances)
* **Objective:** Rapidly spin up isolated container image tasks without provisioning standard full-scale virtual machines or clusters.
* **Key Tasks:** Deployed individual container groups via **Azure Container Instances (ACI)** to run tasks efficiently on-demand.

![ACI Deployment Instance](ACI.png)
