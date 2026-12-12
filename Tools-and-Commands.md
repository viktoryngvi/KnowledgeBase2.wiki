
| Command | What does it do | Useful flags or Extra Information |
| --- | --- | --- |
| `qemu-img convert -f vmdk -O qcow2 disk.vmdk disk.qcow2` | Converts VMDK disk image to qcow2 format for hypervisor compatibility | `-f vmdk` input format: VMDK<br>`-O qcow2` output format: qcow2<br>Use when migrating between hypervisors |
| `sudo -l` | Lists commands user is allowed to execute with sudo | Shows privilege escalation potential<br>`(ALL : ALL) ALL` can run anything as anyone with password<br>`(Root) NOPASSWD` can run specific commands without password |
| `sudo find . -exec /bin/sh \; -quit` | Executes shell via find command with sudo privileges | Dangerous if find has NOPASSWD; allows root shell access<br>Demonstrates command chaining vulnerabilities |
| `sudo vi` / `sudo vim` | Launches vi/vim editor with sudo privileges | Within editor can run `:!command` to execute commands as root<br>Too much privilege; use `visudo` instead for restricted editing |
| `visudo` | Safely edits sudoers configuration file | Only grants root access to sudoers file editing<br>All text editing done in userspace<br>Validates syntax to prevent breaking sudo |
| `chmod 755 filename` | Sets file permissions: rwxr-xr-x (owner all, group/other read+execute) | First digit: owner<br>Second digit: group<br>Third digit: other<br>4=read, 2=write, 1=execute |
| `chmod u+s /usr/bin/passwd` | Sets SUID bit on passwd binary | Allows users to run passwd as root to change password<br>High security risk if binary has vulnerabilities |
| `ls -la` | Lists files with detailed permissions and ownership | Shows all columns including permissions, owner, size, date |
| `ps` / `ps aux` | Lists running processes | Vulnerable to rootkit filtering<br>`aux` shows all processes with detailed info |
| `ssh -i keyfile user@host` | Connects to remote host with specified private key | `-i keyfile` specifies private key location<br>Preferred over password authentication<br>Requires public key on remote host |
| `ssh-keygen -t ed25519` | Generates new Ed25519 SSH key pair | Preferred over RSA for security and performance<br>Creates private key (keep secret) and public key (.pub) |
| `hash` / `hashsum` / `md5sum filename` | Calculates hash/checksum of file | Used in File Integrity Monitoring (FIM)<br>Detect unauthorized file modifications<br>`md5sum` for MD5; use SHA-256 or SHA-512 for security |
| `auditctl -l` | Lists current audit rules | Shows kernel-level file/system call monitoring<br>Part of audit framework |
| `ausearch -k filename` | Searches audit logs for access to specific file | Tracks who accessed/modified file and when<br>Useful for forensics |
| `grep -r "pattern" /var/log/` | Recursively searches log files for pattern | Useful for identifying failed logins, errors, security events<br>Can pipe to `wc -l` to count occurrences |
| `tail -f /var/log/auth.log` | Follows (streams) authentication log in real-time | `-f` flag follows file continuously<br>Useful for monitoring login attempts during security testing |
| `journalctl -n 50 -p err` | Shows last 50 error-level systemd journal entries | `-n NUM` shows last NUM entries<br>`-p LEVEL` filters by priority level |
| `whoami` | Displays current user | Useful to verify privilege level |
| `id` | Shows user ID, group ID, and groups user belongs to | Useful to verify group memberships and effective UID |
| `su - username` | Switches to different user (requires password) | `-` loads full login environment<br>Use `sudo -u username` for single command |
| `sudo -u username command` | Executes single command as different user | Does not require user password if sudoers allows<br>Safer than full `su` |
| `umask 0077` | Sets default file permissions for new files | 0077 means owner: rwx, group: none, other: none<br>Applied to all subsequently created files |
| `getfacl filename` | Displays Access Control List for file | Shows granular permissions for specific users/groups |
| `setfacl -m u:username:rwx filename` | Adds/modifies ACL entry for specific user | Grants specific permissions to named user beyond basic permissions |
| `iptables -L` | Lists current firewall rules | `-L` for list; `-A` to append; `-D` to delete<br>Use `ufw` for simpler interface on Ubuntu |
| `netstat -tuln` / `ss -tuln` | Shows listening ports and established connections | `-t` TCP; `-u` UDP; `-l` listening; `-n` numeric<br>`ss` is newer replacement for netstat |
| `nmap -sV hostname` | Network scanning tool that identifies services and versions | `-sV` service version detection<br>Useful for reconnaissance; may trigger IDS/alarms |
| `whois domain.com` | Retrieves domain registration information | Shows registrant, nameservers, registration date<br>OSINT reconnaissance tool |
| `dig domain.com` / `nslookup domain.com` | Queries DNS for domain resolution | Shows DNS records (A, MX, TXT, NS)<br>Useful for identifying mail servers and infrastructure |
| `crt.sh` search | Certificate Transparency log search (web-based) | Finds all certificates issued for domain<br>Reveals subdomains, staging, internal hosts without detection |
| `curl -I https://example.com` | Fetches HTTP headers from website | `-I` shows headers only; reveals server type, technologies<br>Useful for fingerprinting web stack |
| `wget -r -l 1 https://example.com` | Recursively downloads website for analysis | `-r` recursive; `-l DEPTH` crawl depth<br>OSINT to analyze site structure |
| `exiftool filename.jpg` | Extracts metadata from files | Shows camera model, GPS coordinates, timestamps<br>OSINT reconnaissance tool |
| `strings binary` | Extracts readable text strings from binary files | Useful for identifying hardcoded credentials, URLs, function names |
| `objdump -d binary` / `readelf -a binary` | Disassembles or analyzes binary files | Shows assembly code, symbols, sections<br>Useful for reverse engineering |
| `gdb program` | GNU Debugger for analyzing program behavior and exploits | Set breakpoints; step through code; examine memory<br>Useful for understanding vulnerabilities |
| `strace command` | Traces system calls made by a program | Shows files accessed, processes spawned, network connections<br>Useful for understanding program behavior and detecting trojans |
| `ltrace command` | Traces library calls made by a program | Shows calls to libc and other libraries<br>Useful for behavioral analysis |
| `arp -a` | Shows ARP cache (IP to MAC mappings) | Displays local network device mappings<br>Can reveal ARP poisoning attempts |
| `arp-scan 192.168.1.0/24` | Scans network for active devices | Useful for network reconnaissance<br>May trigger IDS/alarms |
| `dnsmasq` | Lightweight DNS and DHCP server | Used for DNS hijacking attacks in MITM scenarios |
| `aircrack-ng` | WiFi security auditing tool | Captures handshakes, cracks WEP/WPA passwords<br>Requires wireless adapter in monitor mode |
| `airmon-ng start wlan0` | Puts wireless adapter into monitor mode | Allows packet capture on WiFi<br>May disconnect from network |
| `tcpdump -i eth0` | Captures network packets on interface | Requires root; useful for seeing unencrypted traffic<br>Large output; pipe to tcpflow for per-connection files |
| `Wireshark` | GUI network packet analyzer | Visual interface for tcpdump; filters and dissection<br>Useful for detailed network analysis |
| `gpg --gen-key` | Generates GPG encryption key pair | For encrypting/signing files and email<br>Requires passphrase protection |
| `gpg -e -r recipient@email.com file.txt` | Encrypts file with recipient's public key | Creates file.txt.gpg<br>Only recipient with private key can decrypt |
| `gpg -d file.txt.gpg` | Decrypts encrypted file | Requires private key and passphrase<br>Outputs decrypted content |
| `dd if=/dev/sda of=disk.img` | Creates bit-for-bit disk image | Used for forensics and backup<br>Dangerous command; carefully verify source/destination |
| `dd if=disk.img of=/dev/sdb bs=4M` | Writes disk image to device | Restores entire disk from image<br>Requires root; use `conv=fsync` to ensure writes complete |
| `testdisk` / `photorec` | Data recovery tools | Recovers deleted partitions/files<br>Useful for forensics analysis |
| `chkrootkit` | Scans for rootkit presence | Checks for known rootkit signatures<br>May generate false positives/negatives |
| `rkhunter --check` | Rootkit Hunter; scans for rootkit indicators | Alternative to chkrootkit<br>Checks for suspicious files, permissions, processes |
| `tripwire` | File integrity monitoring tool | Detects unauthorized file modifications<br>Requires careful setup and baseline |
| `aide --init` | Advanced Intrusion Detection Environment initialization | Creates baseline of file hashes<br>`aide --check` verifies against baseline |
| `fail2ban-client status` | Shows fail2ban (brute-force protection) status | Monitors failed login attempts<br>Automatically bans IPs after threshold |
| `ufw enable` / `ufw default deny incoming` | UFW firewall configuration | Simpler iptables interface<br>`default deny` implements fail-safe defaults |
| `iptables -A INPUT -p tcp --dport 22 -j DROP` | Drops all SSH connections | Example of firewall rule<br>Use with caution; can lock yourself out |
| `semanage fcontext` | SELinux file context management | Used to enforce mandatory access control<br>Beyond basic POSIX permissions |
| `getenforce` / `setenforce Enforcing` | Shows/sets SELinux enforcement mode | Enforcing: blocks policy violations<br>Permissive: logs but doesn't block |
| `vault` / `pass` | Password managers for secure credential storage | Encrypt credentials instead of plaintext<br>Useful for OPSEC and secure development |
| `tor-browser` / `tails` | Tor browser and Tails OS for anonymity | Tor: anonymous web browsing<br>Tails: live OS designed for privacy/OPSEC |
| `OpenVPN` configuration | Establishes VPN tunnel connection | Encrypts all traffic; masks IP address<br>Trust VPN provider for security |
| `wappalyzer` / `Shodan` | Technology fingerprinting tools | Identify web stack, versions, exposed services<br>OSINT reconnaissance for attack surface mapping |
| `searchsploit CVE-2023-XXXXX` | Searches Exploit Database for known CVEs | Returns available exploits<br>Useful for vulnerability assessment |
| `cron jobs` / `at` | Task scheduling and automation | Scheduled execution of commands/scripts<br>Useful for persistent backdoors if compromised |
| `script` / `script -f /tmp/session.log` | Records terminal session | `-f` flushes output immediately<br>Useful for auditing/documentation |



### Running a container example:
```bash
# Run an interactive container with a custom name
podman run -it --name demo-app \
  # Mount host folder into container
  --volume ./data:/app/data:Z \
  # Attach to custom network and assign a static internal IP
  --network my-net --ip 10.89.0.42 \
  # Forward host port 8080 to container port 80
  --publish 8080:80 \
  # Run as UID/GID 1001
  --user 1001:1001 \
  # Enforce cgroup resource limits
  --memory 256m --cpus 0.5 \
  # Base container image and shell command to execute
  docker.io/library/alpine:latest sh
```