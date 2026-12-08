## opnsense-enterprise-firewall-lab

Note: I Built this project as an assignment during my internship, then extended by me with a WireGuard VPN, Suricata IDS and Wazuh SIEM.

This project is about building a virtual Enterprise Network using OPNsense Firewall, with segmentation,
a default deny policy, a WireGuard VPN, intrusion detection (Suricata) and a SIEM (Wazuh).


## What this project shows
- Network segmentation with four internal networks and a rule for every allowed or blocked path
- Hardening of the firewall itself (separate admin account, HTTPS only, no SSH, session timeout)
- Remote access through WireGuard, limited to one approved server
- Detection of a port scan from Nmap with Suricata(IDS)
- Central logging in Wazuh, with a custom rule which maps the malicious attempt to MITRE ATT&CK T1046 (Network Service Discovery)


Everything was done using VMware using 5 virtual machines, which consisted of:
-OPNsense VM
-4 Kali Linux VMs:  
 *Kali Employee : acts as a staff PC.
 *Kali Admin: operates as the Admin user were we will configure the firewall from.
 *Kali Web Server : runs Apache as the company website.
 *Kali Guest : acts as a visitor, internet only.


## Network design

| Network | Subnet | Purpose | Test machine |
| --- | --- | --- | --- |
| WAN | 192.168.217.0/24 | Outside, firewall address .130 | VPN test client (.133) |
| LAN | 192.168.10.0/24 | Employees | kali-employee (.10) |
| DMZ | 192.168.20.0/24 | Company web server | kali-web (.10, Apache) |
| Guest | 192.168.30.0/24 | Visitors, internet only | kali-guest (.10) |
| MGMT | 192.168.40.0/24 | Administration and SIEM | kali-admin (.10), Wazuh (.20) |
| VPN | 10.10.10.0/24 | WireGuard tunnel | remote peer (.2) |

```
                 Internet / WAN
                       |
              [ OPNsense firewall ]
        ______/    |        |     \______
       |           |        |            |
      LAN         DMZ     Guest         MGMT
  employees   web server  visitors   admin + Wazuh SIEM



##FIREWALL RULES

 Rule Name              Description                 Allow/Block
-----------------------------------------------------------------
| FW-01/02 | Employees to web server, HTTP and HTTPS | Allow |
| FW-03 | Admin PC to web server, SSH                | Allow |
| FW-04 | Other employees to web server, SSH         | Block |
| FW-05 to FW-07 | Guest to LAN, DMZ and Management  | Block |
| FW-08, FW-09 | DMZ to LAN and Management           | Block |
| FW-10 | Admin PC to the firewall web page          | Allow |
| FW-11 | Employees to the firewall web page         | Block |
| FW-12 | WAN to internal networks                   | Block |

The reason why a specifc rule was made  and the test that proves that it works is in the report.

## Detection and monitoring

Suricata 8.0.6 runs in IDS mode on the LAN interface and protects the DMZ web server. setted up syslong so that can send alerts to a Wazuh SIEM on the management network.

## Tools

OPNsense 26.7, VMware Workstation 17, Kali Linux, Suricata 8.0.6, Wazuh 4.14, WireGuard, Nmap, tcpdump. 
