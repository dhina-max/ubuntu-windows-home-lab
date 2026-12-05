# Ubuntu & Windows Virtual Home Lab

A two-machine virtual network built on macOS (Apple Silicon) using UTM to practice Linux server administration, host-based firewall configuration, remote access, and network traffic analysis.

## Lab Architecture

* **Physical Host:** MacBook Pro (macOS / Apple Silicon) running UTM
* **Server VM:** Ubuntu 26.04.1 LTS (ARM64) — `192.168.128.2`
* **Client VM:** Windows 11 (ARM64) — `192.168.128.3`
* **Virtual Network:** Isolated Host-Only network (`192.168.128.0/24`)

## Skills & Configuration Implemented

### 1. Linux Server Administration
* Installed and configured **OpenSSH Server** (`openssh-server`) for remote CLI administration.
* Deployed **Nginx** (`nginx`) to serve a local HTTP web page on port 80.
* Enabled SSH password authentication via `/etc/ssh/sshd_config.d/60-lab-password.conf`.

### 2. Network Security & Firewall (`UFW`)
Configured Ubuntu's Uncomplicated Firewall (`ufw`) to permit only essential lab services:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx HTTP'
sudo ufw enable
```

### 3. Security Monitoring & Packet Analysis (Wireshark)
Captured live traffic between the Windows 11 client (`192.168.128.3`) and Ubuntu server (`192.168.128.2`) using Wireshark and Npcap:

* **HTTP (Port 80 — Unencrypted):** Inspecting the HTTP stream reveals the full HTML response in clear text.

![Unencrypted HTTP Stream](http-plaintext.png)

* **SSH (Port 22 — Encrypted):** Inspecting the TCP stream shows that all credentials and commands are encrypted after the initial handshake.

![Encrypted SSH Stream](ssh-encrypted.png)

### 4. Network & Port Scanning (Nmap)
Ran Nmap from the Windows 11 client (`192.168.128.3`) against the Ubuntu server (`192.168.128.2`) to validate firewall enforcement and fingerprint exposed services:

```cmd
nmap -Pn -n -sV -p 22,80 192.168.128.2
```

* **Firewall Validation:** Out of the top 1,000 TCP ports scanned, `ufw` silently dropped 998 ports (`filtered`), exposing only `22/tcp (ssh)` and `80/tcp (http)`.
* **Service Enumeration (`-sV`):** Verified how version detection reveals the underlying OpenSSH and Nginx banners, demonstrating the importance of patch management and minimizing service banner exposure.

![Nmap Port and Service Scan](nmap-scan.png)


## Troubleshooting & Lessons Learned

* **APT Repository Clock Drift:** Resolved `Release file is not valid yet` errors after VM suspension by syncing system date and time before running package updates.
* **Subnet Isolation Across Network Modes:** Diagnosed `Destination host unreachable` errors caused by guest isolation and mismatched DHCP leases (`192.168.64.x` vs. `192.168.128.x`), resolving both by migrating both VMs to a unified Host-Only network.
* **Offline File Transfers:** Used Python's built-in HTTP server (`python3 -m http.server`) on the macOS host to transfer installers exceeding Windows WebDAV's 50 MB shared folder limit.
