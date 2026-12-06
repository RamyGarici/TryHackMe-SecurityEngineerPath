# Linux System Hardening

## Physical Security

**What command can you use to create a password for the GRUB bootloader?**
`grub2-mkpasswd-pbkdf2`

**What does PBKDF2 stand for?**
Password-Based Key Derivation Function 2

* **BIOS/UEFI Boot Password:** Prevents unauthorized users from booting the machine entirely, though it is impractical for servers since someone must be physically present to enter it.
* **GRUB Password:** Allows normal booting while preventing unauthorized users from modifying boot configurations or gaining root access via GRUB (configured by generating a password hash with `grub2-mkpasswd-pbkdf2`, though not applicable to cloud VMs).
* **Remaining Risk:** While a GRUB password protects against physical keyboard access, additional measures (like disk encryption) are still needed in case an attacker physically steals the disk drive.

---

## Filesystem Partitioning and Encryption

**What does LUKS stand for?**
Linux Unified Key Setup

**We cannot attach external storage to the VM, so we have created a `/home/tryhackme/secretvault.img` file instead. It is encrypted with the password `2N9EdZYNkszEE3Ad`. To access it, you need to open it using `cryptsetup` and then mount it to an empty directory, such as `myvault`. What is the flag in the secret vault?**
`THM{LUKS_not_LUX}`

**Commands used:**
```bash
sudo cryptsetup open /home/tryhackme/secretvault.img myvault
sudo mount /dev/mapper/myvault myvault
```

* **Disk Encryption & LUKS:** Encryption protects data if a drive is physically stolen. LUKS (Linux Unified Key Setup) is the standard disk encryption system on Linux.
* **LUKS Partition Layout:**
  * **LUKS phdr (Partition Header):** Stores metadata such as the UUID, cipher (e.g., `aes-xts-plain64`), cipher mode, key length, and master key checksum.
  * **KM (Key Material — KM1 to KM8):** Up to 8 key slots holding copies of the master key encrypted with each user's password (derived via PBKDF2 or Argon2id with a salt and multiple iterations).
  * **Bulk Data:** The actual user data encrypted with the master key.
* **CLI Setup Steps (`cryptsetup`):**
  1. Identify the partition (`lsblk`, `blkid`, or `fdisk -l`).
  2. Initialize LUKS encryption (wipes existing data): `cryptsetup -y -v luksFormat /dev/sdb1`
  3. Unlock/open the encrypted container: `cryptsetup luksOpen /dev/sdb1 EDCdrive`
  4. Format the mapped virtual device: `mkfs.ext4 /dev/mapper/EDCdrive`
  5. Mount and use the drive: `mount /dev/mapper/EDCdrive /media/secure-USB`
* **Inspecting LUKS Settings:** Use `cryptsetup luksDump /dev/sdb1` to view header details, active key slots, ciphers, and iteration counts.

---

## Firewall

**There is a firewall running on the Linux VM. It is allowing port 22 TCP as we can ssh into the machine. It is allowing another TCP port; what is it?**
`12526`

**What is the allowed UDP port?**
`14298`

* **Host-Based Firewalls:** Installed on a single system to control incoming and outgoing packets, preventing unauthorized access and stopping exploited services from exposing listening ports.
* **Filtering Mechanics:** Modern Linux firewalls are stateful (tracking ongoing connection states) and filter traffic based on IP addresses and TCP/UDP ports rather than specific processes (for process-level network control, tools like SELinux or AppArmor are required).
* **Netfilter & Front-Ends:**
  * **Netfilter:** The core packet-filtering framework built into the Linux kernel.
  * **iptables:** Legacy CLI front-end using default chains (`INPUT`, `OUTPUT`, `FORWARD`) to match and jump (`-j`) packets to targets (`ACCEPT`, `DROP`).
  * **nftables:** Modern, higher-performance successor to `iptables` that starts empty, requiring you to manually create tables (`nft add table`), chains (input/output hooks), and rules.
  * **UFW (Uncomplicated Firewall):** Simplified CLI front-end (e.g., `ufw allow 22/tcp`) designed to make firewall configuration easier and less error-prone.
* **Firewall Policies:** Two primary strategies exist—**Default Deny** (block everything and allow specific exceptions, which offers tighter security) or **Default Allow** (allow everything and block specific exceptions).

---

## Remote Access

**What flag is hidden in the `sshd_config` file?**
`THM{secure_SEA_shell}`

* **Encrypted Protocols (SSH vs. Telnet):** Avoid cleartext protocols like Telnet, where credentials can be read via packet sniffing. Always use encrypted protocols like SSH to protect traffic in transit.
* **Hardening OpenSSH (`/etc/ssh/sshd_config`):**
  * **Disable Direct Root Login:** Set `PermitRootLogin no` so attackers cannot brute-force the root account directly; admins must log in as a standard user first and escalate privileges locally (`sudo`).
  * **Enforce Public Key Authentication:** Replace passwords with cryptographic key pairs to eliminate brute-force risks:
    1. Generate a key pair on the client: `ssh-keygen -t rsa` (creates private key `id_rsa` and public key `id_rsa.pub`).
    2. Copy the public key to the server: `ssh-copy-id username@server` (adds it to `~/.ssh/authorized_keys`).
    3. Update `/etc/ssh/sshd_config` to set `PubkeyAuthentication yes` and `PasswordAuthentication no` (always test key login or ensure physical/console access before disabling passwords to avoid locking yourself out).

---

## Securing User Accounts

**One way to disable an account is to edit the `passwd` file and change the account’s shell. What is the suggested value to use for the shell?**
`/sbin/nologin`

**What is the name of the RedHat and Fedora systems sudoers group?**
`wheel`

