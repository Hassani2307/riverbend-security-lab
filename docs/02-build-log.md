# Build log

Steps in the order they were done, including the mistakes. Credentials are never recorded here; they live in a password manager.

## Day 1 (December 3, 2026): host preparation

| Step | What was done | Why |
|---|---|---|
| 1 | Reviewed the existing VirtualBox install (7.1.8). Found four old VMs with no virtual disks attached. | Know the starting state before building |
| 2 | Deleted the four empty VMs and unregistered old ISO entries (ISO files kept on disk) | Start from a clean, known baseline |
| 3 | Confirmed host resources: 16 GB RAM, 20 CPU threads | Size the lab to fit the hardware |
| 4 | Installed the VirtualBox 7.1.8 Extension Pack (version matched to VirtualBox) | Required for full device support |
| 5 | Created NAT Network `RiverbendNet`, 10.10.10.0/24, DHCP on | Isolated lab network |

## Day 2 (December 4, 2026): SIEM and domain controller

### Wazuh SIEM

| Step | What was done |
|---|---|
| 6 | Imported the Wazuh 4.14.11 OVA as `WAZUH`: 4 vCPU, RAM reduced from 8 GB to 5 GB, new MAC addresses generated |
| 7 | Before first boot: moved Adapter 1 from Bridged to NAT Network `RiverbendNet`, set graphics to VMSVGA, set hardware clock to UTC |
| 8 | First boot. DHCP assigned 10.10.10.4 |
| 9 | Changed the default Linux password for `wazuh-user` with `passwd` |
| 10 | Created a DHCP reservation so Wazuh always gets 10.10.10.10, then restarted the NAT network. Verified with `ip a` |
| 11 | Snapshot `Snapshot 1` (base with fixed IP) |
| 12 | Added port forwarding rule `wazuh-dashboard`: TCP 127.0.0.1:8443 to 10.10.10.10:443. Logged in to the dashboard |
| 13 | Changed the default dashboard `admin` password with `wazuh-passwords-tool.sh`. The tool also updated the Filebeat keystore. Verified the new password works and `admin/admin` fails |
| 14 | Cleared shell history (`history -c && history -w`) because earlier attempts contained the password |
| 15 | Snapshot `03-admin-password-changed` |

### Domain controller (DC01)

| Step | What was done |
|---|---|
| 16 | Created `DC01`: Windows Server 2022 Standard Evaluation (Desktop Experience), 2 vCPU, 2 GB RAM, 60 GB disk, NAT Network `RiverbendNet` |
| 17 | Set the DHCP pool to 10.10.10.100 to 200 so fixed server addresses never collide with leases |
| 18 | Static IP 10.10.10.5, gateway 10.10.10.1. Renamed the computer to DC01 |
| 19 | Corrected the time zone from UTC-08:00 to UTC-05:00 (Indiana East). Kerberos rejects logins when clocks drift more than 5 minutes, and the SIEM needs accurate timestamps |
| 20 | Confirmed Windows activation (180 day evaluation) |
| 21 | Snapshot `01-ip-name-set` |
| 22 | Installed the AD DS role and promoted DC01 to a new forest, `riverbend.local` (NetBIOS `RIVERBEND`), with DNS and Global Catalog |
| 23 | Set DC01's DNS to itself, added a DNS forwarder to 10.10.10.1, verified internal and internet name resolution |
| 24 | Snapshot `02-domain-controller` |
| 25 | Installed VirtualBox Guest Additions and enabled a bidirectional shared clipboard |
| 26 | Deployed the Wazuh agent to DC01 from the dashboard (server address 10.10.10.10, agent name DC01). Agent shows Active |
| 27 | Created OUs `Riverbend Staff`, `Riverbend Admins`, `Riverbend Computers` |
| 28 | Created staff accounts (`ddirector`, `ffinance`, `pprograms`, `iintern`) and a separate privileged account `adm.itadmin` in Domain Admins |
| 29 | *In progress:* setting up a password manager vault for lab credentials and resetting all new account passwords into it |

## Problems hit and how they were fixed

| Problem | Cause | Fix | Lesson |
|---|---|---|---|
| Network Name field greyed out on Wazuh | Picked **NAT** instead of **NAT Network** | Switched to NAT Network, `RiverbendNet` | NAT isolates each VM alone; NAT Network lets VMs talk to each other |
| Same NAT mistake on DC01 | Default adapter type on new VMs is NAT | Changed before first boot | Check the network line in VM details before booting |
| Typing in VirtualBox went to the wrong field | A Grammarly overlay captured focus | Disabled Grammarly for VirtualBox | Desktop helper apps can interfere with admin consoles |
| `command not found` for the password tool | Typo: `wazuh-passwords-tools.sh` | Retyped as `wazuh-passwords-tool.sh` | Linux paths are exact; use Tab completion |
| Password tool rejected the new password | Used `@`, which is not in Wazuh's allowed symbol set (`. * + ? -`) | Chose a password with an allowed symbol | Read the tool's policy error before retrying |
| Passwords visible in shell history and in photos | Password passed on the command line and photographed | Cleared history; rotating the exposed password is on the to do list | Command line secrets end up in history; prefer prompts or files |
| Lab passwords were not being tracked | No vault from the start | Adopted a password manager, reset all accounts into it | Credential management is a control, even in a lab |
| Time zone defaulted to Pacific | Windows install default | Set to UTC-05:00 | Time sync is a prerequisite for both Kerberos and log correlation |

## Snapshots

| VM | Snapshot | Taken after |
|---|---|---|
| WAZUH | Snapshot 1 | Fixed IP, Linux password changed |
| WAZUH | 03-admin-password-changed | Dashboard admin password changed |
| DC01 | 01-ip-name-set | Static IP, name, time zone |
| DC01 | 02-domain-controller | AD DS promotion and DNS |
| DC01 | 03-wazuh-agent | Wazuh agent installed |

## Next

* Build WS01 (Windows 11 Enterprise), join it to `riverbend.local`, install Sysmon and the Wazuh agent
* Build DONORDB (Ubuntu Server) with auditd and the Wazuh agent
