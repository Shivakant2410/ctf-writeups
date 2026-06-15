# Reconnaissance Checklist

> A comprehensive checklist for both passive and active reconnaissance. Use this as a systematic guide to ensure nothing is missed during the information gathering phase.

---

## Passive Reconnaissance

### OSINT (Open Source Intelligence)

- [ ] **Search engine reconnaissance**
  ```bash
  # Google dorking — find exposed files and pages
  site:target.com filetype:pdf
  site:target.com filetype:docx
  site:target.com filetype:xlsx
  site:target.com filetype:conf
  site:target.com filetype:bak
  site:target.com inurl:admin
  site:target.com inurl:login
  site:target.com inurl:dashboard
  site:target.com intitle:"index of"
  site:target.com intitle:"dashboard"
  site:target.com "password" | "passwd" | "pwd"
  site:target.com "error" | "warning" | "sql"
  site:target.com inurl:"wp-admin" inurl:"wp-login"
  ```

- [ ] **Social media and people search**
  ```bash
  # LinkedIn — identify employees, roles, technology stack
  # Twitter — company announcements, developer posts
  # GitHub — search for company code, leaked credentials
  # Use theHarvester for automated collection
  theHarvester -d target.com -b google,bing,linkedin,twitter -l 500
  ```

- [ ] **GitHub/GitLab code search**
  ```bash
  # Search for leaked credentials
  "target.com" password
  "target.com" api_key
  "target.com" secret
  "target.com" database_password
  "target.com" DB_PASSWORD
  # Check trufflehog for finding secrets in git history
  trufflehog https://github.com/target/repo
  ```

- [ ] **Wayback Machine — historical snapshots**
  ```
  # Check https://web.archive.org/web/*/target.com/*
  # Look for old pages, removed content, exposed admin panels
  # Use waybackurls tool:
  waybackurls target.com | sort -u
  ```

### DNS Enumeration

- [ ] **Basic DNS lookups**
  ```bash
  # A, AAAA, MX, NS, TXT, SOA records
  dig target.com ANY @8.8.8.8
  dig target.com A +short
  dig target.com AAAA +short
  dig target.com MX +short
  dig target.com NS +short
  dig target.com TXT +short
  dig target.com SOA +short
  host -t A target.com
  host -t MX target.com
  ```

- [ ] **Zone transfer attempt**
  ```bash
  # Try zone transfer against each nameserver (often misconfigured)
  for ns in $(dig target.com NS +short); do
    dig axfr target.com @$ns
  done
  ```

- [ ] **Subdomain enumeration**
  ```bash
  # Amass — passive + active subdomain enumeration
  amass enum -passive -d target.com -o amass_subdomains.txt

  # Subfinder — fast passive subdomain enumeration
  subfinder -d target.com -o subfinder_subdomains.txt

  # DNSrecon — brute force subdomains
  dnsrecon -d target.com -t brt -D /usr/share/wordlists/dnsrecon/namelist.txt

  # Combine and deduplicate results
  cat amass_subdomains.txt subfinder_subdomains.txt | sort -u > all_subdomains.txt
  ```

- [ ] **Certificate Transparency logs**
  ```bash
  # Query crt.sh for subdomains
  curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sort -u > crt_subdomains.txt
  ```

- [ ] **DNS resolution of discovered subdomains**
  ```bash
  # Resolve all discovered subdomains to IPs
  cat all_subdomains.txt | httpx -silent -status-code -title -tech-detect -o resolved_subdomains.txt
  ```

### WHOIS

- [ ] **WHOIS lookup**
  ```bash
  whois target.com
  whois <IP_address>

  # Look for:
  # - Registrant information (name, email, organization)
  # - Name servers
  # - Registration and expiration dates
  # - Related domains (same registrant)
  ```

### Shodan / Censys

- [ ] **Shodan reconnaissance**
  ```bash
  # Search by domain
  shodan search "hostname:target.com"

  # Search by IP
  shodan host <IP>

  # Search for specific services
  shodan search "hostname:target.com port:3389"   # RDP
  shodan search "hostname:target.com port:22"      # SSH
  shodan search "hostname:target.com port:3306"    # MySQL
  shodan search "hostname:target.com \"vulnerable\""

  # Useful Shodan filters:
  # country:, city:, org:, os:, port:, product:, vuln:
  ```

- [ ] **Censys reconnaissance**
  ```
  # https://search.censys.io/
  # Search: services.tls.certificates.parsed.names: target.com
  # Search: services.http.response.html_title: "target"
  ```

---

## Active Reconnaissance

### Port Scanning

- [ ] **Initial scan — Top ports with service detection**
  ```bash
  # Fast initial scan — identifies common services quickly
  nmap -sC -sV -oA scans/initial <target>

  # -sC: default scripts
  # -sV: version detection
  # -oA: output all formats (normal, XML, grepable)
  ```

