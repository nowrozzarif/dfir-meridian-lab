# Phase 01: Incident Scope, IR Plan & Chain of Custody

## Scope & Authorization
* **Simulated Client:** Meridian FinTech Ltd. (Finance Department)
* **Scenario:** Phishing-to-ransomware investigation in an authorized isolated lab environment
* **Standard:** NIST SP 800-61

## Severity & Escalation Matrix
| Severity | Criteria | Response Target | Escalation |
| :--- | :--- | :--- | :--- |
| Critical | Active ransomware encryption, domain/finance impact | Immediate (< 15 min) | CISO, Incident Lead, Executive Sponsor |
| High | Confirmed phishing execution or C2 beaconing | < 1 hour | SecOps Lead, IR Team |
| Medium | Suspicious email/attachment quarantined, no execution | < 4 hours | SOC Analyst |
| Low | Policy/hygiene anomaly, informational | < 24 hours | IT Operations |

## Order of Volatility
1. CPU cache, registers, running processes, and network connections
2. Volatile RAM (`volatile_memory_dump`)
3. Active endpoint triage artifacts (`windows_registry_and_execution_artifacts`, `linux_and_endpoint_logs`)
4. Non-volatile storage (`forensic_disk_image`, `suspicious_malware_binary`)
5. Email headers, browser history/downloads, and network PCAP archives

## Chain of Custody Template
| Item ID | Artifact Type | Acquisition Tool | SHA-256 Hash | Collector | UTC Timestamp | Storage / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| EV-01 | volatile_memory_dump | PENDING | PENDING | PENDING | PENDING | Deferred — lab baseline in progress |
| EV-02 | forensic_disk_image | PENDING | PENDING | PENDING | PENDING | Deferred — lab baseline in progress |
| EV-03 | phishing_email_and_headers | Synthetic sample | N/A (template) | Lab prep | 2027-01-01 | See `artifacts/sample_phishing_header.txt` |
```[cite: 6, 7, 11]