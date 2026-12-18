# Lab 7 Report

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
* **Findings:** Executed NetBIOS name lookup against `192.168.100.144` and observed active `METASPLOITABLE` (`<00>`, `<03>`, `<20>`) and `WORKGROUP` (`<00>`, `<1e>`) entries with MAC `00-00-00-00-00-00`.
* **Evidence:** ![Challenge 1 NetBIOS Enumeration](screenshots-challenge1.png)
* **Limitations / Analysis:** NetBIOS name visibility depends on whether NetBIOS services/broadcast responses are active and reachable on the target segment.

### Challenge 2: Fast Nmap Port Scan
* **Command:** `nmap -F 192.168.100.144`
* **Findings:** Fast scan identified **18 open ports** on `192.168.100.144` (including FTP `21`, SSH `22`, Telnet `23`, SMTP `25`, DNS `53`, HTTP `80`, SMB/NetBIOS `139`/`445`, MySQL `3306`, PostgreSQL `5432`, and VNC `5900`).
* **Evidence:** ![Challenge 2 Fast Nmap Scan](screenshots-challenge2.png)
* **Limitations / Analysis:** `-F` scans only the top common ports rather than all 65,535 TCP/UDP ports, and does not perform deep service/version detection (`-sV`) or OS fingerprinting (`-O`).

### Challenge 3: DNS Records Enumeration
* **Commands:** `nslookup youtube.com`, `dig ANY youtube.com`, and `dig MX youtube.com`
* **Findings:** `nslookup` resolved A/AAAA records for `youtube.com` via `192.168.100.254`; `dig ANY` failed with connection refused/no servers reached; `dig MX` returned `NOERROR` with `0 smtp.google.com.`.
* **Evidence:**
  * ![Challenge 3 DNS nslookup](screenshots-challenge3.png)
  * ![Challenge 3 DNS dig ANY](screenshots-challenge3-2.png)
  * ![Challenge 3 DNS dig MX](screenshots-challenge3-3.png)
* **Limitations / Analysis:** Public authoritative/recursive resolvers may omit, refuse, rate-limit, or vary responses for `ANY` queries depending on current DNS policy and caching.

### Challenge 4: SNMP Enumeration (`snmpwalk`)
* **Command:** `snmpwalk -v1 -c public 192.168.100.144`
* **Findings:** Query timed out with no SNMP response from `192.168.100.144` using SNMPv1 and community string `public`.
* **Evidence:** ![Challenge 4 SNMP Enumeration](screenshots-challenge4.png)
* **Limitations / Analysis:** A timeout indicates either no SNMP agent is listening/reachable on UDP port 161, packets are dropped/filtered, or a different SNMP version or community string is required.

### Challenge 5: TTL OS Fingerprinting
* **Command:** `ping -c 3 192.168.100.144`
* **Findings:** ICMP echo replies returned `ttl=64` with 0% packet loss, consistent with a Linux/Unix-like default initial TTL of 64 across a local hop.
* **Evidence:** ![Challenge 5 TTL OS Fingerprinting](screenshots-challenge5.png)
* **Limitations / Analysis:** TTL values can be modified by administrators or decremented across routed hops, making TTL a preliminary indicator rather than definitive OS identification.

### Challenge 6: Anonymous LDAP Query
* **Command:** `ldapsearch -x -H ldap://192.168.100.144 -b "dc=example,dc=com"`
* **Findings:** Returned `ldap_sasl_bind(SIMPLE): Can't contact LDAP server (-1)`, indicating no reachable LDAP service responded on the target.
* **Evidence:** ![Challenge 6 Anonymous LDAP Query](screenshots-challenge6.png)
* **Limitations / Analysis:** Because no LDAP server was reachable on the target, anonymous bind and directory tree enumeration could not be performed.

### Challenge 7: SMTP `VRFY` / `EXPN`
* **Command:** `nc 192.168.100.144 25` followed by `VRFY root` and `EXPN admin`
* **Findings:** Connected to SMTP port 25 and received banner `220 metasploitable.localdomain ESMTP Postfix (Ubuntu)`. `VRFY root` returned `252 2.0.0 root`, and `EXPN admin` returned `502 5.5.2 Error: command not recognized`.
* **Evidence:** ![Challenge 7 SMTP VRFY and EXPN](screenshots-challenge7.png)
* **Limitations / Analysis:** A `252` response to `VRFY` does not definitively confirm local mailbox existence the way a `250` response would, and `EXPN` is unsupported/unrecognized on this Postfix setup.

### Challenge 8: NTP Enumeration
* **Command:** `ntpq -p 192.168.100.144`
* **Findings:** Returned `***Socket error; probably ntpd is not running`, showing no active/reachable NTP control response from the target.
* **Evidence:** ![Challenge 8 NTP Enumeration](screenshots-challenge8.png)
* **Limitations / Analysis:** Without a responding NTP daemon on the target, peer tables (`remote`, `refid`, `st`, `when`, `poll`, `reach`) and clock offset/stratum data could not be retrieved.

### Challenge 9: FTP Banner Grabbing
* **Command:** `ftp 192.168.100.144` (initial connection banner)
* **Findings:** Server returned `220 (vsFTPd 2.3.4)` and reported `Remote system type is UNIX.`, exposing the FTP software and version.
* **Evidence:** ![Challenge 9 FTP Banner Grabbing](screenshots-challenge9.png)
* **Limitations / Analysis:** Banner strings reflect the daemon's configured greeting and can be altered or disabled in hardened configurations.

### Challenge 10: Anonymous FTP Login
* **Command:** `ftp 192.168.100.144` using username `anonymous` and `ls`
* **Findings:** Authentication as `anonymous` succeeded (`230 Login successful.`). Running `ls` entered extended passive mode (`229`) and completed (`150` / `226 Directory send OK.`) with an empty directory listing.
* **Evidence:** ![Challenge 10 Anonymous FTP Login](screenshots-challenge10.png)
* **Limitations / Analysis:** While anonymous access is permitted, no files or subdirectories were visible in the current listing to verify read/write permissions on specific content.