- [ ] **Full port scan — All 65535 ports**
  ```bash
  # Never skip this. Services hide on non-standard ports.
  nmap -p- -sV --min-rate 1000 -oA scans/full_ports <target>

  # Or with masscan for speed on large networks
  masscan -p1-65535 --rate=1000 <target/CIDR> -oG scans/masscan_out
  ```

- [ ] **UDP scan — Common UDP ports**
  ```bash
  # UDP scanning is slow, focus on top ports
  nmap -sU --top-ports 50 -sV -oA scans/udp <target>

  # Specific UDP services to check:
  # 53 (DNS), 67/68 (DHCP), 123 (NTP), 161 (SNMP),
  # 500 (IKE), 514 (Syslog), 1900 (UPnP)
  ```

- [ ] **Targeted scan based on discovered ports**
  ```bash
  # Deep scan on specific ports with all scripts
  nmap -p <port1,port2,port3> -sC -sV --script=vuln -oA scans/targeted <target>

  # SMB vulnerability scan
  nmap -p 445 --script=smb-vuln* <target>

  # HTTP enumeration
  nmap -p 80,443,8080 --script=http-enum,http-headers,http-methods,http-title <target>
  ```

### Service Enumeration

- [ ] **FTP (Port 21)**
  ```bash
  # Check anonymous login
  ftp <target>
  # Username: anonymous, Password: anonymous@

  # Enumerate with nmap scripts
  nmap -p 21 --script=ftp-anon,ftp-syst,ftp-vsftpd-backdoor <target>

  # Check for write access
  ftp> put test.txt
  ```

- [ ] **SSH (Port 22)**
  ```bash
  # Banner grab
  nc <target> 22

  # Check for user enumeration (CVE-2018-15473)
  ssh-audit <target>

  # Version-specific exploits
  searchsploit openssh <version>
  ```

- [ ] **SMB (Ports 139, 445)**
  ```bash
  # Null session check and share enumeration
  smbclient -L //target -N
  smbclient //target/share -N

  # Comprehensive enumeration
  enum4linux -a <target>

  # SMB vulnerability check
  nmap -p 445 --script=smb-vuln* <target>

  # CrackMapExec
  crackmapexec smb <target> --shares
  crackmapexec smb <target> --users
  crackmapexec smb <target> --pass-pol
  ```

- [ ] **SNMP (Port 161)**
  ```bash
  # Community string brute force
  onesixtyone -c /usr/share/wordlists/snmp.txt <target>

  # Walk MIB tree with discovered community string
  snmpwalk -v2c -c public <target>
  snmpwalk -v2c -c public <target> 1.3.6.1.4.1.77.1.2.25   # Users
  snmpwalk -v2c -c public <target> 1.3.6.1.4.1.77.1.2.3.1.1  # Services
  snmpwalk -v2c -c public <target> 1.3.6.1.2.1.25.4.2.1.2    # Processes
  ```

- [ ] **NFS (Port 2049)**
  ```bash
  # List mountable shares
  showmount -e <target>

  # Mount and explore
  mkdir /mnt/nfs
  mount -t nfs <target>:/share /mnt/nfs
  ls -la /mnt/nfs
  ```

- [ ] **SMTP (Port 25)**
  ```bash
  # User enumeration via VRFY
  smtp-user-enum -M VRFY -U /usr/share/wordlists/names.txt -t <target>

  # Manual enumeration
  nc <target> 25
  VRFY root
  VRFY admin
  EXPN users
  ```

- [ ] **Database Services**
  ```bash
  # MySQL (3306)
  mysql -h <target> -u root -p
  nmap -p 3306 --script=mysql-info,mysql-vuln-cve2012-2122 <target>

  # MSSQL (1433)
  nmap -p 1433 --script=ms-sql-info,ms-sql-empty-password <target>
  impacket-mssqlclient <user>:<pass>@<target>

  # PostgreSQL (5432)
  psql -h <target> -U postgres
  nmap -p 5432 --script=postgresql-info <target>
  ```

---

## Web Reconnaissance

### Technology Detection

- [ ] **Identify web technologies**
  ```bash
  # WhatWeb — technology fingerprinting
  whatweb http://target
  whatweb -a 3 http://target  # Aggressive

  # Wappalyzer — browser extension for live detection

  # BuiltWith — https://builtwith.com/
  ```

- [ ] **Check HTTP headers**
  ```bash
  curl -I http://target
  # Look for:
  # - Server: Apache/2.4.49 (version-specific exploits)
  # - X-Powered-By: PHP/7.4.3
  # - X-AspNet-Version: 4.0.30319
  # - X-Frame-Options: (missing = clickjacking possible)
  # - X-Content-Type-Options: (missing = MIME sniffing)
  # - Content-Security-Policy: (missing = XSS easier)
  ```

