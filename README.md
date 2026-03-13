# SOC Log Threat Detection Project (Python | Google Colab)

## Overview
This project simulates a Security Operations Center (SOC) log analysis workflow using Python in Google Colab. The goal of the project is to analyze authentication logs, identify suspicious login activity, and detect potential brute force attacks using basic threat detection techniques.

Security Operations Center (SOC) analysts routinely analyze large volumes of authentication and system logs to identify malicious activity such as credential attacks, unauthorized access attempts, and compromised accounts. This project recreates a simplified version of that process by building a Python-based detection system that evaluates login activity and generates security alerts when suspicious behavior is detected.

---

## Project Objectives

The objectives of this project are to:

- Simulate authentication log data commonly analyzed by SOC analysts
- Detect suspicious login behavior such as repeated failed login attempts
- Identify potential brute force attacks originating from specific IP addresses
- Analyze login activity patterns using Python data analysis tools
- Visualize authentication trends and anomalies
- Generate security alerts and incident summaries

---

## Technologies Used

- Python
- Google Colab
- Pandas (data analysis)
- Matplotlib (visualization)
- Seaborn (visualization)

These tools are widely used in security analytics, threat detection, and log analysis workflows.

---

## Project Workflow

The notebook follows a SOC-style investigation process:

### 1. Log Generation
A dataset is created to simulate authentication logs including:

- Timestamp of login attempt
- User account
- Source IP address
- Login status (success or failure)

These logs represent activity that might be collected from:

- Active Directory
- VPN authentication logs
- System authentication services
- Security Information and Event Management (SIEM) platforms

---

### 2. Log Analysis
Python is used to examine authentication events and identify failed login attempts.

Failed login attempts are often an early indicator of malicious behavior such as:

- Password guessing
- Credential stuffing
- Brute force attacks

---

### 3. Threat Detection Logic
The notebook groups failed login attempts by IP address to detect abnormal behavior.

If an IP address produces three or more failed login attempts, it is flagged as suspicious and considered a potential brute force attack.

---

### 4. User Activity Analysis
Login failures are also grouped by user account to determine which accounts may be targeted by attackers.

Accounts with repeated failed attempts may indicate:

- Credential abuse
- Targeted attacks on privileged accounts
- Unauthorized login attempts

---

### 5. Visualization
The project generates visualizations to analyze login activity patterns.

Charts are used to display:

- Successful vs failed login attempts
- Login attempts by IP address

Visualization is commonly used by SOC teams to quickly identify abnormal patterns or spikes in suspicious activity.

---

### 6. Security Alert Generation
The notebook produces alerts when suspicious login behavior is detected.

Example alert:

ALERT: Possible brute force attack detected from IP 192.168.1.10

In a real SOC environment, this alert would trigger:

- Analyst investigation
- Potential IP blocking
- Security incident documentation

---

## MITRE ATT&CK Mapping

The detection logic aligns with techniques from the MITRE ATT&CK framework.

| Behavior | MITRE Technique |
|---------|----------------|
| Brute force login attempts | T1110 – Brute Force |
| Unauthorized credential use | T1078 – Valid Accounts |
| Account discovery activity | T1087 – Account Discovery |

This mapping demonstrates how detection techniques relate to real-world adversary tactics.

---

## Example Security Incident

Incident Type: Possible Brute Force Login Attempt

Source IP: 192.168.1.10

Description:
Multiple failed authentication attempts were detected from a single IP address within a short time frame. The pattern suggests a potential brute force attack attempting to gain unauthorized access to user accounts.

Recommended Actions:

- Block the suspicious IP address
- Enable multi-factor authentication
- Monitor the affected accounts for additional activity
- Review authentication logs for further indicators of compromise

---

## Project Structure

SOC-Log-Threat-Detection  
│  
├── SOC_Log_Threat_Detection_Project.ipynb  
├── README.md  

---

## Skills Demonstrated

This project demonstrates several skills relevant to SOC analyst and cybersecurity analyst roles, including:

- Security log analysis
- Threat detection logic
- Authentication monitoring
- Python for cybersecurity analytics
- Security event visualization
- Incident reporting

---

## Future Improvements

Potential enhancements to this project include:

- Integrating real-world log datasets
- Adding anomaly detection using machine learning
- Implementing automated alert severity classification
- Building a security dashboard
- Expanding detection rules to include additional attack patterns

---

## Author

Cur’Tara Peterson  
