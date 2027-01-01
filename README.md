# Meridian FinTech Ltd. — DFIR & Malware Analysis Lab Blueprint

> **Status Notice:** This repository documents the **Phase 01–09 Incident Response, Digital Forensics & Malware Analysis** workflow for the simulated **Meridian FinTech Ltd.** phishing-to-ransomware scenario. Documentation, IR playbooks, synthetic header triage examples, and draft detection rules are complete; live acquisition, FLARE-VM/REMnux detonation, memory/disk forensics, and timeline correlation are **deferred** pending guest VM baseline completion.

## Scenario Overview
* **Client:** Meridian FinTech Ltd. (Finance Department)
* **Incident Type:** Simulated Phishing-to-Ransomware Infection
* **Framework:** NIST SP 800-61
* **Primary Objectives:** Scope the incident, define forensic evidence handling & Chain of Custody, design the isolated analysis lab, draft triage/detection artifacts, and prepare executive & technical response playbooks.

## Phase Tracker
| Phase | Deliverable | Status |
| :--- | :--- | :--- |
| 01 | Scope, NIST SP 800-61 IR Plan & Chain of Custody | Documented (`docs/01_ir_plan_and_coc.md`) |
| 02 | Isolated Lab Setup (FLARE-VM / REMnux) | Blueprint Ready (`docs/02_lab_setup.md`) — VM baseline in progress |
| 03 | Live Response, RAM Dump & Disk Imaging | Deferred (requires live lab endpoints) |
| 04 | Email, Browser & Network Forensics | Synthetic Header Example (`artifacts/sample_phishing_header.txt`) |
| 05 | Host Forensics (Windows, Linux, Volatility 3) | Deferred (requires acquired images) |
| 06 | Malware Static, Dynamic & RE Analysis | Deferred (requires isolated detonation) |
| 07 | Super Timeline, IOC Package & YARA Rule | Draft Templates (`artifacts/iocs_and_yara_draft.md`) |
| 08 | Containment, Eradication, Recovery & Playbooks | Documented (`playbooks/ir_playbooks_and_exec_summary.md`) |
| 09 | Executive Summary & Portfolio Delivery | Documented (`playbooks/ir_playbooks_and_exec_summary.md`) |

## Repository Structure
```text
dfir-meridian-lab/
├── README.md
├── docs/
│   ├── 01_ir_plan_and_coc.md
│   └── 02_lab_setup.md
├── artifacts/
│   ├── sample_phishing_header.txt
│   └── iocs_and_yara_draft.md
└── playbooks/
    └── ir_playbooks_and_exec_summary.md