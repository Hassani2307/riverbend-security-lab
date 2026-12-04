# Evidence

Screenshots that support the build log and controls table.

**Before adding any image:** make sure no password, recovery key or command line containing a secret is visible. Crop or blur if needed.

| File | What it shows | Status |
|---|---|---|
| [`10-virtualbox-all-vms.png`](10-virtualbox-all-vms.png) | VirtualBox Manager with WAZUH and DC01 running, DC01 on NAT Network RiverbendNet | Captured |
| [`01-virtualbox-natnetwork.png`](01-virtualbox-natnetwork.png) | RiverbendNet, 10.10.10.0/24, DHCP enabled | Captured |
| [`01b-dashboard-port-forward.png`](01b-dashboard-port-forward.png) | Only inbound path: TCP 127.0.0.1:8443 to 10.10.10.10:443 | Captured |
| [`02-wazuh-vm-settings.png`](02-wazuh-vm-settings.png) | WAZUH VM: 5120 MB, 4 vCPU, VMSVGA, Wazuh 4.14.11 disk, NAT Network RiverbendNet | Captured |
| `03-wazuh-static-ip.png` | `ip a` output showing 10.10.10.10 on eth0 | To capture (run `clear` first) |
| `04-wazuh-dashboard-first-login.png` | Dashboard home page | To capture |
| `05-wazuh-admin-rotated.png` | Password tool output ending in "Password changed" (command line cropped out) | To capture at next rotation |
| [`06-dc01-local-server.png`](06-dc01-local-server.png) | DC01, domain riverbend.local, 10.10.10.5, time zone UTC-05:00, Windows activated | Captured |
| [`07-dc01-nslookup.png`](07-dc01-nslookup.png) | riverbend.local resolves to 10.10.10.5; internet names resolve through the forwarder | Captured |
| `08-wazuh-agent-dc01-active.png` | Wazuh agents list with DC01 active | To capture |
| [`08b-dc01-agent-install.png`](08b-dc01-agent-install.png) | Wazuh agent installed on DC01 pointing at 10.10.10.10, service started | Captured |
| [`09-aduc-ous-users.png`](09-aduc-ous-users.png) | OUs Riverbend Admins, Computers, Staff; four staff accounts | Captured |
