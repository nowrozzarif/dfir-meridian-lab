# Meridian FinTech Ltd. — Phase 02: Lab Setup & Tool Matrix

## 1. Host Prerequisites Verified
- Virtualization: VirtualBox (reused from prior lab setup)
- Version Control: Git installed
- Scripting Runtime: Python available

## 2. Isolated Network Design
- Network Mode: Host-Only / Isolated Virtual Network (no bridged access to LAN or external targets)
- Snapshot Policy: Clean baseline snapshot required for every VM before artifact replay or analysis

## 3. Planned VMs
- **FLARE-VM (Windows):** Static/dynamic malware analysis, Registry/Prefetch/LNK triage, memory/host tooling
- **REMnux (Linux):** Network/PCAP inspection, script decoding, YARA validation, indicator analysis
- **Target / Simulated Hosts:** `fin-wks-04` (Finance workstation), `lnx-gw-01` (gateway/log source), `mail-sim` (header/phishing reference)

## 4. Full Execution PDF Tool Tracker (Pending Install / Verification)
- **Acquisition & Triage:** Velociraptor, WinPmem, LiME, FTK Imager, `dd`, `dc3dd`
- **Email, Browser & Network:** Email Header Analyzer, CyberChef, Browser Forensics tooling, Wireshark, NetworkMiner
- **Host & Memory Forensics:** Autopsy, Sleuth Kit, KAPE, Eric Zimmerman Tools, Volatility 3
- **Malware & Reverse Engineering:** PEStudio, Detect It Easy (DIE), `strings`, `capa`, Procmon, Process Explorer, Regshot, ANY.RUN, Hybrid Analysis, Joe Sandbox, Ghidra, x64dbg
- **Timeline, Detection & Reporting:** Plaso, Timesketch, YARA, Git/GitHub

## 5. Verified VM Baselines (Phase 02)
- **REMnux (`remnux-noble-amd64-virtualbox`):** SHA-256 verified (`A6B164FE044A12A6C21AE1D0C1F9EBFFB708CEFB24EBAD0607434CDBF6841F73`), NIC1 set to Host-Only (`VirtualBox Host-Only Ethernet Adapter`, `192.168.56.0/24`), snapshot `baseline-pre-dfir` (`7266f9da-012b-423f-9485-d55887221df3`)
