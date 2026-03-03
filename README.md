# 📌 Smart Academic Risk Orchestration Engine

[![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-FF6D5A?style=flat-square&logo=n8n)](https://n8n.io/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript)](https://developer.mozilla.org/)
[![Google Sheets](https://img.shields.io/badge/Google_Sheets-Data_Storage-34A853?style=flat-square&logo=googlesheets)](https://workspace.google.com/products/sheets/)
[![Gmail API](https://img.shields.io/badge/Gmail_API-Notifications-EA4335?style=flat-square&logo=gmail)](https://developers.google.com/gmail/api)

## 🚀 Overview

The **Smart Academic Risk Orchestration Engine** is an automated academic risk monitoring system designed to evaluate student performance, detect historical risk trends, and trigger targeted interventions for both students and institutional leadership. 

Built using workflow orchestration and rule-based intelligence, this project simulates real-world academic governance automation, ensuring that no at-risk student falls through the cracks.

---

## 🏗 Architecture Overview

The workflow follows a robust, logically layered orchestration design:

![Architecture Diagram](docs/architecture-overview.png)
*(Note: Ensure `docs/architecture-overview.png` is uploaded to your repository)*

### The 4 Logical Layers
1. **1️⃣ Data Ingestion Layer**
   * Executes on a scheduled daily cron job.
   * Pulls aggregate student academic data, including attendance records, quiz scores, engagement metrics, and missed class counts.
2. **2️⃣ Intelligence Layer**
   * Applies a composite weighted risk scoring model.
   * Classifies students into risk tiers (`SAFE` / `MEDIUM` / `HIGH`).
   * Detects historical performance trends to contextually assess risk severity.
   * Executes precise escalation decision logic.
3. **3️⃣ Orchestration Layer**
   * Automates communication routing based on computed risk levels.
   * Dispatches targeted email interventions directly to students.
   * Routes severe cases to the Head of Department (HOD) based on strict escalation rules.
4. **4️⃣ Reporting Layer**
   * Generates a daily executive summary dashboard.
   * Monitors the high-risk student percentage across the cohort.
   * Maintains comprehensive execution logs for system auditing.

---

## 🧠 Risk Scoring Model

The engine calculates a continuous risk score ranging from **0 to 100** using a weighted composite model. This ensures a balanced evaluation across multiple academic vectors:

| Metric | Weight | Description |
| :--- | :--- | :--- |
| **Attendance** | 40% | Overall percentage of classes attended. |
| **Quiz Scores** | 30% | Aggregated performance on recent assessments. |
| **Missed Classes** | 20% | Frequency of consecutive or total absences. |
| **Engagement** | 10% | Platform login days and digital participation. |

---

## 📊 Escalation Logic

To prevent alert fatigue and ensure governance efficiency, the system utilizes a strict Boolean gate for leadership escalation.

An escalation to the HOD is **only** triggered when:
> `risk_level === "HIGH"` **AND** `trend === "INCREASED"`

Students who are "HIGH" risk but show a "STABLE" or "DECREASED" trend receive automated support interventions without unnecessarily flagging leadership.

---

## 🎯 Key Features

* **Automated Risk Detection:** Continuous daily monitoring of student metrics without manual administrative overhead.
* **Trend-Aware Escalation:** Contextual alerting that looks at historical performance trajectories, not just isolated data points.
* **Targeted Interventions:** Automated, customized email routing to students based on their specific risk factors.
* **Executive Monitoring:** Daily automated summaries delivered to leadership to track institutional health.
* **Production-Safe Reliability:** Built-in error handling and execution logging for resilient workflow operation.

---

## ⚙️ Tech Stack

* **[n8n](https://n8n.io/)**: Core workflow orchestration, cron scheduling, and integration hub.
* **JavaScript**: Custom logic blocks for composite risk computation and trend analysis.
* **Google Sheets API**: Lightweight, easily updatable data storage for student metrics.
* **Gmail API**: Reliable notification system for student interventions and HOD escalations.

---

## 🚀 Setup & Installation

To run this orchestration engine locally or on your own server:

1. Clone this repository to your local machine.
2. Ensure you have an active [n8n instance](https://docs.n8n.io/hosting/) running (either Cloud, Desktop, or self-hosted via Docker).
3. Navigate to your n8n dashboard and select **Import from File**.
4. Upload the workflow configuration file located at:
   ```bash
   /workflow/academic-risk-orchestration.json
5.Configure your Google Sheets and Gmail credentials within the n8n node settings.
6.Activate the workflow!

