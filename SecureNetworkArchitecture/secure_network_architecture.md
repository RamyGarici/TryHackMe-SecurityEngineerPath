# TryHackMe Security Engineer Path: Secure Network Architecture

## Network Segmentation

**How many trunks are present in this configuration?**
> 4

**What is the VLAN tag ID for interface eth12?**
> 30

### Key Concepts
* **Why VLANs?** Subnets alone don't stop threats like an infected BYOD device from reaching sensitive servers. VLANs isolate devices at Layer 2 using standardized 802.1Q tags on switch ports.
* **Native VLAN:** Automatically tags any incoming untagged traffic with a default VLAN ID.
* **Router on a Stick (ROAS):** To connect isolated VLANs, a single trunk link carries all tagged VLAN traffic between the switch and a router, which uses virtual sub-interfaces (e.g., `eth0.10`) as gateways.
* **Not enough:** Routing reconnects the VLANs—so firewall rules (ACLs) and zoning are still required to actually block unauthorized traffic.

---

## Common Secure Network Architecture

**From the above table, what zone would a user connecting to a public web server be in?**
> External

**From the above table, what zone would a public web server be in?**
> DMZ

**From the above table, what zone would a core domain controller be placed in?**
> Restricted

### Key Concepts
* **Why Security Zones?** While VLANs isolate traffic at Layer 2, security zones define the actual rules: who belongs in a VLAN and how traffic can move between them.

**The 6 Standard Zones:**
* **External:** Everything outside your network (e.g., Internet users).
* **DMZ:** Buffer zone separating untrusted networks from internal assets (e.g., public web servers, guest Wi-Fi, BYOD).
* **Trusted:** Standard internal network for regular employees without highly sensitive data (e.g., workstations).
* **Restricted:** High-security zone for critical assets (e.g., Domain Controllers, customer databases).
* **Management:** Dedicated to administrators managing infrastructure (e.g., backup servers, hypervisors).
* **Audit:** Dedicated to security monitoring and logging (e.g., SIEM, telemetry—often merged with Management).

* **How Enforcement Works:** Firewalls sit between zones to block or allow traffic (based on IP, MAC, or identity), and these rules are dictated by company security policies and compliance requirements.

---

## Network Security Policies and Controls

**According to the corresponding ACL policy, will the first packet result in a drop or accept?**
> accept

**According to the corresponding ACL policy, will the second packet result in a drop or accept?**
> drop

### Key Concepts
* **Why ACLs?** Once VLANs are routed together, ACLs (Access Control Lists) enforce security policies on the router by deciding whether to forward (permit) or drop (deny) packets.
* **ACL Structure & Concrete Example:** Each numbered ACL contains individual rules called ACEs (Access Control Entries) that match traffic based on source/destination IP addresses:
  * Create the ACL: `set policy access-list 1`
  * Add a description: `set policy access-list 1 description 'Block RAT host'`
  * Set the rule action (permit / deny): `set policy access-list 1 rule 1 action deny`
  * Match source or destination IP: `set policy access-list 1 rule 1 source 10.10.212.209`
* **The Limitation:** Basic standard ACLs only filter by Layer 3 IP addresses—they cannot inspect specific protocols/ports (like allowing only HTTP on a DMZ web server) or track connection states, which requires a dedicated firewall (next task).

---

## Task 5: Zone-Pair Policies and Filtering

**What is the flag found after filling in all blanks on the static site?**
> `THM{M05tly_53cure}`

![Screenshot](img001.png)

### Key Concepts
* **Stateless vs. Stateful:** Unlike basic ACLs (stateless), a stateful firewall tracks connection states (established, related, invalid) and filters traffic by protocol, port, and direction.
* **Zone-Pairs:** Traffic policies are directional (one-way) between two zones (e.g., `LAN -> DMZ` and `DMZ -> LAN`). Unmatched traffic is dropped by default (`default-action drop`).

---

## Validating Network Traffic

**Does SSL inspection require a man-in-the-middle proxy? (Y/N)**
> Y

**What platform processes data sent from an SSL proxy?**
> Unified Threat Management

### Key Concepts
* **Scenario & Problem:** Even with proper zoning and zone-pairs, allowing outbound HTTPS lets a phishing implant on a LAN machine hide its C2 beacon inside encrypted traffic, appearing legitimate to standard firewalls and analysts.
* **Solution (SSL/TLS Inspection & UTM):** An SSL proxy intercepts and decrypts encrypted protocols (HTTPS, POP3, SMTP) and feeds the cleartext into a Unified Threat Management (UTM) platform—such as web filters and IPS—for deep packet inspection.
* **Downsides & Risks:**
  * **MitM Exposure:** The proxy acts as a Man-in-the-Middle, exposing sensitive cleartext data like passwords.
  * **Bypass via Allowlists:** Whitelisting "safe" applications or trusted domains to reduce privacy risks allows advanced threat actors to evade inspection by routing C2 traffic through legitimate cloud providers or trusted domains.

---

## Addressing Common Attacks

**Where does DHCP snooping store leased IP addresses from untrusted hosts?**
> DHCP Binding Database

**Will a switch drop or accept a DHCPRELEASE packet?**
> Drop

**Does dynamic ARP inspection use the DHCP binding database? (Y/N)**
> Y

**Dynamic ARP inspection will match an IP address and what other packet detail?**
> Mac Address

### Key Concepts

**DHCP Snooping (Layer 2 Security):**
* **Purpose:** Acts as a firewall between untrusted hosts (client ports) and trusted DHCP servers (legitimate server port) to block rogue DHCP servers and DHCP starvation attacks.
* **DHCP Binding Database:** Monitors legitimate leases on untrusted ports and records `MAC Address + Leased IP + VLAN + Switch Interface` as the network's source of truth.
* **Drop Conditions (on untrusted interfaces):**
  * Server-side DHCP responses (`DHCPOFFER`, `DHCPACK`) coming from an untrusted port or outside the network.
  * Mismatch between the Ethernet source MAC address and the DHCP client hardware address (`CHADDR`).
  * `DHCPRELEASE` or `DHCPDECLINE` packets received on an interface that does not match the registered interface for that source IP.
  * DHCP packets containing a non-zero relay agent address (`giaddr != 0.0.0.0`).
  * Rate-limit violations (excessive DHCP packets per second).

**Dynamic ARP Inspection — DAI (Layer 2 Security):**
* **Purpose:** Validates and rate-limits ARP packets to prevent ARP Spoofing / Man-in-the-Middle attacks.
* **Mechanism:** Compares the Sender MAC and Sender IP of incoming ARP packets against the DHCP Binding Database populated by DHCP snooping. If the pair is mismatched or missing, the switch logs and drops the packet.