**What is the name of the sudoers group on Debian and Ubuntu systems?**
`sudo`

**Other than `tryhackme` and `ubuntu`, what is the username that belongs to the sudoers group?**
`blacksmith`
```bash
cat /etc/group | grep "sudo"
```

* **Use `sudo` Instead of `root`:** Avoid daily work as `root` to prevent accidental system damage. Create a dedicated admin account and grant privileges via `sudo` (Super User Do):
  * **Debian/Ubuntu:** `usermod -aG sudo username`
  * **RedHat/Fedora:** `usermod -aG wheel username`
* **Disable Direct `root` Login:** Once an admin user is in `sudoers`, prevent direct interactive logins to `root` by changing its shell in `/etc/passwd` from `/bin/bash` to `/sbin/nologin`.
* **Enforce Strong Password Policies (`libpwquality`):** Configure password constraints in `/etc/security/pwquality.conf` (RedHat/Fedora) or `/etc/pam.d/common-password` (Debian/Ubuntu) using options like:
  * `minlen`: Minimum password length.
  * `minclass`: Minimum required character classes (uppercase, lowercase, digits, special characters).
  * `difok`: Minimum number of characters that must differ from the old password.
  * `badwords`: Space-separated list of disallowed words.
  * `retry=N`: Number of allowed prompts before returning an error.
* **Disable Unused & Service Accounts:** Change the shell to `/sbin/nologin` in `/etc/passwd` for inactive users and local service accounts (`www-data`, `nginx`, `mongo`, etc.) to block interactive shell logins if a service suffers a Remote Code Execution (RCE) exploit.

---

## Software and Services

**Besides FTPS, what is another secure replacement for TFTP and FTP?**
`SFTP`

* **Disable / Remove Unnecessary Services:** Minimize installed packages and disable unused background services (`systemctl disable --now <service>`) since every software component increases potential vulnerabilities.
* **Block Unneeded Network Ports:** Keep firewall rules aligned with active services by blocking unused ports (e.g., TCP `80` and `443` if no web server is needed), ensuring a disabled service cannot be reached even if an attacker restarts it.
* **Avoid Legacy Protocols:** Eliminate cleartext protocols and use encrypted alternatives instead:
  * **Telnet** $\rightarrow$ **SSH** (remote access)
  * **TFTP / FTP** $\rightarrow$ **SFTP** (file transfers)
* **Remove Identification Strings:** Hide service names, exact version numbers, and host OS details from connection banners so attackers cannot easily map your software to known vulnerabilities (CVEs).

---

## Update and Upgrade Policies

**What command would you use to update an older Red Hat system?**
`yum update`

**What command would you use to update a modern Fedora system?**
`dnf update`

**What two commands are required to update a Debian system? (Connect the two commands with `&&`.)**
`apt update && apt upgrade`

**What does `yum` stand for?**
Yellowdog Updater, Modified

**What does `dnf` stand for?**
Dandified YUM

**What flag is hidden in the `sources.list` file?**
`THM{not_Advanced_Persistent_Threat}`

* **Keep Systems Updated:** Regularly apply security patches and bug fixes to reduce known vulnerabilities:
  * **Debian / Ubuntu:** `apt update` (refresh package lists) followed by `apt upgrade` (install updates).
  * **RedHat / Fedora:** `dnf update` (RHEL 8+) or `yum update` (RHEL 7 and older).
* **Choose Long-Term Support Releases for Production:**
  * **Ubuntu LTS (Long Term Support):** Released every 2 years in April with even year numbers (e.g., `18.04`, `20.04`, `22.04`, `24.04`). Provides 5 years of free base security updates plus 5 additional years (10 years total) with Extended Security Maintenance (ESM / Ubuntu Pro). Once end-of-life (EOL) is reached, upgrade to a supported LTS or migrate data to a fresh LTS installation.
  * **Red Hat Enterprise Linux (RHEL):** Provides up to 12 years of support (5 years Full Support, 5 years Maintenance Support, 2 years Extended Life Phase).
* **Kernel Updates:** Security updates must include the Linux kernel (and a reboot to apply it), not just user-space apps. Unpatched kernels remain vulnerable to severe privilege escalation flaws such as Dirty COW (`CVE-2016-5195`), which grants attackers root access.
* **Automation & Security Monitoring:** Stay informed about newly disclosed vulnerabilities (CVEs) and enable automatic security updates (e.g., `unattended-upgrades`) on stability-focused production distributions.

---

## Audit and Log Configuration

**What command can you use to display the last 15 lines of `kern.log`?**
`tail -n 15 kern.log`

**What command can you use to display the lines containing the word `denied` in the file `secure`?**
`grep denied secure`

* **Log Directory & Permissions:** Most Linux system logs are stored in `/var/log`. Reading them requires `root` privileges or `sudo`.
* **Key Security Log Files:**
  * `/var/log/messages`: General system activity log.
  * `/var/log/auth.log`: Authentication attempts (`ssh`, `sudo`, logins) on Debian/Ubuntu.
  * `/var/log/secure`: Authentication attempts on RedHat/Fedora.
  * `/var/log/utmp`: Users currently logged into the system (read via `who` or `w`).
  * `/var/log/wtmp`: Historical log of all user logins and logouts (read via `last`).
  * `/var/log/kern.log`: Kernel messages and hardware/firewall events.
  * `/var/log/boot.log`: System startup and boot messages.
* **Essential Log Analysis Commands:**
  * `tail -n <N> <file>`: Displays the last `<N>` lines of a log file (e.g., `sudo tail -n 12 /var/log/boot.log`).
  * `grep <keyword> <file>`: Filters and displays only lines matching a specific keyword (e.g., `sudo grep FAILED /var/log/boot.log`).
