# Architecture

## Network design

All lab machines sit on one VirtualBox **NAT Network** named `RiverbendNet`.

* VMs can reach each other and the internet (needed for Windows activation, updates and agent downloads).
* Nothing on the home network can reach the VMs. This isolation is what makes it safe to run attack simulations later.
* The only way in from the host is a single port forwarding rule bound to `127.0.0.1`, so other devices on the home Wi-Fi cannot use it.

```
                 Home network (no inbound access to the lab)
                                  |
                        Windows host (16 GB RAM)
                          |  127.0.0.1:8443
                          |  (port forward, host only)
   +----------------------+--------------------------------------+
   |  RiverbendNet  10.10.10.0/24   gateway 10.10.10.1 (NAT)     |
   |                                                              |
   |  DC01    10.10.10.5   AD DS + DNS for riverbend.local        |
   |  WAZUH   10.10.10.10  SIEM, dashboard on :443                |
   |  WS01    DHCP pool    staff workstation (planned)            |
   |  DONORDB TBD          donor database server (planned)        |
   |  KALI    TBD          attacker, powered on only for tests    |
   +--------------------------------------------------------------+
```

## IP addressing plan

| Range | Use |
|---|---|
| 10.10.10.1 | VirtualBox NAT gateway (route to the internet) |
| 10.10.10.2 to 10.10.10.99 | Fixed addresses for servers |
| 10.10.10.100 to 10.10.10.200 | DHCP pool for workstations and test machines |

| Host | Address | How it is fixed |
|---|---|---|
| DC01 | 10.10.10.5 | Static IP configured in Windows |
| WAZUH | 10.10.10.10 | DHCP reservation tied to its MAC address |

DHCP pool set with:

```
VBoxManage dhcpserver modify --network=RiverbendNet --lower-ip=10.10.10.100 --upper-ip=10.10.10.200
```

## DNS

* DC01 is the DNS server for `riverbend.local`. Its own preferred DNS is `127.0.0.1`.
* A forwarder to `10.10.10.1` resolves internet names.
* Verified with `nslookup riverbend.local` (returns 10.10.10.5) and `nslookup google.com` (returns public addresses).

## VM sizing (16 GB host)

| VM | vCPU | RAM | Disk | When it runs |
|---|---|---|---|---|
| WAZUH | 4 | 5 GB | 50 GB | Always during lab work |
| DC01 | 2 | 2 GB | 60 GB | Always |
| WS01 | 2 | 3 GB | 64 GB | Always (planned) |
| DONORDB | 2 | 1 GB | 25 GB | Only when needed |
| KALI | 2 | 2 GB | default | Only during attack tests |

Rules of thumb: close heavy host apps (browser tabs, music) while the lab runs, and run only one SIEM at a time when Splunk or Elastic are added.

## Active Directory layout

```
riverbend.local
├── Riverbend Staff       (standard user accounts)
├── Riverbend Admins      (separate privileged accounts)
└── Riverbend Computers   (domain joined machines)
```
