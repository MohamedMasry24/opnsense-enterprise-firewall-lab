# Enterprise Firewall Deployment: Short Report

Dec 4, 2026 · Mohamed

## Overview

An OPNsense 26.7 firewall in VMware Workstation 17 separates four internal networks behind a default deny policy, and every test below matched the expected result. This short report keeps the assignment tasks (Phases 2 to 9) with one key screenshot per topic. A longer version has every screenshot, and the IDS and SIEM extension is summarised at the end.

| Network | Subnet | Hosts | Purpose |
| --- | --- | --- | --- |
| WAN | 192.168.217.0/24 | Firewall .130 (DHCP, VMware NAT) | Outside |
| Employee LAN | 192.168.10.0/24 | Gateway .1, client .10 | Staff |
| DMZ | 192.168.20.0/24 | Gateway .1, web server .10 | Company server |
| Guest | 192.168.30.0/24 | Gateway .1, client .10 | Visitors |
| Management | 192.168.40.0/24 | Gateway .1, admin PC .10 | Administration |
| VPN | 10.10.10.0/24 | Firewall .1, peer .2 | WireGuard remote access |

## Phase 2: Virtual Lab Deployment

**Task 2.1: Prepare the environment.**

**Question:** how do we build the lab so it cannot touch any real network?

**Answer:** the firewall VM has five network cards. The WAN card uses VMware NAT (nothing is bridged), and four cards join private LAN Segments for LAN, DMZ, Guest and Management.

![](images/f01.jpg)

*Figure 1: The firewall VM. Adapter 1 is NAT (WAN), adapters 2 to 5 are the four private LAN Segments.*

**Task 2.2: Create the virtual machines.**

**Question:** how do we deploy the firewall and the clients with the addresses from the design?

**Answer:** one OPNsense firewall and four Linux clients, each on a /24 network with its gateway on the firewall (addresses in the Overview table).

![](images/f02.jpg)

*Figure 2: OPNsense console showing the four internal gateways and the WAN address 192.168.217.130 from DHCP.*

**Task 2.3: Connectivity testing.**

**Question:** does each client reach its gateway and DNS before any policy exists?

**Answer:** yes. On every client, `ip route`, `cat /etc/resolv.conf`, `nslookup google.com` and `ping -c 3` showed the default route and DNS pointing at the firewall. With temporary allow-all rules, the Admin client also reached the Employee client and the web server (0% loss, TTL 63, which shows the packets crossed the firewall). Those temporary rules were removed in Phase 3.

## Phase 3: Firewall Security Policies

**Task 3.1: Configure basic firewall rules.**

**Question:** how do we implement the 12 policies (FW-01 to FW-12)?

**Answer:** each rule was created on the interface where the traffic enters. DNS and NTP are allowed by separate rules, and guests get internet access only.

| ID | Traffic | Action |
| --- | --- | --- |
| FW-01/02 | Employee LAN to web server, HTTP and HTTPS | Allow |
| FW-03 | Admin PC to web server, SSH | Allow |
| FW-04 | Other employees to web server, SSH | Block |
| FW-05 | Guest to Employee LAN | Block |
| FW-06 | Guest to DMZ | Block |
| FW-07 | Guest to Management | Block |
| FW-08 | DMZ to Employee LAN | Block |
| FW-09 | DMZ to Management | Block |
| FW-10 | Admin PC to firewall web page, HTTPS | Allow |
| FW-11 | Employee LAN to firewall web page | Block |
| FW-12 | WAN to internal networks | Block |

![](images/f03.jpg)

*Figure 3: Guest rules. Three blocks first, then DNS and internet web only. The destination "!NETS\_INTERNAL" means anything except our own networks.*

**Task 3.2: Advanced rule configuration.**

**Question:** how do we apply default deny, sensible order, logging and restricted administration?

**Answer:**

