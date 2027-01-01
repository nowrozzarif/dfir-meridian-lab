# Meridian FinTech Ltd. — Incident Scope, IR Plan & Forensic Evidence Strategy

## 1. Incident & Authorization Context
- **Client:** Meridian FinTech Ltd. (Simulated Finance Department phishing-to-ransomware incident)
- **Incident Lead:** Nowroz Bin Alam Zarif
- **Lab Boundary:** Authorized isolated lab environment only; no real malware, no live production data, and no external targets
- **Covered Modules:** Incident Response (NIST SP 800-61), Digital Forensics, Malware Analysis, Social Engineering Analysis

## 2. Severity Classification & Escalation Matrix
- **Sev-1 (Critical — Active Ransomware / Finance Impact):** Escalate immediately to Incident Lead, CISO, Legal, and Finance Operations
- **Sev-2 (High — Confirmed Phishing / Suspicious Execution):** Escalate to Incident Lead and SOC/DFIR Lead within 30 minutes
- **Sev-3 (Medium — Isolated Telemetry Anomaly):** Triage and document within shift window
- **Sev-4 (Low — Informational / Hygiene Finding):** Track in backlog

## 3. Order of Volatility
1. Volatile memory dump (`volatile_memory_dump`)
2. Network PCAP traffic (`network_pcap_traffic`)
3. Linux and endpoint logs (`linux_and_endpoint_logs`)
4. Windows registry and execution artifacts (`windows_registry_and_execution_artifacts`)
5. Browser history and downloads (`browser_history_and_downloads`)
6. Phishing email and headers (`phishing_email_and_headers`)
7. Forensic disk image (`forensic_disk_image`)
8. Suspicious malware binary (`suspicious_malware_binary` — metadata/isolated lab stub only)
