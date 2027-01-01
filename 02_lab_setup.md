# Phase 02: Isolated Lab Setup & Forensic Workstation Blueprint

## Network Isolation Design
* **Topology:** Host-Only / Isolated VirtualBox network (external NAT/bridged adapters disabled during analysis)
* **Goal:** Prevent malware egress, C2 callbacks, or lateral spread to the host or home network

## Planned Virtual Machines
| VM Name | OS / Base | Role | Planned Snapshot | Status |
| :--- | :--- | :--- | :--- | :--- |
| `flare-vm-win` | Windows 11 26H2 (Enterprise Eval) | Windows DFIR & malware analysis | `win11-clean-pre-flare` | OOBE/baseline in progress |
| `remnux-lab` | REMnux | Linux traffic, script & static analysis | `remnux-clean` | Planned |

## Planned Tool Inventory (Deferred Until VMs Are Ready)
* **Triage & Acquisition:** Velociraptor, WinPmem, LIME, FTK Imager, `dd`, `dc3dd`
* **Disk & Registry:** Autopsy, Sleuth Kit, KAPE, Eric Zimmerman Tools, Plaso/Timesketch
* **Memory:** Volatility 3
* **Network & Email:** Wireshark, NetworkMiner, CyberChef, email header analyzer
* **Malware & RE:** PEStudio, Detect It Easy (DIE), `strings`, `capa`, Procmon, Process Explorer, Regshot, Ghidra, x64dbg