- **Default deny:** anything not allowed is dropped. The default allow rules were removed.
- **Aliases and order:** networks, servers and ports are named once (for example NETS\_INTERNAL). Specific rules sit above general ones, so FW-04 is above the web allow rule.
- **Logging:** block rules have logging on, so each denied attempt appears in Live View with its rule label.
- **Administration:** only the Admin PC may open the firewall web page (FW-10), and the anti-lockout rule was turned off.
- **IPv6:** not used. The default IPv6 allow rule was removed.

**Task 3.3: NAT configuration.**

**Question:** how is outbound NAT set up, and does NAT give unrestricted access?

**Answer:** automatic outbound NAT translates all internal networks to the WAN address 192.168.217.130. The Employee client sees one public address (`curl -s https://ifconfig.me`). The outside client could not reach the firewall page or the DMZ server. A guest reaches the approved website through NAT, but its connections to Employee LAN and Management stay blocked, so NAT is not permission.

![](images/f04.jpg)

*Figure 4: Source NAT in automatic mode. Internal networks are translated to the WAN address.*

## Phase 4: Firewall Hardening

**Task 4.1: Secure the firewall.**

**Question:** how do we secure the firewall itself?

**Answer:**

| Item | What was done |
| --- | --- |
| Default credentials | The root password was changed |
| Separate admin | New account fw-admin in the admins group, tested by logging in |
| Management services | SSH server disabled. The firewall is managed only through the web page |
| Secure management | The web page uses HTTPS only and listens on the Management interface only |
| Source restriction | Only the Admin PC may open it (FW-10, FW-11) |
| Session timeout | Idle admin sessions end after 15 minutes |
| Time and DNS | The four OPNsense NTP pool servers, and the firewall's own DNS service |
| Updates | 103 updates are pending (open item, see Phase 9) |

![](images/f05.jpg)

*Figure 5: The web page listens on the MGMT interface only.*

**Task 4.2: Firewall security review.**

**Question:** which insecure configuration choices exist, and how could each affect security?

**Answer:**

| Insecure choice | What could happen | Status |
| --- | --- | --- |
| Default root password and no other admin | Anyone who guesses it controls the network | Fixed |
| Admin page open to every network | A guest or employee could attack the firewall | Fixed |
| SSH server enabled | Attackers can guess passwords on it | Fixed |
| Admin page over HTTP | Admin passwords travel as readable text | Fixed |
| Broad allow rules such as "allow LAN to any" | One compromised PC reaches everything | Fixed |
| Outdated software | Known vulnerabilities stay open | Open |
| "Block private networks" off on WAN | Fake internal addresses from outside are not dropped | Lab only, needed because the lab WAN is private |

## Phase 5: Network Security Testing

**Task 5.1: Connectivity tests.**

**Question:** do the 15 required traffic scenarios behave as the policy says?

**Answer:** all 15 matched the expected result.

| # | Test | Expected | Actual |
| --- | --- | --- | --- |
| 1 | Employee to web server, HTTP | Works | HTTP 200 |
| 2 | Employee to web server, HTTPS | Works | HTTP 200 |
| 3 | Employee SSH to web server | Blocked | Timed out |
| 4 | Admin SSH to web server | Works | Logged in |
| 5 | Guest to Employee LAN | Blocked | 100% packet loss |
| 6 | Guest to DMZ | Blocked | Timed out |
| 7 | Guest to Management | Blocked | 100% packet loss |
| 8 | Web server to Employee LAN | Blocked | 100% packet loss |
| 9 | Web server to Management | Blocked | 100% packet loss |
| 10 | Employee to firewall web page | Blocked | Timed out |
| 11 | Admin to firewall web page | Works | HTTP 200 |
| 12 | Guest to approved website | Works | HTTP 200 |
| 13 | Outside client to internal server | Blocked | Timed out |
| 14 | DNS name lookup | Works | google.com resolved |
| 15 | Return traffic of an allowed session | Works | HTTP 200 |

![](images/f06.jpg)

*Figure 6: Employee client tests. Two HTTP 200 lines, timeouts for SSH and the firewall page, and a DNS answer from 192.168.10.1.*

![](images/f07.jpg)

*Figure 7: Guest client tests. 100% packet loss to Employee LAN and Management, a timeout to the DMZ, and HTTP/2 200 for the approved website.*

