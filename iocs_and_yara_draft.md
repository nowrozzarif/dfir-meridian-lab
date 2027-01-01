# Phase 07 Draft: IOC Schema & Untested YARA Rule

> **Note:** Placeholder/draft templates only. No live malware samples were detonated, and no real file hashes, IPs, or domains are included.

## IOC Package Schema
| Type | Indicator | Confidence | Context |
| :--- | :--- | :--- | :--- |
| domain | `example-payroll-notify.invalid` | Low (synthetic) | Spoofed AP sender in `sample_phishing_header.txt` |
| ipv4 | `198.51.100.44` | Low (RFC 5737 test IP) | Relay IP in synthetic header |
| sha256 | `PENDING_LIVE_SAMPLE` | N/A | Populate after Phase 03/06 acquisition |
| registry | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | Low (template) | Persistence check placeholder |

## Draft YARA Rule (Template — Unverified)
```yara
rule Meridian_Simulated_Ransomware_Draft
{
    meta:
        author = "Lab Prep"
        status = "DRAFT_UNTESTED"
        scenario = "Meridian FinTech Ltd. (Phishing-to-Ransomware)"

    strings:
        $note1 = "YOUR FILES HAVE BEEN ENCRYPTED" ascii wide nocase
        $cmd1  = "vssadmin delete shadows" ascii wide nocase

    condition:
        uint16(0) == 0x5A4D and any of them
}