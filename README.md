# Riverbend Security Lab

A home security lab built to practice **log monitoring** and **governance, risk and compliance (GRC)** work the way an analyst or consultant would do it for a real client.

The client is **Riverbend Community Center**, a fictional 40 person nonprofit that runs youth programs, a food pantry and donor events. It holds donor records, volunteer data and information about minors, and it has no security team. Everything in this repo is a simulated organization with invented data.

> Status: **Phase 1 (foundation) in progress.** Last updated December 4, 2026.

![VirtualBox Manager showing the WAZUH SIEM and DC01 domain controller running on the isolated RiverbendNet network](evidence/10-virtualbox-all-vms.png)

## What is built so far

| Component | Role | Address | Status |
|---|---|---|---|
| RiverbendNet | Isolated VirtualBox NAT Network | 10.10.10.0/24 | Done |
| WAZUH | SIEM, compliance scanning (Wazuh 4.14.11 OVA) | 10.10.10.10 | Done, hardened |
| DC01 | Windows Server 2022 domain controller for `riverbend.local` (AD DS + DNS) | 10.10.10.5 | Done, reporting to Wazuh |
| WS01 | Windows 11 Enterprise staff workstation | DHCP pool | Next |
| DONORDB | Ubuntu Server, simulated donor database | TBD | Planned |
| KALI | Attacker VM for test scenarios | TBD | Planned |

## Documentation

| Doc | What it covers |
|---|---|
| [Architecture](docs/01-architecture.md) | Network design, IP addressing plan, VM sizing for a 16 GB host |
| [Build log](docs/02-build-log.md) | Every step taken so far, in order, with the problems hit and how they were fixed |
| [Security controls](docs/03-security-controls.md) | Hardening applied so far, mapped to NIST CSF 2.0 and NIST SP 800-53 |
| [Evidence](evidence/README.md) | Screenshots that back up each claim (no credentials) |

## Roadmap

1. **Foundation:** isolated network, Wazuh SIEM, domain controller, workstation, Sysmon *(in progress)*
2. **Detection:** simulated attacks (SSH brute force, rogue admin, encoded PowerShell, file tampering), incident reports mapped to MITRE ATT&CK, rule tuning in Wazuh and Splunk
3. **GRC assessment:** CIS Benchmark baseline, risk register and policies in eramba, Nessus scan, remediation and rescan, POA&M
4. **Reporting:** metrics dashboard, executive summary, Elastic Security as a second SIEM

## Tools

VirtualBox 7.1.8, Wazuh 4.14.11, Windows Server 2022 (Active Directory, DNS), planned: Sysmon, Splunk Enterprise (Free license), Elastic Security, Tenable Nessus Essentials Plus, eramba Community, TheHive.

## Host constraints

Runs on a single Windows laptop with 16 GB RAM and 20 CPU threads. VM memory is budgeted to roughly 10 GB, so heavy components run one at a time. See [Architecture](docs/01-architecture.md).