**Task 5.2: Port scanning.**

**Question:** which ports of the web server can each network see, and which rule explains each difference?

**Answer:** the command was `nmap -Pn -sV -p 22,80,443 192.168.20.10`. "Open" means a service answers, and "filtered" means a firewall drops the packets.

| Scanned from | Port 22 | Port 80 | Port 443 | Rule behind it |
| --- | --- | --- | --- | --- |
| The server itself (before) | open | open | open | None, this is what the server offers |
| Employee LAN (after) | filtered | open | open | FW-04 blocks SSH, FW-01/02 allow web |
| Guest network (after) | filtered | filtered | filtered | FW-06 blocks everything |

![](images/f08.jpg)

*Figure 8: Scan from the Guest network. All three ports are filtered.*

**Task 5.3: Packet analysis.**

**Question:** what does allowed traffic look like on the wire compared with blocked traffic?

**Answer:** an allowed web connection shows the full three-way handshake (SYN, SYN/ACK, ACK), then the HTTP request and "200 OK". A blocked SSH attempt shows only repeated SYN packets and no reply. A capture alone cannot prove which rule acted, because a switched-off server looks the same. The firewall log names the rule (FW-04 for the blocked SSH).

![](images/f18.jpg)

*Figure 9: Wireshark capture of a permitted HTTP connection. Packets 1 to 3 are the handshake (SYN, SYN/ACK, ACK), followed by the HTTP request and "200 OK".*

![](images/f19.jpg)

*Figure 10: Wireshark capture of a blocked SSH attempt (filter tcp.port==22). Only repeated SYN lines appear, with no reply.*

## Phase 6: Logging and Security Monitoring

All times in the firewall logs are UTC. The Kali screens show a clock 5 hours behind.

**Task 6.1: Firewall log analysis.**

**Question:** how do we log allowed and blocked traffic and read who talked to whom, on which port, and which rule matched?

**Answer:** the rules log every decision, and each decision is one line in Firewall > Log Files > Live View with the interface, time, source, destination, protocol, action and rule label. The Overview page showed 4,474 blocked lines (about 89%) and 526 allowed lines (about 11%). The two biggest numbers are harmless. UDP 1947 broadcasts from the VMware host are dropped by "Block private networks from WAN", and DNS requests from the DMZ and Management servers are blocked because no DNS rule exists for them (a design gap, listed in Phase 9).

**Task 6.2: Security event investigation.**

**Question:** what happens when four suspicious events are simulated, and which rule acts on each?

**Answer:** all four were blocked by the expected rule and are traceable in the log by time, source, destination and label.

| Event | From and to | Result | Rule |
| --- | --- | --- | --- |
| 1. Five repeated SSH attempts | 192.168.10.10 to 192.168.20.10 port 22 | Blocked | FW-04 |
| 2. Guest probes three networks on ports 22, 80 and 443 | 192.168.30.10 to .10.10, .20.10 and .40.10 | All nine ports filtered | FW-05, FW-06, FW-07 |
| 3. Prohibited port (Remote Desktop) | 192.168.10.10 to 192.168.20.10 port 3389 | Blocked | Default deny |
| 4. Employee opens the firewall page | 192.168.10.10 to 192.168.10.1 port 443 | Blocked | FW-11 |

Event 2 has the highest priority, because one guest device touching several networks looks like scanning.

![](images/f09.jpg)

*Figure 11: Live View for events 1, 3 and 4. FW-04, Default deny (port 3389) and FW-11 (port 443).*

![](images/f10.jpg)

*Figure 12: Live View for event 2. One source (192.168.30.10) reaching three networks in about 2 seconds, with a different rule for each network.*

**Task 6.3: Monitoring summary.**

**Question:** what is the one-page view of blocked traffic, allowed traffic and the rules that fire most?

