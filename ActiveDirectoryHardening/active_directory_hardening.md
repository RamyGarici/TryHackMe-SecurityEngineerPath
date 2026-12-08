# Active Directory Hardening

## 1. Understanding General Active Directory Concepts

* **What is the root domain in the attached AD machine?**
  `tryhackme.loc`

### Key Concepts
* **Domain:** The core logical unit and main container that stores all objects (users, computers, groups) sharing the same database and security policies (e.g., `company.local`).
* **Domain Controller (DC):** The brain of the domain; a server that manages authentication (verifying identities) and authorization (granting access to resources).
* **Containers & Leaf Objects:** Inside a domain, Containers (like Organizational Units) hold other objects to keep things organized, while Leaf objects are endpoints that cannot contain anything else (a specific user account, computer, or printer).
* **Tree:** A hierarchy of one or more domains sharing a contiguous DNS namespace (e.g., parent domain `company.local` and child domain `france.company.local`).
* **Forest:** The highest-level boundary, grouping one or more trees that do not share the same DNS name (e.g., `company.local` and `subsidiary.com`) under a single Global Catalog and schema.
* **Trusts:** Secure communication bridges between two domains (or forests) allowing users from one domain to access resources in another. They can be One-way or Two-way, and Transitive (if A trusts B and B trusts C, A automatically trusts C) or Non-transitive.

> *(Note: Most companies only use a single domain, meaning 1 Forest = 1 Tree = 1 Domain, with no manual trusts needed).*

---

## 2. Securing Authentication Methods

* **What is the default minimum password length (number of characters) in the attached VM?**
  `7`

### Hardening Controls
* **Disable LM Hash:** Prevents Windows from storing legacy, weak LAN Manager password hashes (easily cracked in seconds) when passwords are under 15 characters, keeping only the stronger NT hash.
* **SMB Signing:** Digitally signs every SMB packet using a unique session key and sequence number. This ensures file integrity in transit and prevents Man-in-the-Middle (MiTM) replay and SMB Relay attacks.
* **LDAP Signing:** Forces the Domain Controller to only accept cryptographically signed LDAP queries, blocking unsigned traffic and LDAP Relay / injection attacks.
* **Password Rotation:** Protects against credential reuse and breaches using three main approaches:
  * Scheduled PowerShell scripts (automated, but requires manual maintenance).
  * Multi-Factor Authentication (MFA) for human users (reduces the need for frequent password resets).
  * Group Managed Service Accounts (gMSA) for services (automatically generates and rotates complex passwords every 30 days).
* **Password Policies (GPO):** Defends against brute-force and password spraying by enforcing password history (blocking reuse of the last 10–15 passwords), minimum length (10–14+ characters), and complexity rules (uppercase, lowercase, digits, symbols, and no username).

---

## 3. Implementing Least Privilege Model

* **Computers and Printers must be added to Tier 0 - yea/nay?**
  `nay`
* **Suppose a vendor arrives at your facility for a 2-week duration task. Being a System Administrator, you should create a high privilege account for him - yea/nay?**
  `nay`

### Access Control & Tiering
* **Account Separation:** Split accounts by purpose to limit exposure:
  * **User Accounts:** Standard daily accounts for regular employees with minimal permissions.
  * **Privileged Accounts:** Dedicated accounts used strictly for administrative tasks (never for emails or web browsing).
  * **Shared Accounts:** Temporary, bare-minimum accounts for visitors (strongly discouraged due to lack of accountability).
* **Role-Based Access Control (RBAC):** Grant permissions strictly based on job roles and specific resource levels (e.g., letting IT support reset user passwords without giving them full Domain Admin rights).
* **Tiered Access Model (TAM):** Enforces strict security boundaries via GPOs so higher-tier credentials never log onto lower-tier, higher-risk machines (preventing credential theft like LSASS dumping):
  * **Tier 0:** Core identity assets (Domain Controllers, Domain Admins).
  * **Tier 1:** Enterprise servers and applications (databases, web/file servers).
  * **Tier 2:** End-user workstations and devices (HR, sales, printers).
