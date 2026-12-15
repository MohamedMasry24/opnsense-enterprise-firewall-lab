This file demonstrates the Entire process of how the project was done from the start till the end.


Phase 2: Virtual Lab Deployment 

The goal of this phase is to setting up the virtual enviornment and make sure everything is connected.

First of all we set up the firewall virtual machine then we set up 5 virtual network interface cards. 
1.WAN 
2.LAN 
3.DMZ
4.MGMT
5.GUEST

The WAN will use the NAT mode since he firewall reaches the internet through the host, and nothing is bridged to the organization's network.

<img width="959" height="846" alt="canvas" src="https://github.com/user-attachments/assets/97e213da-9ffa-42d4-b007-2b4a795c8a87" />

Figure 1: NAT gives internet access through the host without bridging to a real network.

Then lets add the 5 interfaces 

<img width="557" height="458" alt="image" src="https://github.com/user-attachments/assets/037e8b33-3e85-44f0-b431-6698d2a17f51" />

Figure 2: The firewall VM. Adapter 1 is NAT (WAN). Adapters 2 to 5 are LAN Segments, and the list shows the four
private segments.

##Creating the Virtual Machines

Now we will deploy the firewall and the client VMs with the addresses. We will use /24 prefix length.

After doing the intial configuration and setting up the interfaces correctly , the firewall should look like this:
<img width="314" height="122" alt="image" src="https://github.com/user-attachments/assets/746418df-3e2a-476c-9126-442a0cfc3c14" />

Figure 3


<img width="333" height="218" alt="image" src="https://github.com/user-attachments/assets/66b436aa-3159-475a-8da2-a34e4f3e80fc" />


##Connectivity Testing

Now we will assign the the addresses and the gateways , set up DNS , heck each routing table, test connectivity
between networks, and record what works before any security policy.

The same four commands were run on every client: 

ip route
cat /etc/resolv.conf
nslookup google.com
ping -c 3 192.168.40.1


"ip route" shows the routing table.
"cat /etc/resolv.conf" shows which DNS server the client uses (the firewall).
"nslookup google.com" asks that server for an address, which proves DNS works.
ping -c 3 sends 3 test packets to the gateway (the gateway depends on the VM we are using)


<img width="1014" height="848" alt="image" src="https://github.com/user-attachments/assets/f9fccba0-e01e-4c8f-bb8e-50b21c231daa" />
Figure 4: Employee client. Default route and DNS point to 192.168.10.1, and the gateway replies.

<img width="1085" height="845" alt="image" src="https://github.com/user-attachments/assets/c07cfcbf-fbfc-4518-9444-e6eb7ee1feca" />
Figure 5: Web server. Default route and DNS point to 192.168.20.1, and the gateway replies.

<img width="1040" height="848" alt="image" src="https://github.com/user-attachments/assets/47aacdd0-6a99-4e7e-928b-d7371f3a4146" />
Figure 6: Admin client. Default route and DNS point to 192.168.40.1, and the gateway replies.

<img width="1182" height="845" alt="image" src="https://github.com/user-attachments/assets/6c8778d2-772f-45e2-b228-da3d077bf92b" />
Figure 7: Guest client. Address 192.168.30.10/24 and default route via the firewall at 192.168.30.1.

<img width="779" height="399" alt="image" src="https://github.com/user-attachments/assets/a3ba3ec1-6d5c-4534-aeb3-1cba5600cb6c" />
Figure 8: Guest client resolving google.com through its gateway 192.168.30.1.

Now that everything is functioning properly lets temporarly add  "allow all" rules on each network so the starting point could be
recorded. With them, the Admin client reached both the Employee client and the web server.

<img width="986" height="646" alt="image" src="https://github.com/user-attachments/assets/496be503-e7c6-4f35-b080-03bfae92de01" />

Figure 9

<img width="1259" height="384" alt="image" src="https://github.com/user-attachments/assets/8908064f-7209-49ee-80a0-2cb118e8798e" />

Figure 10: The temporary baseline rules ("TEMP baseline allow all") that allowed this traffic. They were removed in
Phase 3.

## Phase 3: Firewall Security Policies

Task 3.1: Configure Basic Firewall Rules

We will implement the 12 security policies (FW-01 to FW-12). Allow DNS, NTP and similar traffic
separately, and give guests internet access without access to private networks.

all 12 rules were created on the interface where the traffic enters. FW-01 and FW-02 are one
rule that uses the alias PORT_WEB (ports 80 and 443).

<img width="674" height="515" alt="image" src="https://github.com/user-attachments/assets/eedf72d5-bb4e-476d-a719-81f9e62a3000" />


first of all lets make the aliases 

<img width="429" height="145" alt="image" src="https://github.com/user-attachments/assets/74a3997b-4230-4a56-8881-714357e133c3" />

figure 11: shows the aliases.Custom ones start with NET_, HOST_ and PORT_. The rest are built into OPNsense.

Now lets make the firewall rules 

<img width="1256" height="333" alt="image" src="https://github.com/user-attachments/assets/ecd35354-074f-4819-b108-b837e59af189" />

figure 12:  Employee LAN rules.

<img width="1256" height="248" alt="image" src="https://github.com/user-attachments/assets/e7d25d6c-b56d-4482-acc1-c99c74ba57fd" />

figure 13 : DMZ rules (FW-08, FW-09).

<img width="1256" height="313" alt="image" src="https://github.com/user-attachments/assets/57c5382e-702c-4d91-b7ae-9e8140c2521b" />

figure 14 : Guest rules.Blocked from accessing the Guest,Mgmt,DMZ. "!NETS_INTERNAL" destination
means "anything except our own networks".

<img width="1256" height="251" alt="image" src="https://github.com/user-attachments/assets/ef5d8a34-b564-4cd2-b9ee-060f1c4820a9" />

figure 15 : Management rules (FW-03, FW-10)

<img width="1256" height="236" alt="image" src="https://github.com/user-attachments/assets/d3d3434d-50d5-4534-8a3a-2c4149bd66ae" />

figure 16: WAN rules. FW-12 blocks unsolicited traffic, and one rule allows the VPN port which will be used in the 7th phase.


##Task 3.2: Advanced Rule Configuration

