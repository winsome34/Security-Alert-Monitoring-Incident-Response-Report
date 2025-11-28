# Security Alert Monitoring & Incident Response Project (Splunk + botsv3)

## Overview
This project demonstrates **monitoring simulated security alerts** using **Splunk** with the **botsv3 dataset**, identifying suspicious activities, classifying incidents, and producing a professional incident response report.

**Goal:**  
- Monitor and analyze security alerts  
- Classify incidents by type and severity  
- Recommend remediation actions  
- Produce an Incident Response Report  

---

## Skills Gained
- Security log analysis  
- Alert triage and correlation  
- Incident classification and severity assessment  
- SOC operations basics  
- Report writing for security incidents  

---

## Tools Used
- **Splunk Free Trial** – for log ingestion, searches, and dashboards  
- **botsv3 dataset** – sample logs including:
  - Windows Security logs (`XmlWinEventLog:Security`)  
  - PowerShell logs (`XmlWinEventLog:Microsoft-Windows-PowerShell/Operational`)  
  - Network logs (`stream:http`, `stream:proxy`, `stream:dns`)  
  - Email logs (`botsv3:email`)  

- **Supporting Tools:** Splunk dashboards, searches, and visualizations  

---

## Project Setup

### 1. Install & Configure Splunk
1. Download and install [Splunk Free Trial](https://www.splunk.com/en_us/download/splunk-enterprise.html).  
2. Login and create a new index for the dataset:
   - **Index name:** `botsv3`  
   - Go to **Settings → Indexes → New Index**  

### 2. Upload botsv3 Dataset
- Go to **Add Data → Upload** → Select CSV/JSON log files  
- Assign the data to the `botsv3` index  
- Verify data is ingested and searchable  

---

## Monitoring & Analysis

### Sample Queries

**1. Failed logins (Unauthorized Access):**
```spl
index=botsv3 sourcetype="XmlWinEventLog:Security" EventCode=4625
| stats count by Account_Name, IpAddress
| where count > 5
