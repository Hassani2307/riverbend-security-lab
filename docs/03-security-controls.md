# Security controls applied so far

Hardening applied during the Phase 1 build, mapped to **NIST CSF 2.0** and **NIST SP 800-53 Rev. 5**. The mappings are the author's own judgment for a lab environment, not a formal assessment.

| # | Control applied | CSF 2.0 | SP 800-53 | Evidence |
|---|---|---|---|---|
| 1 | Lab runs on an isolated NAT network; no inbound access from the home network | PR.IR-01 | SC-7 | VirtualBox network settings |
| 2 | Single management port exposed, bound to `127.0.0.1` only | PR.IR-01 | SC-7, AC-17 | Port forwarding rule |
| 3 | Documented IP addressing plan; servers on fixed addresses, DHCP pool separated | ID.AM-01 | CM-8 | [Architecture](01-architecture.md) |
| 4 | Default credentials replaced on Wazuh (OS user and dashboard admin) | PR.AA-01 | IA-5 | Successful login with new password, failed login with `admin/admin` |
| 5 | Secrets removed from shell history after use | PR.DS-01 | IA-5(1) | `history -c && history -w` |
| 6 | Accurate time on all hosts (UTC hardware clock on Wazuh, correct time zone on DC01) | PR.PS-04 | AU-8 | DC01 Local Server panel |
| 7 | Snapshots taken before every risky change | PR.DS-11 | CP-9 | Snapshot list |
| 8 | Downloads verified against published checksums (Wazuh OVA, optional) | PR.DS-08 | SI-7 | `Get-FileHash` output |
| 9 | Central identity with Active Directory; accounts organized into OUs | PR.AA-01 | AC-2 | ADUC screenshot |
| 10 | Separate privileged account (`adm.itadmin`) instead of giving admin rights to a daily account | PR.AA-05 | AC-6, AC-6(2) | Riverbend Admins OU |
| 11 | New users must change their password at first logon | PR.AA-01 | IA-5 | User properties |
| 12 | Lab credentials stored in a password manager vault | PR.AA-01 | IA-5 | Process note (vault not shared) |
| 13 | Domain controller does not browse the web; admin tasks done from the host | PR.PS-01 | CM-7 | Process note |
| 14 | Domain controller logs shipped to the SIEM through the Wazuh agent | DE.CM-09, PR.PS-04 | AU-6, SI-4 | Agent shows Active in Wazuh |

## Known gaps (to address later)

| Gap | Risk | Planned fix |
|---|---|---|
| Wazuh dashboard uses a self signed certificate | Browser cannot verify the server identity | Accept for the lab; document as a finding |
| `.local` used as the AD domain name | Not Microsoft's recommended naming | Accept for the lab; note that production should use a subdomain of an owned domain |
| No CIS Benchmark baseline yet | Unknown configuration weaknesses | Phase 3 Wazuh SCA scan and remediation |
| Windows Update not yet run on DC01 | Missing patches | Run updates and record before and after |