**Answer:** Default deny fires most, then "Block private networks from WAN", then FW-04, FW-05, FW-06, FW-07 and FW-11 from the simulated events. Every Guest line in the captured views was a block. Follow-ups are to decide whether the DMZ and Management really need DNS, and to lower the logging on the private-network rule to cut noise. Logs stay on the firewall only, so there is no alert and no copy if the VM is lost (see Phase 9).

## Phase 7: VPN Configuration

**Task 7.1: Secure remote access.**

**Question:** how does a remote user connect securely, reach only the approved resource, be blocked from everything else, and be removed again when needed?

**Answer:** WireGuard (built into OPNsense) gives one test peer, vpn-test-user, remote access. The VPN has its own network, 10.10.10.0/24. WireGuard uses key pairs instead of passwords. The firewall only holds the client's public key, and the client keeps its private key in a file locked with `chmod 600`. Three rules do the work:

| Where | Rule | Why |
| --- | --- | --- |
| WAN | Pass UDP to this firewall, port 51820, logged | The only door for the VPN |
| WireGuard | Pass NET\_VPN to HOST\_WEB on PORT\_WEB (ports 80 and 443) | A VPN user may open the DMZ web server |
| WireGuard | Block NET\_VPN to NETS\_INTERNAL | Everything else stays closed |

![](images/f11.jpg)

*Figure 13: The two WireGuard rules, in order. Rule 1 passes the VPN to the web server, rule 2 blocks all other internal networks.*

Results:

| Test | Result |
| --- | --- |
| Web server from the outside client, tunnel down | Connection timed out |
| Same request with the tunnel up | The page "DMZ Web Server" loads |
| Ping to the Employee and Management PCs, with the client forcing traffic into the tunnel | 100% packet loss, blocked on wg0 by the rule above |
| Handshake and traffic counters | Recent handshake, real bytes in and out |
| WireGuard log at Warning level | No errors |

![](images/f12.jpg)

*Figure 14: With the tunnel up, the web server page loads instead of a timeout.*

![](images/f13.jpg)

*Figure 15: A VPN user cannot reach the other networks. 100% packet loss to 192.168.10.10 and 192.168.40.10.*

**Revoking access.** Untick Enabled on the peer (or delete it) in VPN > WireGuard > Peers and click Apply, and the firewall stops accepting that key at once. If a client key is lost, delete the peer and create a new one with a new key pair. This procedure was documented, not run.

## Phase 8: Troubleshooting and Incident Response

**Task 8.1: Firewall troubleshooting.**

**Question:** can three firewall problems be reproduced on purpose and then fixed, with the symptom, root cause, tools, fix and proof for each?

**Answer:** three problems were created with temporary rules named "(Phase 8 test)" and then fixed. The tools were `curl` and `ssh` from the clients, Live View to read the rule label, and the rules list to see the order.

| Problem | Symptom | Root cause | Fix and proof |
| --- | --- | --- | --- |
| 1. Wrong rule order | Employee cannot open the DMZ website | A broad block rule sits above the allow rule FW-01/02 | Move the block below the allow. Both curl commands return HTTP 200 |
| 2. Overly broad rule | SSH works from an Employee PC | A broad allow rule sits above FW-04 | Delete the broad allow. SSH now ends in "Connection timed out" |
| 3. NAT problem | DNS works but the internet does not | Source NAT generation was disabled | Set it back to Automatic. No screenshot of the rerun was captured |

**Task 8.2: Incident response scenario.**

**Question:** what is the short incident report for repeated unauthorized SSH attempts from a Guest machine to a DMZ server?

**Answer:** the incident was simulated with a loop of 8 SSH attempts from the Guest client.

| Item | Finding |
| --- | --- |
| Detection | Live View showed a run of blocked TCP 22 lines from 192.168.30.10 to 192.168.20.10, all with the same rule label |
| Evidence | Source, destination, port, time and rule of each line: 8 attempts in about 15 seconds |
| Impact if it had worked | A guest machine could guess passwords on a DMZ server and use it to reach other networks |
| Did access succeed? | No. Every line is a block under FW-06 |
| Containment | Find the device behind 192.168.30.10 and disconnect it, or add a temporary block for that host. Leave FW-06 unchanged |
| Prevention | Keep Guest isolated by default deny and FW-05 to FW-07. Harden SSH on the server and allow it only from the Admin PC |
| Monitoring | Alert when one source gets many blocks on port 22 in a minute, and send logs to a central server |