- [ ] **SSL/TLS analysis**
  ```bash
  # Check for weak ciphers, expired certs, Heartbleed
  nmap --script=ssl-enum-ciphers -p 443 <target>
  sslscan <target>
  testssl.sh <target>
  ```

### Directory and File Brute Forcing

- [ ] **Directory enumeration**
  ```bash
  # Gobuster — fast directory brute forcing
  gobuster dir -u http://target \
    -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt \
    -x php,txt,html,bak,old,zip,tar.gz \
    -t 50 \
    -o gobuster_results.txt

  # ffuf — flexible and fast fuzzer
  ffuf -u http://target/FUZZ \
    -w /usr/share/wordlists/dirb/common.txt \
    -e .php,.txt,.html,.bak,.old \
    -o ffuf_results.json

  # Recursive directory brute forcing (go deeper)
  gobuster dir -u http://target/uploads/ \
    -w /usr/share/wordlists/dirb/common.txt \
    -x php,txt,jpg,png
  ```

- [ ] **File extension fuzzing**
  ```bash
  ffuf -u http://target/indexFUZZ \
    -w /usr/share/seclists/Discovery/Web-Content/web-extensions.txt
  ```

- [ ] **API endpoint discovery**
  ```bash
  ffuf -u http://target/api/FUZZ \
    -w /usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt

  ffuf -u http://target/api/v1/FUZZ \
    -w /usr/share/seclists/Discovery/Web-Content/api/api-seen-in-wild.txt
  ```

### Virtual Host / Subdomain Discovery

- [ ] **VHOST brute forcing**
  ```bash
  # Discover virtual hosts on the same IP
  ffuf -u http://target \
    -H "Host: FUZZ.target" \
    -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
    -fc 301  # Filter 301 responses (or whatever the default response is)
  ```

- [ ] **Subdomain takeover check**
  ```bash
  # After discovering subdomains, check for dangling CNAME records
  subjack -w subdomains.txt -t 50 -v -o takeover_results.txt
  ```

### WAF Detection

- [ ] **Identify Web Application Firewall**
  ```bash
  # wafw00f — WAF detection
  wafw00f http://target

  # Manual detection — look for:
  # - Unusual response headers (e.g., "X-Sucuri-ID")
  # - Cookie names (e.g., "CloudFlare")
  # - 403 responses to malicious-looking requests
  # - Connection resets on specific payloads
  ```

- [ ] **WAF bypass strategies**
  ```bash
  # If WAF is detected, try:
  # 1. Case variation: SeLeCt instead of SELECT
  # 2. URL encoding: %53%45%4C%45%43%54
  # 3. Double encoding: %2553%2545%254C%2545%2543%2554
  # 4. Comments: SEL/**/ECT
  # 5. HTTP parameter pollution: id=1&id=SELECT
  # 6. Chunked transfer encoding
  # 7. Null bytes: %00SELECT
  ```

### robots.txt and sitemap.xml

- [ ] **Check robots.txt**
  ```bash
  curl http://target/robots.txt
  # Look for Disallow: entries — they reveal hidden paths
  # Common findings: /admin, /backup, /api, /test, /phpmyadmin
  ```

- [ ] **Check sitemap.xml**
  ```bash
  curl http://target/sitemap.xml
  # May reveal hidden pages and the full site structure
  ```

- [ ] **Check common information-leaking files**
  ```bash
  curl http://target/.git/HEAD           # Git repository exposure
  curl http://target/.env                 # Environment variables (Laravel)
  curl http://target/.htaccess           # Apache configuration
  curl http://target/WEB-INF/web.xml     # Java web app config
  curl http://target/crossdomain.xml     # Flash cross-domain policy
  curl http://target/clientaccesspolicy.xml  # Silverlight policy
  curl http://target/.DS_Store           # macOS directory listing
  curl http://target/wp-config.php.bak   # WordPress backup config
  curl http://target/config.php.bak      # PHP backup config
  curl http://target/backup.sql          # Database backup
  curl http://target/debug               # Debug endpoints
  curl http://target/server-status       # Apache server status
  curl http://target/server-info         # Apache server info
  ```

---

## Reconnaissance Documentation

After completing reconnaissance, document:

- [ ] All discovered IP addresses and hostnames
- [ ] All open ports and running services (with versions)
- [ ] All discovered subdomains and virtual hosts
- [ ] All discovered directories and files
- [ ] All identified technologies and frameworks
- [ ] All potential attack surfaces identified
- [ ] All credentials or sensitive information found passively

**Tip:** Organize findings by service/port. This makes the enumeration phase much more efficient.
