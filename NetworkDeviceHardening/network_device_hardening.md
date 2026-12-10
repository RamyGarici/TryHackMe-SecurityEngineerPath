# Network Device Hardening

## 1. Common Threats and Attack Vectors

### Lab Questions
* **The device that is used to control and manage network resources is called?** `Network device`
* **A threat vector that includes disruption of critical devices and services to make them unavailable to genuine users is called?** `Denial of Service`

### Key Concepts
* **Network Devices vs. Endpoint Devices:**
  * **Endpoint Devices:** Located at the network edge, they generate or consume data and interact directly with users (e.g., laptops, smartphones, servers, printers, IoT devices).
  * **Network Devices:** Form the network backbone, routing, filtering, and forwarding traffic between endpoints (e.g., routers, switches, firewalls, access points).
* **Why Harden Network Devices?**
  * Hardening network devices ensures the **CIA triad** (Confidentiality, Integrity, and Availability) by preventing unauthorized access, enforcing strict access policies, stopping data theft, and keeping critical systems online.

| Threat | Goal | Common Attack Vectors |
| :--- | :--- | :--- |
| **Unauthorized Access** | Gain control over a device and pivot across the network. | Brute-force/dictionary password attacks, exploiting known vulnerabilities (e.g., RCE), and phishing administrators. |
| **Denial of Service (DoS)** | Disrupt critical devices so legitimate users lose access. | Request flooding, exploiting resource/logic flaws, and sending malformed packets. |
| **Man-in-the-Middle (MitM)** | Intercept, steal, or alter traffic between two parties. | ARP spoofing, DNS spoofing, and Rogue Access Points. |
| **Privilege Escalation** | Move from low-level permissions to full admin rights. | Weak or reused admin passwords, local exploits, and misconfigurations. |
| **Bandwidth Theft / Hotlinking** | Consume a target's network capacity without permission. | Linking external media directly to the target's server, mass scraping, DoS, and malware. |

---

## 2. Common Hardening Techniques

### Lab Questions
* **Suppose you are configuring a router; which of the following could be considered an insecure protocol?**
  * A: HTTPS
  * **B: FTP** *(Correct Answer)*
  * C: SSH
  * D: IPsec
* **The protocol for sending log messages to a centralized server for storage and analysis is called?** `Syslog`

### Key Concepts
* **General Hardening Techniques (Reducing Attack Surface):**
  * **Updating & Patching:** Keep device OS and firmware up to date to fix known vulnerabilities.
  * **Disabling Unnecessary Services & Ports:** Shut down unused physical interfaces and block unnecessary virtual ports/services to minimize entry points.
  * **Principle of Least Privilege (POLP):** Grant users and processes only the minimum permissions needed for their role.
  * **Logs Monitoring & Regular Backups:** Continuously monitor activity for anomalies and back up system configurations regularly for fast recovery.
  * **Strong Passwords & MFA:** Replace default credentials with complex passwords and enforce Multi-Factor Authentication (MFA).
* **Securing Network Protocols:**
  * **Enforce Secure Protocols:** Use encrypted protocols like SSH, HTTPS (SSL/TLS), and IPsec to prevent interception and Man-in-the-Middle attacks.
  * **Block Insecure Protocols:** Disable cleartext protocols (Telnet, HTTP, FTP, SMTP) and ensure inherently secure protocols (LDAP, RDP, SIPS) are properly configured so they cannot be exploited.
* **Monitoring and Logging Controls:**
  * **Syslog:** Centralizes and standardizes log messages on a remote server for storage and security analysis.
  * **SNMP Traps:** Automated alerts sent by network devices to a management system when specific events or thresholds occur.
  * **NetFlow:** Collects network traffic metadata (who talked to whom, volume, ports) for flow monitoring and anomaly detection.
  * **Packet Captures (PCAP):** Records full raw network traffic for deep inspection and forensic analysis using tools like Wireshark.

---

## 3. Hardening Virtual Private Networks (VPN)

### Lab Questions
* **Update the config file to use cipher AES-128-CBC. What is the flag value linked with the cipher directive?** `THM{CIPHER_UPDATED_1101}`
* **Update the config file to use auth SHA512. What is the flag value linked with the auth directive?** `THM{AUTH_UPDATED_123}`
* **As per the config file, what is the port number for the OpenVPN server?** `1194`

