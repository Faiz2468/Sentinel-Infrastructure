# Sentinel Infrastructure V1-Stable
### Cloud-Native Website Uptime Monitoring & Alerting System

## 🚀 Project Overview
Sentinel Infrastructure is a lightweight, self-hosted monitoring solution designed to provide 24/7 uptime surveillance for web applications. Built on a cloud-native stack, it automates health checks and ensures that stakeholders are notified instantly via Telegram if a service disruption occurs.

## 🛠 Tech Stack
* **Infrastructure:** Ubuntu Server
* **Containerization:** Docker & Docker Compose
* **Orchestration:** n8n (Workflow Automation)
* **Communication:** Telegram Bot API

## 🧠 Logic Flow
1.  **Schedule Trigger:** Initiates a check every 60 seconds.
2.  **HTTP Request:** Performs an asynchronous GET request to the target URL.
3.  **Conditional Logic:** Evaluates the HTTP status code. 
    * If Response != `200 OK`, the incident path is triggered.
    * If Response == `200 OK`, the workflow logs a success and terminates.
4.  **Instant Alerting:** Encapsulates error data and pushes a notification to the Telegram Sentinel Bot.

## 📦 Installation & Deployment
This project is designed to run within a Docker container on an Ubuntu environment.

1. **Clone the Workflow:** Download the `Sentinel-V1-Stable.json` from this repo.
2. **Import to n8n:** Open your n8n instance and select "Import from File."
3. **Environment Variables:**
   - Set your `Chat ID`
   - Set your `Bot Access Token`
4. **Deploy:** Hit 'Publish' to activate the 24/7 watchdog.

## 📈 Agency Value
This project demonstrates the capability to build **resilient automation** that replaces expensive third-party monitoring tools. It showcases a mastery of API integration, cloud server management, and incident response logic.