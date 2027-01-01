# Phase 08 & 09: IR Playbooks, Executive Summary & Lessons Learned

## Executive Summary (Draft)
Meridian FinTech Ltd. scoped a simulated phishing-to-ransomware DFIR investigation targeting the Finance Department under NIST SP 800-61. This submission delivers the operational blueprint, Chain of Custody structure, isolated lab design, synthetic email triage sample, draft IOC/YARA templates, and response playbooks. Live memory/disk capture, FLARE-VM/REMnux analysis, and verified IOCs remain deferred pending baseline VM completion.

## Playbook 1: Ransomware Containment & Recovery
* **Containment:** Isolate affected Finance hosts from VLAN/network, block C2 egress at firewall, suspend compromised service accounts.
* **Eradication:** Remove malicious binaries, scheduled tasks, and Run/RunOnce persistence; re-image endpoints rather than trusting in-place cleanup.
* **Recovery:** Restore from verified offline backups, monitor EDR/SIEM for re-infection, and validate finance workflows before reconnect.

## Playbook 2: Business Email Compromise (BEC)
* **Containment:** Revoke active sessions/tokens, block forwarding rules, quarantine lookalike domains.
* **Eradication:** Audit OAuth grants and mailbox delegates; force MFA reset.
* **Recovery:** Issue out-of-band payment verification notices to AP/Finance staff.

## Playbook 3: Compromised Account
* **Containment:** Disable account, restrict VPN/remote access, capture volatile session artifacts if authorized.
* **Eradication:** Rotate credentials, inspect privilege changes and lateral RDP/SMB logons.
* **Recovery:** Re-enable under heightened monitoring and run a targeted tabletop review.

## Lessons Learned & Next Steps
* Lock clean `win11-clean-pre-flare` and `remnux-clean` snapshots before installing heavy analysis toolchains.
* Replace synthetic placeholders in `artifacts/` with SHA-256-verified evidence once the lab baseline finishes.