### Key Concepts
* **Purpose of VPN Hardening:** Secures remote communication and protects sensitive data in transit by adding extra layers of defense (strong encryption, authentication, and access restrictions) against evolving cyberattacks.
* **Strong Encryption (`cipher`):** Protects data confidentiality inside the VPN tunnel using robust algorithms like `AES-256-CBC` instead of weaker or outdated ciphers (such as Blowfish or AES-128).
* **Strong Packet Authentication (`auth`):** Ensures data integrity and authenticity by combining TLS with secure cryptographic hashing algorithms like `SHA-256` or `SHA-512` (avoiding broken hashes like MD5 or SHA-1).
* **Perfect Forward Secrecy (PFS):** Generates unique, temporary encryption keys for every individual session. Even if a long-term key or a single session key is compromised, past and future VPN sessions remain secure and cannot be decrypted.
* **TLS Control Channel Protection (`tls-crypt` & `tls-version-min`):** Encrypts and authenticates the TLS handshake itself using a pre-shared key (`tls-crypt`) while enforcing modern TLS versions (TLS 1.2+) to prevent downgrade attacks and unauthorized probing.
* **Software Updates & Default Settings:** Regularly patching the VPN gateway software to fix known vulnerabilities and replacing default credentials/configurations to prevent unauthorized access.
* **Dedicated Users (Least Privilege):** Running the VPN service under a dedicated, restricted user and group account to minimize the attack surface and limit damage if the service is compromised.

---

## 4. Hardening Routers, Switches & Firewalls

### Lab Questions
* **What is the default SSH port configured for OpenWrt in the attached VM?** `22`
* **Go through the General Settings option under the System tab in the attached VM. The administrator has left a special message in the Notes section. What is the flag value?** `THM{SYSTEM101}`
* **What is the default system log buffer size value for the OpenWrt router in the attached VM?** `64`
* **What is the start priority for the script `uhttpd`?** `50`

### Key Concepts
* **Initial Setup & Time Sync:** Configure a clear hostname, enable detailed logging, and synchronize the exact timezone and time (NTP) so logs can be accurately correlated during incident investigation.
* **Change Default Credentials:** Replace factory-default admin usernames and passwords immediately to prevent attackers from taking over the device using known credentials.
* **Enforce Secure Protocols:** Enable encrypted protocols (HTTPS, SSH, SSL/TLS) instead of cleartext alternatives (HTTP, Telnet), and use SSH public keys for authentication to block eavesdropping and Man-in-the-Middle attacks.
* **Disable Unnecessary Startup Scripts:** Turn off unused services and startup scripts (like unnecessary cron jobs) to reduce the attack surface and prevent attackers from maintaining persistence across reboots.
* **Secure Wi-Fi:** Enable strong wireless encryption (WPA2/WPA3), change default Wi-Fi passwords, and disable SSID broadcasting where appropriate to prevent unauthorized wireless access.

---

## 5. Hardening Routers, Switches & Firewalls — More Techniques

### Lab Questions
* **What is the name of the rule that accepts ICMP traffic from source zone WAN and destination zone as this device?** `Allow-Ping`
* **What is the name of the rule that forwards data coming from WAN port 9001 to LAN port 9002?** `THM_PORT`
* **What is the version number for the available `apk` package?** `2.12.2-1`

### Key Concepts

#### Traffic Control & Monitoring
* **Traffic Rules (Firewall/ACLs):** Create rules to accept or block specific traffic—for example, blocking all outbound traffic to an attacker's Command and Control (C2) IP address.
* **Traffic Monitoring:** Track real-time upload and download statistics to detect anomalies, such as unexpected outbound data spikes indicating data exfiltration.
* **Port Forwarding:** Route specific inbound traffic from the internet to an internal device or service while blocking everything else. Audit rules regularly so attackers cannot leave unauthorized backdoors open.
* **Scheduled Tasks (`cron`):** Monitor scheduled jobs regularly to ensure attackers have not added malicious scripts for persistence.
* **Firmware Updates:** Regularly update the router's firmware and installed packages to patch known vulnerabilities.

#### Enterprise Layer 2 & Network Hardening
* **Port Security:** Limit the number of allowed MAC addresses per switch port and block unauthorized devices from plugging into physical wall jacks.
* **Preventing ARP Spoofing:** Prevent Man-in-the-Middle attacks on the local network using static ARP entries, MAC filtering, or **Dynamic ARP Inspection (DAI)** on switches.
* **Preventing Rogue DHCP Servers:** Stop unauthorized DHCP servers from handing out malicious gateway/DNS settings by using static DHCP bindings, network mapping, and **DHCP Snooping** (blocking DHCP server responses on untrusted switch ports).
* **Enabling IPv6:** Leverage IPv6's built-in **IPsec** support to encrypt and authenticate traffic at the network layer, protecting against eavesdropping, tampering, and MitM attacks.

---

## 6. Important Tools for Network Monitoring

### Lab Questions
* **Are network monitoring tools capable of detecting bandwidth bottlenecks? (yea/nay)** `yea`

### Key Tools Summary

| Tool | Type | Usage Description |
| :--- | :--- | :--- |
| **Nagios** | Open-Source | Software for monitoring systems, networks, and infrastructure with real-time monitoring and alerting for services and applications. |
| **SolarWinds Network Performance Monitor** | Commercial | Comprehensive monitoring tool providing real-time visibility into network performance/availability, network mapping, automated discovery, and customizable dashboards. |
| **PRTG** | Commercial | All-in-one monitoring tool offering performance/availability tracking, real-time traffic analysis, custom dashboards, and customizable alerts. |
| **Zabbix** | Open-Source | Powerful monitoring tool offering real-time performance/availability visibility, customizable dashboards, network mapping, and alerting. |