* **Account Auditing:** Regularly review Active Directory through three types of audits:
  * **Usage Audits:** Monitor account activity and disable/remove dormant accounts.
  * **Privilege Audits:** Verify that accounts still adhere to the principle of least privilege (no privilege creep).
  * **Change Audits:** Track unauthorized modifications to permissions, group memberships, or passwords.

---

## 4. Microsoft Security Compliance Toolkit

* **Find and open BaselineLocalInstall script in PowerShell editor - Can you find the flag?**
  `THM{00001}`
* **Find and open MergePolicyRule script (Policy Analyzer) in PowerShell editor - Can you find the flag?**
  `{THM00191}`

### Toolkit Overview
A free, official Microsoft toolkit that lets administrators download, analyze, and deploy pre-configured security settings (GPOs) to harden Windows systems and Active Directory without manual configuration from scratch.

* **Security Baselines:** Ready-to-use Group Policy Object (GPO) backups tailored to specific environments (e.g., Windows Server, Windows 11). Once downloaded and extracted, you run the included PowerShell scripts to import and apply Microsoft's recommended security settings (such as disabling LM hashes and enabling SMB signing).
* **Policy Analyzer:** A built-in GUI tool (`PolicyAnalyzer.exe`) used to compare your current local or domain GPOs against official Security Baselines (or against each other) to quickly identify security gaps, inconsistencies, conflicts, and redundant settings.
* **Security Precaution:** Always download baselines exclusively from the official Microsoft website, as applying them requires running administrative PowerShell scripts on critical domain infrastructure.
* **Baseline vs. Manual Hardening:** While baselines automatically configure most technical settings (like SMB signing and LM hash restrictions), administrators still need to tailor organization-specific controls manually—such as custom password policies, strict LDAP signing (if compatible with legacy apps), gMSA accounts, RBAC, and the Tiered Access Model.

---

## 5. Protecting Against Known Attacks

* **Does Kerberoasting utilize an offline-attack scheme for cracking encrypted passwords - yea/nay?**
  `yea`
* **As per the generated report, how many users have the same password as aaron.booth?**
  `186`

### Attacks & Defenses
* **Kerberoasting:** Any valid domain user can legitimately request a Kerberos Ticket Granting Service (TGS) ticket for a service (e.g., SQL Server). Because this ticket is encrypted with the service account's password, an attacker can extract it and crack it offline to recover the service account's plaintext password and steal its privileges.
  * *Defense:* Use gMSAs (120-character random passwords rotated every 30 days) or enforce 25+ character passwords on service accounts.
* **Golden Ticket:** If an attacker compromises a Domain Admin and steals the password hash of the `krbtgt` account (which signs all Kerberos tickets), they can forge custom admin tickets offline and maintain persistent access for years.
  * *Defense:* Reset the `krbtgt` account password twice in a row (with a replication interval in between) to invalidate all forged tickets.
* **Weak & Compromised Passwords:** Attackers use password spraying and brute-force tools to exploit weak or reused credentials.
  * *Defense:* Enforce strong password policies (length, complexity, history) and run regular password audits to detect weak or shared passwords.
* **Brute-Forcing RDP:** Automated bots constantly scan the internet for exposed Remote Desktop Protocol (port 3389) to brute-force credentials, escalate privileges, and establish persistence.
  * *Defense:* Never expose RDP directly to the public internet—require a VPN or RD Gateway with MFA, and monitor for failed login spikes.
* **Publicly Accessible Network Shares:** Misconfigured file shares left open to `Everyone` or `Authenticated Users` expose sensitive files, backups, or hardcoded credentials, enabling lateral movement.
  * *Defense:* Audit network shares (e.g., using PowerShell cmdlets like `Get-SmbShare` and `Get-SmbOpenFile`) and restrict read/write permissions strictly to authorized groups.
