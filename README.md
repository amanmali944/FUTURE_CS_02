# 🧠 Cyber Security Internship – Task 2  
## Security Alert Monitoring & Incident Response (SOC Simulation)

### 📌 Basic Information
- **Name:** Aman Mali  
- **Tool Used:** Splunk SIEM  
- **Dataset:** SOC_Task2_Sample_Logs  
- **Date of Analysis:** November 10, 2025  
- **Objective:** To monitor, detect, and analyze suspicious security events within a simulated enterprise environment and prepare an incident response summary.

---

### Key Findings
During the log analysis using Splunk, several suspicious patterns were detected:

- **Malware Activity:**  
  Trojan malware detected on host system **172.16.0.3 (user=bob)**, indicating a possible infection or compromise.

- **Unauthorized Login Attempts:**  
  Multiple failed login attempts were recorded, suggesting potential **brute-force** or **credential theft** attempts.

- **Unusual Network Connections:**  
  Outbound connections were detected from internal systems to unknown or unauthorized IP addresses, potentially linked to **command-and-control (C2)** activity or **data exfiltration** attempts.

These findings highlight a mix of **high and medium-risk events** that required containment and further analysis.

---

###  Severity Classification
Based on the analysis of the simulated logs, the detected threats were classified according to their potential impact and risk level:

- **Trojan Malware Detection (High Severity):**  
  Confirmed malicious activity observed on host **172.16.0.3 (user=bob)**, indicating a successful infection that could lead to data theft, unauthorized access, or lateral movement within the network.

- **Multiple Failed Logins (Medium Severity):**  
  Repeated authentication failures suggest a **brute-force** or **password spraying** attack aimed at gaining unauthorized access.

- **Suspicious Network Connections (Medium Severity):**  
  Outbound connection attempts from internal systems to unknown IPs, suggesting possible **C2 communication** or reconnaissance by a compromised endpoint.

---

###  Testing & Validation
To verify the system’s ability to detect and classify security incidents, multiple Splunk queries were executed, including analysis of:
- Raw log dashboard  
- Successful and failed logins  
- File access activity  
- Connection attempts  
- Malware detection logs  

Each result confirmed the correct correlation and visualization of suspicious events in the Splunk dashboard.  
*(Figures 1.1–1.6 in screenshots folder illustrate these steps.)*

---

###  Impact Assessment
If left unmitigated, the identified threats could result in:
- **Data Breaches:** Exposure or theft of confidential organizational data.  
- **Ransomware Attacks:** Encryption or lockdown of critical systems.  
- **System Downtime:** Potential DDoS or performance degradation.  
- **Credential Compromise:** Unauthorized access to sensitive accounts or systems.

These risks emphasize the importance of continuous monitoring and proactive threat response.

---

###  Incident Response Actions
The following containment and mitigation steps were performed:

1. **Isolation:** The affected system (**user=bob, IP 172.16.0.3**) was identified and isolated.  
2. **Threat Containment:** Malware indicators documented; malicious IPs blocked.  
3. **Account Protection:** Password reset procedures applied to compromised accounts.  
4. **System Review:** Recent login activity and configurations were verified.  
5. **Recovery Measures:** Cleanup and system validation were simulated as part of the response.

---

###  Recommendations & Preventive Measures
To strengthen the organization’s cybersecurity posture:

- **Implement Multi-Factor Authentication (MFA):** Prevent unauthorized access via stolen credentials.  
- **Synchronize Logs Using NTP:** Maintain consistent timestamps for accurate correlation.  
- **Enhance Firewall Rules:** Restrict external IP communication and enforce outbound policies.  
- **Conduct Regular Security Scans:** Update antivirus and perform vulnerability assessments.  
- **Establish Account Lockout Policy:** Disable accounts after multiple failed login attempts.  
- **Increase SOC Monitoring:** Configure automated Splunk alerts for malware or login anomalies.

---

### Summary & Conclusion
This analysis successfully simulated a **real-world SOC workflow** — from log ingestion to threat detection, severity classification, and incident response.

The **Trojan malware detection** was identified as the most critical threat, followed by **unauthorized login attempts** and **suspicious network activity**.  
Using Splunk’s SIEM capabilities, all alerts were correlated and contained effectively.

Preventive recommendations such as **MFA implementation**, **NTP synchronization**, and **enhanced monitoring** were proposed to improve future resilience against cyber threats.

---

### 📂 Deliverables
- [`Incident_Response_Report.pdf`](./Incident_Response_Report.pdf) – Full report  
- [`/screenshots`](./screenshots) – Splunk dashboard screenshots  

---