![](images/f14.jpg)

*Figure 16: The evidence the security team would collect. Filtered on source 192.168.30.10 and destination 192.168.20.10 port 22, every line is blocked by FW-06.*

## Phase 9: Firewall Audit and Recommendations

**Task 9.1: Audit the configuration.**

**Question:** what is unnecessary, redundant, too permissive, missing, unused or a single point of failure?

**Answer:**

| Check | Finding |
| --- | --- |
| Unnecessary rules | None left. The two TEMP test rules from Phase 8 were deleted |
| Redundant rules | FW-05 to FW-09 and FW-12 repeat default deny, and are kept on purpose because each gives its own named log line |
| Too permissive | The WireGuard rule on the WAN accepts any host on the WAN network. NETS\_INTERNAL does not include NET\_VPN, so LAN could reach the VPN network on ports 80 and 443 |
| Missing restrictions | DMZ and Management have no DNS or NTP rules, and nothing limits repeated SSH attempts |
| Unused aliases | None |
| Management access | Good: HTTPS only, Management network only, SSH off, 15 minute timeout. Risks: password only, root account still exists, one admin PC, anti-lockout rule disabled |
| Missing monitoring | Logs stay on the firewall only, with no alerts and no intrusion detection, and 103 updates are waiting |
| Single points of failure | One firewall VM, one WAN link, no standby, manual backups |

![](images/f15.jpg)

*Figure 17: The dashboard. Pending updates, and a services list (Packet Filter, Syslog-ng, Unbound, WireGuard) with no intrusion detection service.*

**Task 9.2: Security improvement plan.**

**Question:** which improvements would strengthen the network, with risk, solution, priority and benefit for each?

**Answer:** ten improvements, from the highest priority:

| # | Improvement | Risk it addresses | Priority |
| --- | --- | --- | --- |
| 1 | Send logs to a remote syslog server and add alerts | Evidence is lost if the firewall fails, and nobody is alerted | High |
| 2 | Two-factor login and a second named admin account | Password-only access and a shared root account | High |
| 3 | Install the 103 pending updates | Known vulnerabilities | High |
| 4 | Automatic off-box configuration backups | A mistake or VM loss means a rebuild | High |
| 5 | Turn on intrusion detection (Suricata) in alert mode | Attacks inside allowed traffic are not seen | Medium |
| 6 | Narrow DNS and NTP rules for DMZ and Management | Servers cannot resolve names or sync time, and the log fills with noise | Medium |
| 7 | Add NET\_VPN to the NETS\_INTERNAL alias | The VPN network counts as outside in web rules | Medium |
| 8 | Harden and rate-limit SSH on the web server | Password guessing | Medium |
| 9 | Restrict the WireGuard WAN rule and add a pre-shared key | The VPN port is open to the whole WAN network | Medium |
| 10 | Standby firewall (CARP high availability) | Single point of failure | Low |

## Extension: IDS and SIEM

Improvements 1 and 5 of the plan were built afterwards. Suricata 8.0.6 runs in IDS mode on the LAN interface and protects the DMZ web server, and its alerts are sent by syslog (UDP 514) to a Wazuh SIEM on the Management network.

| Test from the Employee client | Detection type | Result |
| --- | --- | --- |
| SYN port scan of the web server | Behaviour | 201 alerts in about one second, from one source port to many destination ports |
| Nmap script (`--script http-title`) | Signature | Emerging Threats rule SID 2009358 fired |
| Alert forwarded to Wazuh | Custom rule 100100 | Alert raised for the port scan |

![](images/f16.jpg)

*Figure 18: Suricata alert for the Nmap scripting engine (SID 2009358), from 192.168.10.10 to the web server on port 80.*

![](images/f17.jpg)

*Figure 19: The same alert in Wazuh, with rule 100100.*

The full report and the repository document this part in detail.
