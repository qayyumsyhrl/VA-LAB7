# Chapter 5: Enumeration — Challenges 1–10 Report

* **Name:** MUHAMMAD QAYYUM BIN MOHD SYAHRIL
* **Student ID:** 52215226074
* **Class:** L01-B02

## Lab Environment
* **Hypervisor & Host:** Oracle VM VirtualBox running on a host with an AMD Ryzen 5 5600, NVIDIA RTX 4060, and 16 GB RAM
* **Virtual Machines:** Kali Linux (attacker) and Metasploitable 2 (victim)
* **Target IP Address:** `192.168.100.144`
* **Network Configuration:** Bridged adapter (`Realtek PCIe GbE Family Controller`)

---

## Section A: Challenges 1–10

### Challenge 1: NetBIOS Enumeration
* **Command:** `nmblookup -A 192.168.100.144`
* **Findings:** Executed NetBIOS name lookup against `192.168.100.144` to inspect NetBIOS name table responses from the target.
* **Evidence:** `![Challenge 1 NetBIOS Enumeration](screenshots/challenge-01-nmblookup.png)`
* **Limitations / Analysis:** NetBIOS name visibility depends on whether NetBIOS services/broadcast responses are active and reachable on the target segment.

### Challenge 2: Fast Nmap Port Scan
* **Command:** `nmap -F 192.168.100.144`
* **Findings:** Fast scan identified **18 open ports** on `192.168.100.144`.
* **Evidence:** `![Challenge 2 Fast Nmap Scan](screenshots/challenge-02-nmap-fast.png)`
* **Limitations / Analysis:** `-F` scans only the top common ports rather than all 65,535 TCP/UDP ports, and does not perform deep service/version detection (`-sV`) or OS fingerprinting (`-O`).

### Challenge 3: DNS Records Enumeration
* **Commands:** `nslookup`, `dig ANY`, and `dig MX` against `youtube.com`
* **Findings:** Queried DNS records for `youtube.com` using `nslookup` and `dig` (`ANY` and `MX` query types) to observe name resolution and mail exchange records.
* **Evidence:** `![Challenge 3 DNS Records Enumeration](screenshots/challenge-03-dns-records.png)`
* **Limitations / Analysis:** Public authoritative/recursive resolvers may omit, rate-limit, or vary responses for `ANY` queries depending on current DNS policy and caching.

### Challenge 4: SNMP Enumeration (`snmpwalk`)
* **Command:** `snmpwalk -v1 -c public 192.168.100.144`
* **Findings:** Query timed out with no SNMP response from `192.168.100.144` using SNMPv1 and community string `public`.
* **Evidence:** `![Challenge 4 SNMP Enumeration](screenshots/challenge-04-snmpwalk.png)`
* **Limitations / Analysis:** A timeout indicates either no SNMP agent is listening/reachable on UDP port 161, packets are dropped/filtered, or a different SNMP version or community string is required.

### Challenge 5: TTL OS Fingerprinting
* **Command:** `ping 192.168.100.144`
* **Findings:** ICMP echo replies returned `ttl=64`, consistent with a Linux/Unix-like default initial TTL of 64 across a local hop.
* **Evidence:** `![Challenge 5 TTL OS Fingerprinting](screenshots/challenge-05-ttl-ping.png)`
* **Limitations / Analysis:** TTL values can be modified by administrators or decremented across routed hops, making TTL a preliminary indicator rather than definitive OS identification.

### Challenge 6: Anonymous LDAP Query
* **Command:** `ldapsearch` against `192.168.100.144`
* **Findings:** Returned `ldap_sasl_bind(SIMPLE): Can't contact LDAP server (-1)`, indicating no reachable LDAP service responded on the target.
* **Evidence:** `![Challenge 6 Anonymous LDAP Query](screenshots/challenge-06-ldapsearch.png)`
* **Limitations / Analysis:** Because no LDAP server was reachable on the target, anonymous bind and directory tree enumeration could not be performed.

### Challenge 7: SMTP `VRFY` / `EXPN`
* **Command:** `nc 192.168.100.144 25` followed by `VRFY root` and `EXPN admin`
* **Findings:** Connected to SMTP port 25 and received banner `220 metasploitable.localdomain ESMTP Postfix (Ubuntu)`. `VRFY root` returned `252 2.0.0 root`, and `EXPN admin` returned `502 5.5.2 Error: command not recognized`.
* **Evidence:** `![Challenge 7 SMTP VRFY and EXPN](screenshots/challenge-07-smtp-vrfy-expn.png)`
* **Limitations / Analysis:** A `252` response to `VRFY` does not definitively confirm local mailbox existence the way a `250` response would, and `EXPN` is unsupported/unrecognized on this Postfix setup.

### Challenge 8: NTP Enumeration
* **Command:** `ntpq -p 192.168.100.144`
* **Findings:** Returned `***Socket error; probably ntpd is not running`, showing no active/reachable NTP control response from the target.
* **Evidence:** `![Challenge 8 NTP Enumeration](screenshots/challenge-08-ntpq.png)`
* **Limitations / Analysis:** Without a responding NTP daemon on the target, peer tables (`remote`, `refid`, `st`, `when`, `poll`, `reach`) and clock offset/stratum data could not be retrieved.

### Challenge 9: FTP Banner Grabbing
* **Command:** `ftp 192.168.100.144` (initial connection banner)
* **Findings:** Server returned `220 (vsFTPd 2.3.4)` and reported `Remote system type is UNIX.`, exposing the FTP software and version.
* **Evidence:** `![Challenge 9 FTP Banner Grabbing](screenshots/challenge-09-10-ftp-banner-anon.png)`
* **Limitations / Analysis:** Banner strings reflect the daemon's configured greeting and can be altered or disabled in hardened configurations.

### Challenge 10: Anonymous FTP Login
* **Command:** `ftp 192.168.100.144` using username `anonymous` and `ls`
* **Findings:** Authentication as `anonymous` succeeded (`230 Login successful.`). Running `ls` entered extended passive mode (`229`) and completed (`150` / `226 Directory send OK.`) with an empty directory listing.
* **Evidence:** `![Challenge 10 Anonymous FTP Login](screenshots/challenge-09-10-ftp-banner-anon.png)`
* **Limitations / Analysis:** While anonymous access is permitted, no files or subdirectories were visible in the current listing to verify read/write permissions on specific content.
