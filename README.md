# SecChecklist — Ethical Hacking Checklists

[![License: Authorized Use Only](https://img.shields.io/badge/Scope-Authorized%20Testing%20Only-ee7d80?style=for-the-badge)](#authorization--legal)
[![Domains](https://img.shields.io/badge/Domains-10-7fb2e5?style=for-the-badge)](#domains-checklist)
[![Standards](https://img.shields.io/badge/Standards-OWASP%20%7C%20PTES%20%7C%20NIST%20%7C%20CIS%20%7C%20MITRE-6cc79a?style=for-the-badge)](#domains-checklist)
[![Format](https://img.shields.io/badge/Interactive-HTML%20Playbook-e0a95a?style=for-the-badge)](#interactive-html-usage)

> **Comprehensive interactive checklists for penetration testing and security assessments**, covering Pre-Engagement, OSINT, Network Devices, Web Apps, APIs, Active Directory, Linux, Cloud, Containers & Kubernetes, Mobile, Wireless & RF, IoT & Hardware, Social Engineering, and Reporting.

---

## Quick Navigation

- [Interactive HTML Usage](#interactive-html-usage)
- [Domains Checklist](#domains-checklist)
  - [1. Pre-Engagement & Legal](#1-pre-engagement--legal)
  - [2. OSINT & Reconnaissance](#2-osint--reconnaissance)
  - [3. Network Penetration Testing](#3-network-penetration-testing)
  - [4. Web Application Testing](#4-web-application-testing)
  - [5. API Security Testing](#5-api-security-testing)
  - [6. Active Directory & Windows](#6-active-directory--windows)
  - [7. Linux & Host PrivEsc](#7-linux--host-privesc)
  - [8. Cloud Security (AWS/Azure/GCP)](#8-cloud-security-awsazuregcp)
  - [9. Containers & Kubernetes](#9-containers--kubernetes)
  - [10. Mobile App Security (Android/iOS)](#10-mobile-app-security-androidios)
  - [11. Wireless & RF Security](#11-wireless--rf-security)
  - [12. IoT, Hardware & Embedded](#12-iot-hardware--embedded)
  - [13. Social Engineering & Physical](#13-social-engineering--physical)
  - [14. Post-Exploitation & Reporting](#14-post-exploitation--reporting)
- [Authorization & Legal](#authorization--legal)

---

## Interactive HTML Usage

This repository includes `ethical-hacking-checklists.html` — a single-file offline playbook with:

- **Engagement tracking:** Target/engagement name, tester profile, overall & per-priority progress bars.
- **Filtering & search:** Search across checks, tools, OWASP/ATT&CK refs, ports, and notes (`/` shortcut), plus status/priority filters.
- **Findings workflow:** Flag checks with severity ratings, add field notes, and export **Markdown reports**, **JSON backups**, or **Print/PDF**.
- **Keyboard navigation:** `J` / `K` move, `X` done, `N` N/A, `E` expand details, `F` flag finding.

### Run Locally
1. Download `ethical-hacking-checklists.html` from the repository.
2. Open it directly in any modern browser (Chrome, Brave, Firefox, Edge).
3. Progress is auto-saved locally in `localStorage` (`secchecklist_state_v1`).

---

## Domains Checklist

### 1. Pre-Engagement & Legal
> Standard: **PTES / NIST 800-115** — Written authorization, rules of engagement, scope boundaries, emergency contacts, and safe testing logistics before any packet is sent.

- [ ] **Confirm signed Rules of Engagement (RoE) and Letter of Authorization** `CRITICAL` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify legal permission naming exact entities, IP ranges, domains, cloud accounts, and testing windows before initiating active scans.
  - **Tools:** `Legal review`, `RoE doc`
  - **Command:**
    ```bash
    # Verify written scope sheet signatures & dates before starting
    ```
  </details>

- [ ] **Document explicit in-scope and out-of-scope assets** `CRITICAL` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Record allowed CIDRs, FQDNs, APIs, mobile app package IDs, and explicitly excluded third-party SaaS or safety-critical hosts.
  - **Tools:** `Scope tracker`
  - **Command:**
    ```bash
    # Maintain allowlist.txt & denylist.txt for all automated tools
    ```
  </details>

- [ ] **Define allowed vs. prohibited testing techniques** `HIGH` · `NIST 800-115`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Clarify whether DoS/stress testing, social engineering, physical entry, persistence, or destructive payloads are permitted or barred.
  - **Tools:** `RoE matrix`
  - **Command:**
    ```bash
    # Never run DoS, wiper, or unapproved exploit modules
    ```
  </details>

- [ ] **Confirm testing window, time zone, and blackout dates** `MEDIUM` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Align active scanning hours with peak business traffic avoidance and customer maintenance windows.
  - **Tools:** `Shared calendar`
  - **Command:**
    ```bash
    # Record window in UTC + client local timezone
    ```
  </details>

- [ ] **Establish emergency & escalation contacts (24/7)** `CRITICAL` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Record primary/backup client contacts, SOC phone/email, and exact trigger conditions for immediate stop-testing alerts.
  - **Tools:** `Contact sheet`
  - **Command:**
    ```bash
    # Test encrypted communication channel prior to kickoff
    ```
  </details>

- [ ] **Set up source IP allowlisting and testing VPN** `HIGH` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure testing traffic originates from known, dedicated egress IPs documented with the client blue team or SOC.
  - **Tools:** `VPN / Jump box`
  - **Command:**
    ```bash
    curl -s [https://ifconfig.me](https://ifconfig.me)  # Confirm documented egress IP
    ```
  </details>

- [ ] **Prepare encrypted evidence storage & data retention policy** `HIGH` · `ISO 27001`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Use full-disk encryption and agree on retention/destruction timelines for screenshots, captures, and PII.
  - **Tools:** `LUKS`, `VeraCrypt`, `BitLocker`
  - **Command:**
    ```bash
    # Agree on encrypted delivery portal (avoid unencrypted email)
    ```
  </details>

- [ ] **Provision test accounts across all required privilege roles** `MEDIUM` · `WSTG-INFO`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Request at least two accounts per role (e.g., admin, manager, standard user, unauthenticated) for authorization matrix testing.
  - **Tools:** `Password manager`
  - **Command:**
    ```bash
    # Store issued credentials in encrypted vault; track account IDs
    ```
  </details>

- [ ] **Verify blue-team deconfliction & incident response posture** `MEDIUM` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Determine if the assessment is announced (white/gray box) or unannounced (red team) and who handles true-positive alerts.
  - **Tools:** `Kickoff notes`
  - **Command:**
    ```bash
    # Log timestamps (UTC) for every high-impact test action
    ```
  </details>

- [ ] **Back up tooling, wordlists, and note templates offline** `LOW` · `Ops`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure isolated testing VM snapshots, logging enabled for all terminal sessions, and clean report templates ready.
  - **Tools:** `tmux`, `script`, `VM snapshot`
  - **Command:**
    ```bash
    script -a ~/engagement-session.log  # Log terminal audit trail
    ```
  </details>

---

### 2. OSINT & Reconnaissance
> Standard: **PTES / OWASP WSTG-INFO** — Passive intelligence gathering and controlled active discovery to map the external attack surface, tech stack, and exposed metadata.

- [ ] **Query WHOIS, registrar, ASN, and BGP IP ranges** `MEDIUM` · `WSTG-INFO-01`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Identify organization-owned IP blocks, autonomous system numbers, registrars, and related subsidiaries within scope.
  - **Tools:** `whois`, `bgp.he.net`, `amass`
  - **Command:**
    ```bash
    whois example.com && dig +short NS example.com
    ```
  </details>

- [ ] **Inspect Certificate Transparency (CT) logs for subdomains** `HIGH` · `WSTG-INFO-04`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Discover staging, dev, internal-named, and forgotten hostnames issued TLS certificates.
  - **Tools:** `crt.sh`, `subfinder`
  - **Command:**
    ```bash
    subfinder -d example.com -silent | sort -u
    ```
  </details>

- [ ] **Enumerate DNS records (A, AAAA, MX, TXT, CNAME, SRV, NS)** `HIGH` · `WSTG-INFO-04`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Find mail gateways, SaaS verifications, SPF/DMARC configs, cloud CNAMEs (for dangling subdomain checks), and SRV endpoints.
  - **Tools:** `dig`, `dnsx`
  - **Command:**
    ```bash
    dig example.com ANY +noall +answer; dig _dmarc.example.com TXT
    ```
  </details>

- [ ] **Check for dangling DNS / subdomain takeover candidates** `HIGH` · `WSTG-CONF-10`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Identify CNAME records pointing to unclaimed cloud buckets, PaaS apps, CDNs, or third-party SaaS.
  - **Tools:** `dnsx`, `nuclei (templates)`
  - **Command:**
    ```bash
    subfinder -d example.com -silent | dnsx -cname -resp
    ```
  </details>

- [ ] **Review public search engine dorks & archive history** `MEDIUM` · `WSTG-INFO-01`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Search indexed directories, exposed PDFs, login portals, old endpoints, and Wayback URLs for forgotten assets.
  - **Tools:** `Google/Bing dorks`, `gau`, `waybackurls`
  - **Command:**
    ```bash
    echo example.com | waybackurls | sort -u | head -n 50
    ```
  </details>

- [ ] **Check public code repositories for leaked secrets/configs** `CRITICAL` · `MITRE T1593`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Audit official org repos, gists, and commit history for API keys, tokens, internal URLs, or hardcoded credentials.
  - **Tools:** `gitleaks`, `trufflehog`
  - **Command:**
    ```bash
    gitleaks detect --source ./org-repo --no-banner
    ```
  </details>

- [ ] **Extract metadata from publicly accessible documents** `LOW` · `MITRE T1593`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Inspect PDF, DOCX, and XLSX files for usernames, internal software versions, paths, and printer/host names.
  - **Tools:** `exiftool`
  - **Command:**
    ```bash
    exiftool sample-public-report.pdf
    ```
  </details>

- [ ] **Map cloud storage names, SaaS tenants & M&A domains** `MEDIUM` · `WSTG-INFO-01`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Identify public object storage buckets, third-party vendor portals, status pages, and acquired brand domains.
  - **Tools:** `Amass`, `public OSINT`
  - **Command:**
    ```bash
    # Verify ownership strictly before adding to active scope
    ```
  </details>

- [ ] **Probe live HTTP/HTTPS hosts and capture page titles/status** `HIGH` · `WSTG-INFO-04`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Filter discovered hostnames for active web services, redirects, status codes, and virtual host mappings.
  - **Tools:** `httpx`
  - **Command:**
    ```bash
    cat subs.txt | httpx -status-code -title -tech-detect -silent
    ```
  </details>

- [ ] **Fingerprint web servers, frameworks, CDNs, and WAFs** `MEDIUM` · `WSTG-INFO-02`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Identify frameworks, reverse proxies, CMS versions, and WAF presence to tailor manual testing accurately.
  - **Tools:** `wafw00f`, `httpx`, `whatweb`
  - **Command:**
    ```bash
    wafw00f [https://example.com](https://example.com)
    ```
  </details>

- [ ] **Analyze robots.txt, sitemap.xml, security.txt, and well-known paths** `LOW` · `WSTG-INFO-03`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Review disallowed paths, security contact files, OpenID configs, and assetlinks manifests.
  - **Tools:** `curl`
  - **Command:**
    ```bash
    curl -sI [https://example.com/robots.txt](https://example.com/robots.txt) [https://example.com/.well-known/security.txt](https://example.com/.well-known/security.txt)
    ```
  </details>

- [ ] **Check breach-exposure posture for corporate domain (passive)** `MEDIUM` · `MITRE T1589`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Assess whether employee email formats and historical third-party breaches expose credential-stuffing risk.
  - **Tools:** `HaveIBeenPwned (Enterprise)`
  - **Command:**
    ```bash
    # Never download or use leaked credentials against live systems
    ```
  </details>

---

### 3. Network Penetration Testing
> Standard: **PTES / NIST 800-115** — Internal and external infrastructure assessment covering host discovery, port/service enumeration, segmentation, and protocol hardening.

- [ ] **Perform live host discovery across all in-scope subnets** `HIGH` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Identify active IPv4 and IPv6 hosts using ICMP, ARP (internal), and targeted TCP/UDP probes without overwhelming brittle OT devices.
  - **Tools:** `nmap`
  - **Command:**
    ```bash
    nmap -sn -iL scope.txt -oA host_discovery
    ```
  </details>

- [ ] **Run full TCP port scan (1–65535) on in-scope hosts** `CRITICAL` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Never stop at top-1000 ports; management panels, databases, and debug agents frequently sit on non-standard ports.
  - **Tools:** `nmap`, `rustscan`, `masscan`
  - **Command:**
    ```bash
    nmap -p- --min-rate 1000 -T4 -iL live.txt -oA tcp_full
    ```
  </details>

- [ ] **Scan top UDP services (DNS, SNMP, NTP, TFTP, IKE, Syslog)** `HIGH` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** UDP services frequently expose unauthenticated info leaks or amplification/misconfiguration risks.
  - **Tools:** `nmap`
  - **Command:**
    ```bash
    nmap -sU --top-ports 100 -sV -iL live.txt -oA udp_top100
    ```
  </details>

- [ ] **Perform service version detection and banner grabbing** `HIGH` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm exact software versions and patch levels on every open port rather than relying solely on port numbers.
  - **Tools:** `nmap`
  - **Command:**
    ```bash
    nmap -sV -sC -p <open_ports> <target> -oA svc_enum
    ```
  </details>

- [ ] **Audit SMB (139/445) signing, null sessions, shares & SMBv1** `CRITICAL` · `CIS / PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check if SMB signing is disabled (enabling relay attacks), anonymous shares expose secrets, or deprecated SMBv1 is active.
  - **Tools:** `nmap`, `crackmapexec/netexec`, `smbclient`
  - **Command:**
    ```bash
    nmap -p445 --script smb2-security-mode,smb-protocols <target>
    ```
  </details>

- [ ] **Check SNMP (161/udp) community strings and SNMPv3 auth** `HIGH` · `CIS`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify default strings (public/private) are disabled and SNMPv3 uses authPriv rather than unencrypted modes.
  - **Tools:** `snmpwalk`, `onesixtyone`
  - **Command:**
    ```bash
    nmap -sU -p161 --script snmp-info <target>
    ```
  </details>

- [ ] **Test DNS (53) zone transfers, recursion & split-horizon leaks** `MEDIUM` · `WSTG-INFO`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify AXFR is restricted to authorized secondaries and external resolvers disallow open recursion.
  - **Tools:** `dig`
  - **Command:**
    ```bash
    dig axfr @ns1.example.com example.com
    ```
  </details>

- [ ] **Inspect SSH (22), RDP (3389), VNC (5900) & WinRM (5985/5986)** `HIGH` · `CIS`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check weak ciphers, password auth exposure, NLA enforcement on RDP, unencrypted WinRM HTTP, and internet exposure.
  - **Tools:** `ssh-audit`, `nmap`
  - **Command:**
    ```bash
    nmap -p22,3389,5900,5985,5986 --script ssh2-enum-algos,rdp-ntlm-info <target>
    ```
  </details>

- [ ] **Audit SMTP (25/465/587) open relay, VRFY/EXPN & TLS** `MEDIUM` · `CIS`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure relays reject unauthorized external routing, disable user enumeration commands, and enforce STARTTLS.
  - **Tools:** `nmap`, `swaks`
  - **Command:**
    ```bash
    nmap -p25,587 --script smtp-commands,smtp-open-relay <target>
    ```
  </details>

- [ ] **Inspect NFS (2049), rsync (873), FTP (21) & database ports** `CRITICAL` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check anonymous FTP, world-readable NFS exports, unauthenticated Redis/MongoDB/Elasticsearch/Postgres exposure.
  - **Tools:** `showmount`, `nmap`
  - **Command:**
    ```bash
    showmount -e <target> && nmap -p21,873,6379,27017,9200 -sV <target>
    ```
  </details>

- [ ] **Audit TLS/SSL configurations, expiry & deprecated protocols** `HIGH` · `WSTG-CRYP-01`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm TLS 1.0/1.1, SSLv3, weak CBC/RC4 ciphers, self-signed certs, and expired certificates are remediated.
  - **Tools:** `testssl.sh`, `sslscan`
  - **Command:**
    ```bash
    testssl.sh --warnings batch https://<target>:443
    ```
  </details>

- [ ] **Check VLAN isolation, guest-to-corp & OT/IT segmentation** `CRITICAL` · `NIST / PCI-DSS`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify untrusted networks (guest Wi-Fi, DMZ, CDE boundaries) cannot route to internal management or domain networks.
  - **Tools:** `nmap`, `traceroute`
  - **Command:**
    ```bash
    traceroute -n <internal_target>
    ```
  </details>

- [ ] **Assess link-local name resolution (LLMNR, NBT-NS, mDNS) posture** `HIGH` · `MITRE T1557`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check if internal endpoints broadcast fallback queries susceptible to poisoning/relay attacks when DNS fails.
  - **Tools:** `Wireshark / passive capture`
  - **Command:**
    ```bash
    # Observe passively in Wireshark: udp.port == 5355 || udp.port == 137
    ```
  </details>

- [ ] **Review firewall egress filtering rules (outbound ports)** `MEDIUM` · `CIS`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify compromised workstations cannot freely initiate outbound traffic over arbitrary high ports, DNS, or SMB (445).
  - **Tools:** `egress check`
  - **Command:**
    ```bash
    # Confirm only required egress destinations/protocols are permitted
    ```
  </details>

- [ ] **Audit network gear management interfaces (SNMP, Telnet, HTTP)** `CRITICAL` · `CIS`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure switches, routers, firewalls, and IPMI/iLO/iDRAC interfaces are isolated on dedicated management VLANs with strong auth.
  - **Tools:** `nmap`, `browser`
  - **Command:**
    ```bash
    # Verify zero Telnet/HTTP admin panels exposed on user VLANs
    ```
  </details>

- [ ] **Manually validate automated scanner findings (remove false positives)** `HIGH` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm exploitability and exact impact of every CVE flagged by scanners; record versions, banners, and safe PoC evidence.
  - **Tools:** `Nuclei`, `OpenVAS`, `Nessus`
  - **Command:**
    ```bash
    nuclei -l live.txt -severity critical,high -rl 30
    ```
  </details>

---

### 4. Web Application Testing
> Standard: **OWASP WSTG v4.2 / ASVS** — Full-stack web security checklist covering auth, access control, injection, logic, and client-side checks.

- [ ] **Spider endpoints, JS bundles, source maps & hidden routes** `HIGH` · `WSTG-INFO-05`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Inspect loaded JavaScript for API routes, debug flags, client-side secrets, admin routes, and leaked `.map` files.
  - **Tools:** `Burp Suite`, `katana`, `ffuf`
  - **Command:**
    ```bash
    katana -u [https://target.tld](https://target.tld) -jc -d 3 -silent
    ```
  </details>

- [ ] **Check security headers (CSP, HSTS, X-Frame-Options, Referrer, Permissions)** `MEDIUM` · `WSTG-CONF-07`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify restrictive Content-Security-Policy, HSTS with preload/includeSubDomains, nosniff, and anti-clickjacking headers.
  - **Tools:** `curl`, `Burp`
  - **Command:**
    ```bash
    curl -sIL [https://target.tld](https://target.tld) | grep -iE "strict|content-security|x-frame|x-content|referrer|permissions"
    ```
  </details>

- [ ] **Check exposed backup files, .git/.env, debug consoles & directory listing** `CRITICAL` · `WSTG-CONF-04`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Test for exposed `.git/HEAD`, `.env`, `phpinfo`, Swagger UI, Actuator endpoints, and verbose error stack traces.
  - **Tools:** `ffuf`, `dirsearch`
  - **Command:**
    ```bash
    ffuf -u [https://target.tld/FUZZ](https://target.tld/FUZZ) -w common.txt -mc 200,301,302,403
    ```
  </details>

- [ ] **Verify HTTP methods (PUT/DELETE/TRACE) & HSTS/HTTPS redirection** `MEDIUM` · `WSTG-CONF-06`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm HTTP redirects strictly to HTTPS and unsafe/unused HTTP verbs are rejected by the server.
  - **Tools:** `curl`
  - **Command:**
    ```bash
    curl -i -X OPTIONS [https://target.tld/](https://target.tld/)
    ```
  </details>

- [ ] **Test authentication controls: lockout, rate limits & username enumeration** `HIGH` · `WSTG-ATHN-03`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Compare response messages, status codes, and timing on valid vs. invalid users across login, signup, and password reset.
  - **Tools:** `Burp Intruder / Turbo`
  - **Command:**
    ```bash
    # Compare exact body length & response time for valid vs. invalid user
    ```
  </details>

- [ ] **Evaluate password policy, MFA enforcement & MFA bypass paths** `CRITICAL` · `WSTG-ATHN-01`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check breached password blocking, MFA replay/rate limits, backup codes, direct step-skipping, and "remember me" tokens.
  - **Tools:** `Burp Suite`
  - **Command:**
    ```bash
    # Attempt direct navigation to post-login endpoint after step 1 only
    ```
  </details>

- [ ] **Audit password reset & email verification workflows** `CRITICAL` · `WSTG-ATHN-09`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check token entropy, expiration, single-use invalidation, Host header injection, and cross-account token substitution.
  - **Tools:** `Burp Repeater`
  - **Command:**
    ```bash
    # Verify old reset link fails after reuse or password change
    ```
  </details>

- [ ] **Check session cookie flags (Secure, HttpOnly, SameSite) & rotation** `HIGH` · `WSTG-SESS-02`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm session IDs are regenerated upon login/privilege change, invalidated server-side on logout, and have adequate idle timeouts.
  - **Tools:** `DevTools`, `Burp`
  - **Command:**
    ```bash
    # Log out, then replay previous session cookie against authenticated endpoint
    ```
  </details>

- [ ] **Test horizontal privilege escalation (IDOR) across all object IDs** `CRITICAL` · `WSTG-ATHZ-04`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Swap numeric IDs, UUIDs, filenames, or email references between User A and User B on read, update, and delete actions.
  - **Tools:** `Burp Autorize`
  - **Command:**
    ```bash
    # Always verify both GET reads and PUT/PATCH/DELETE mutations
    ```
  </details>

- [ ] **Test vertical privilege escalation & forced browsing to admin routes** `CRITICAL` · `WSTG-ATHZ-02`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Attempt to access admin endpoints, role-change parameters, and staff exports using low-privilege and unauthenticated sessions.
  - **Tools:** `Burp Autorize`
  - **Command:**
    ```bash
    # Test every privileged endpoint with standard user & anonymous tokens
    ```
  </details>

- [ ] **Verify multi-tenant isolation & server-side authorization checks** `CRITICAL` · `WSTG-ATHZ-02`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure tenant identifiers in headers, cookies, subdomains, or JSON bodies cannot cross tenant data boundaries.
  - **Tools:** `Burp Repeater`
  - **Command:**
    ```bash
    # Swap X-Tenant-ID / org_id between isolated test tenants
    ```
  </details>

- [ ] **Test for SQL / NoSQL / LDAP injection across all inputs** `CRITICAL` · `WSTG-INPV-05`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Inspect query params, JSON bodies, headers, sort/filter columns, and search fields using parameterized verification probes.
  - **Tools:** `Burp`, `sqlmap (safe)`
  - **Command:**
    ```bash
    # Confirm parameterized queries / ORM binding on every dynamic filter
    ```
  </details>

- [ ] **Test reflected, stored, and DOM-based Cross-Site Scripting (XSS)** `HIGH` · `WSTG-INPV-01`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify context-aware output encoding across HTML body, attributes, JS strings, URLs, Markdown renderers, and DOM sinks.
  - **Tools:** `Burp`, `DevTools`
  - **Command:**
    ```bash
    # Test benign probe strings and inspect exact encoding in DOM/source
    ```
  </details>

- [ ] **Check Server-Side Request Forgery (SSRF) on webhooks/fetchers/PDFs** `CRITICAL` · `WSTG-INPV-19`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Inspect URL importers, avatars, link previews, XML parsers, and export generators for internal IP / cloud metadata reachability.
  - **Tools:** `Burp Collaborator / interactsh`
  - **Command:**
    ```bash
    # Verify outbound allowlists and IMDSv2 enforcement on cloud hosts
    ```
  </details>

- [ ] **Test OS command injection, SSTI, and XML External Entity (XXE)** `CRITICAL` · `WSTG-INPV-12`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Audit file converters, template previews, email templates, XML/SVG/DOCX uploads, and diagnostic forms for unsafe evaluation.
  - **Tools:** `Burp Repeater`
  - **Command:**
    ```bash
    # Verify XML parsers disable DTDs and external entity resolution
    ```
  </details>

- [ ] **Test path traversal / LFI on file download, view & locale params** `CRITICAL` · `WSTG-ATHZ-01`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Inspect parameters referencing filenames, templates, reports, or languages for directory traversal escaping the intended root.
  - **Tools:** `Burp Repeater`
  - **Command:**
    ```bash
    # Confirm canonical path resolution & strict basename allowlists
    ```
  </details>

- [ ] **Review file upload validation (type, size, storage, execution)** `HIGH` · `WSTG-BUSL-08`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify magic-byte checking, random server filenames, non-executable storage (object storage), SVG XSS handling, and size limits.
  - **Tools:** `Burp Suite`
  - **Command:**
    ```bash
    # Ensure uploaded HTML/SVG cannot execute scripts on main app origin
    ```
  </details>

- [ ] **Test business logic: price/qty tampering, workflow bypass & race conditions** `HIGH` · `WSTG-BUSL-01`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Test negative quantities, skipped checkout/approval steps, coupon stacking, and concurrent requests for double-spend/TOCTOU.
  - **Tools:** `Burp Turbo Intruder`
  - **Command:**
    ```bash
    # Send parallel single-packet requests on coupon/balance endpoints
    ```
  </details>

- [ ] **Check CSRF protection & CORS Access-Control-Allow-Origin rules** `HIGH` · `WSTG-SESS-05`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify state-changing requests enforce CSRF tokens/SameSite and CORS never reflects arbitrary origins with Credentials: true.
  - **Tools:** `curl`, `Burp`
  - **Command:**
    ```bash
    curl -si -H "Origin: [https://evil.example](https://evil.example)" [https://target.tld/api/me](https://target.tld/api/me) | grep -i access-control
    ```
  </details>

- [ ] **Check sensitive data in URLs, localStorage, caches & HTTP responses** `MEDIUM` · `WSTG-CRYP-03`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm tokens/PII do not leak in query strings, Referer headers, browser caches (`Cache-Control: no-store`), or error payloads.
  - **Tools:** `DevTools`, `Burp`
  - **Command:**
    ```bash
    # Inspect Application > LocalStorage/SessionStorage and Cache-Control headers
    ```
  </details>

---

### 5. API Security Testing
> Standard: **OWASP API Top 10 (2023)** — Dedicated checklist for REST, GraphQL, gRPC, and WebSocket APIs mapped to OWASP API Security Top 10 (2023).

- [ ] **Collect OpenAPI/Swagger, WSDL, GraphQL schemas & Postman specs** `HIGH` · `API9:2023`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Locate machine-readable documentation across `/swagger.json`, `/openapi.yaml`, `/api-docs`, and client source bundles.
  - **Tools:** `kiterunner`, `ffuf`
  - **Command:**
    ```bash
    ffuf -u [https://api.target.tld/FUZZ](https://api.target.tld/FUZZ) -w api-docs-wordlist.txt
    ```
  </details>

- [ ] **Check deprecated, beta, and shadow API versions (v1 vs v2 vs v3)** `HIGH` · `API9:2023`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify older API versions do not remain active with weaker authentication, missing rate limits, or bypassed validation.
  - **Tools:** `Burp`, `diff tools`
  - **Command:**
    ```bash
    # Replay v3 restricted requests against /v1/ and /v2/ paths
    ```
  </details>

- [ ] **Test Broken Object Level Authorization (BOLA) on every endpoint** `CRITICAL` · `API1:2023`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify every path/query/body object identifier validates ownership and tenant scope server-side across all HTTP verbs.
  - **Tools:** `Burp Autorize`
  - **Command:**
    ```bash
    # Test nested routes e.g. /orgs/{A}/invoices/{B}
    ```
  </details>

- [ ] **Test Broken Function Level Authorization (BFLA)** `CRITICAL` · `API5:2023`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm administrative verbs (DELETE, PUT, PATCH) and staff routes reject regular user tokens regardless of HTTP method override.
  - **Tools:** `Burp Repeater`
  - **Command:**
    ```bash
    # Check X-HTTP-Method-Override and /admin/* vs /users/* symmetry
    ```
  </details>

- [ ] **Test Broken Object Property Level Authorization / Mass Assignment** `HIGH` · `API3:2023`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check responses for excessive data exposure (emails, hashes, internal flags) and test injecting `role`, `isAdmin`, `price`, `verified`.
  - **Tools:** `Burp Repeater`
  - **Command:**
    ```bash
    # Add unexpected privileged fields to PATCH/POST JSON payloads
    ```
  </details>

- [ ] **Audit JWT signing, alg confusion, expiry, claims & key storage** `CRITICAL` · `API2:2023`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check for `alg: none`, weak HMAC secrets, RS256→HS256 confusion, `kid`/`jku` header injection, missing `exp`/`aud`/`iss` checks.
  - **Tools:** `jwt_tool`, `Burp JWT Editor`
  - **Command:**
    ```bash
    python3 jwt_tool.py <token>  # Inspect header, claims & algorithm
    ```
  </details>

- [ ] **Review OAuth2 / OIDC flows (redirect_uri, state, PKCE, scopes)** `CRITICAL` · `API2:2023`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify exact `redirect_uri` matching, mandatory `state` CSRF defense, PKCE for public clients, and minimal scope enforcement.
  - **Tools:** `Burp Suite`
  - **Command:**
    ```bash
    # Verify authorization codes expire quickly and are single-use
    ```
  </details>

- [ ] **Test rate limiting, pagination caps & resource exhaustion** `HIGH` · `API4:2023`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check missing quotas on auth, OTP, search, export, and GraphQL queries; test oversized `limit=100000` and batch arrays.
  - **Tools:** `Burp`, `ffuf`
  - **Command:**
    ```bash
    # Test whether X-Forwarded-For / header rotation bypasses rate limiter
    ```
  </details>

- [ ] **Review Server-Side Request Forgery & unsafe third-party API trust** `HIGH` · `API7 / API10`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check webhook URL validation, OAuth callback URLs, and whether external API responses are sanitized before DB/HTML/SQL use.
  - **Tools:** `interactsh`, `Burp`
  - **Command:**
    ```bash
    # Ensure redirect hops from allowed domains cannot reach internal IPs
    ```
  </details>

- [ ] **Check GraphQL introspection, field suggestions & batching/depth limits** `MEDIUM` · `API4 / API8`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify introspection is disabled in prod if sensitive, depth/complexity limits prevent DoS, and aliases/batching enforce rate limits.
  - **Tools:** `InQL`, `graphw00f`
  - **Command:**
    ```bash
    curl -s -X POST -H "Content-Type: application/json" -d '{"query":"{__schema{types{name}}}"}' [https://api.target.tld/graphql](https://api.target.tld/graphql)
    ```
  </details>

- [ ] **Test per-field/per-resolver authorization on GraphQL mutations & queries** `CRITICAL` · `API1 / API5`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure sensitive nested fields enforce auth checks identically to top-level resolvers and cannot be leaked via alternate paths.
  - **Tools:** `InQL`, `Burp`
  - **Command:**
    ```bash
    # Check node(id: ...) Relay global ID resolution for BOLA
    ```
  </details>

- [ ] **Audit WebSocket auth, Origin validation & message-level authz** `HIGH` · `API2 / API8`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify CSWSH defense via Origin checking, auth on handshake AND each message, and schema validation against injection.
  - **Tools:** `Burp WS History`
  - **Command:**
    ```bash
    # Replay WebSocket frames with another user's object ID
    ```
  </details>

- [ ] **Check gRPC reflection, TLS enforcement & protobuf auth interceptors** `MEDIUM` · `API8 / API9`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify server reflection is disabled in production, mTLS/TLS is enforced, and every RPC method validates caller claims.
  - **Tools:** `grpcurl`
  - **Command:**
    ```bash
    grpcurl -plaintext <host>:<port> list  # Should fail in prod
    ```
  </details>

- [ ] **Verify strict Content-Type checks, CORS, and error handling** `MEDIUM` · `API8:2023`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure APIs reject unexpected XML/form content types if JSON-only, enforce CORS allowlists, and hide stack traces.
  - **Tools:** `curl`, `Burp`
  - **Command:**
    ```bash
    curl -si [https://api.target.tld/nonexistent](https://api.target.tld/nonexistent) | head -n 20
    ```
  </details>

---

### 6. Active Directory & Windows
> Standard: **MITRE ATT&CK / CIS AD** — Enterprise Windows domain assessment covering Kerberos, NTLM relay resilience, GPO/ACL attack paths, ADCS, and lateral movement hardening.

- [ ] **Map domain controllers, trusts, OUs, GPOs & password policy** `HIGH` · `MITRE T1482`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Review domain functional level, fine-grained password policies (FGPP), bidirectional/external trusts, and stale accounts.
  - **Tools:** `netexec`, `PowerView`, `ADExplorer`
  - **Command:**
    ```bash
    nxc smb <dc_ip> -u <user> -p <pass> --pass-pol
    ```
  </details>

- [ ] **Analyze privilege & ACL attack paths with BloodHound** `CRITICAL` · `MITRE T1069`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Collect AD graph data to visualize shortest paths to Domain Admins via nested groups, GenericAll, WriteDacl, or ForceChangePassword.
  - **Tools:** `bloodhound-python`, `SharpHound`
  - **Command:**
    ```bash
    bloodhound-python -u <user> -p <pass> -d corp.local -ns <dc_ip> -c All
    ```
  </details>

- [ ] **Audit SPN accounts for Kerberoasting exposure (weak passwords / RC4)** `CRITICAL` · `MITRE T1558.003`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check privileged user accounts with SPNs configured and confirm AES-256 enforcement and long managed service passwords (gMSA).
  - **Tools:** `impacket-GetUserSPNs`, `Rubeus`
  - **Command:**
    ```bash
    impacket-GetUserSPNs corp.local/<user>:<pass> -dc-ip <dc_ip>
    ```
  </details>

- [ ] **Check accounts with "Do not require Kerberos preauthentication" (AS-REP)** `HIGH` · `MITRE T1558.004`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify no accounts have DONT_REQ_PREAUTH enabled unnecessarily, protecting against offline AS-REP hash cracking.
  - **Tools:** `impacket-GetNPUsers`
  - **Command:**
    ```bash
    impacket-GetNPUsers corp.local/ -dc-ip <dc_ip> -usersfile users.txt
    ```
  </details>

- [ ] **Audit unconstrained, constrained & resource-based delegation (RBCD)** `CRITICAL` · `MITRE T1558`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify only Domain Controllers hold unconstrained delegation and check computer accounts allowed to delegate to sensitive services.
  - **Tools:** `BloodHound`, `findDelegation`
  - **Command:**
    ```bash
    impacket-findDelegation corp.local/<user>:<pass> -dc-ip <dc_ip>
    ```
  </details>

- [ ] **Check LDAP signing, LDAP channel binding & SMB signing** `CRITICAL` · `MITRE T1557`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify LDAP signing, EPA/channel binding, and SMB signing are enforced across servers AND workstations to stop NTLM relays.
  - **Tools:** `nxc`, `ldapdomaindump`
  - **Command:**
    ```bash
    nxc ldap <dc_ip> -u <user> -p <pass> -M ldap-checker
    ```
  </details>

- [ ] **Check WebClient service, Print Spooler & coercion surface** `HIGH` · `MITRE T1187`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Identify unnecessary Print Spooler/WebDAV services on servers and DCs that enable authentication coercion.
  - **Tools:** `nxc`
  - **Command:**
    ```bash
    nxc smb <hosts> -u <user> -p <pass> -M spooler -M webdav
    ```
  </details>

- [ ] **Audit Active Directory Certificate Services (ESC1–ESC13)** `CRITICAL` · `MITRE T1649`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Review certificate templates for overly permissive enrollment, ENROLLEE_SUPPLIES_SUBJECT, weak EKUs, and CA web enrollment HTTP.
  - **Tools:** `Certipy`
  - **Command:**
    ```bash
    certipy find -u <user>@corp.local -p <pass> -dc-ip <dc_ip>
    ```
  </details>

- [ ] **Scan SYSVOL, NETLOGON & file shares for legacy passwords / GPP** `HIGH` · `MITRE T1552.006`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify no deprecated `cpassword` XMLs, hardcoded script creds, unattended installs, or backup config files reside in shared folders.
  - **Tools:** `nxc`, `Snaffler`
  - **Command:**
    ```bash
    nxc smb <dc_ip> -u <user> -p <pass> -M gpp_password
    ```
  </details>

- [ ] **Check Tier 0/1/2 admin separation & local admin password reuse (LAPS)** `CRITICAL` · `CIS AD`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify Windows LAPS is deployed for unique local admin passwords and Domain Admins never log into lower-tier workstations.
  - **Tools:** `BloodHound`, `LAPS audit`
  - **Command:**
    ```bash
    nxc smb <subnet> -u <user> -p <pass> --laps
    ```
  </details>

- [ ] **Audit machine account quota (ms-DS-MachineAccountQuota)** `MEDIUM` · `MITRE T1136`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Best practice sets ms-DS-MachineAccountQuota to 0 so standard users cannot join rogue computer objects for RBCD.
  - **Tools:** `ldapsearch`, `nxc`
  - **Command:**
    ```bash
    nxc ldap <dc_ip> -u <user> -p <pass> -M maq
    ```
  </details>

- [ ] **Inspect EDR coverage, PowerShell logging, Defender ASR & KRBTGT age** `HIGH` · `CIS AD`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm KRBTGT rotated twice periodically, Script Block Logging/Sysmon enabled, and Tier 0 backup/recovery tested offline.
  - **Tools:** `AD audit script`
  - **Command:**
    ```bash
    # Check KRBTGT passwordLastSet attribute & Protected Users group
    ```
  </details>

---

### 7. Linux & Host PrivEsc
> Standard: **CIS Linux / GTFOBins** — System-level security audit and privilege escalation verification for Linux servers, jump boxes, and UNIX workstations.

- [ ] **Check OS release, kernel version & missing security patches** `HIGH` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Review kernel version for publicly known local privilege escalation advisories and verify automated patch management.
  - **Tools:** `uname`, `linux-exploit-suggester`
  - **Command:**
    ```bash
    uname -a && cat /etc/os-release && apt list --upgradable 2>/dev/null
    ```
  </details>

- [ ] **Inspect users, groups, UID 0 accounts & shell access** `MEDIUM` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify only `root` has UID 0, service accounts use `/usr/sbin/nologin`, and no unused/legacy accounts remain active.
  - **Tools:** `/etc/passwd`, `/etc/group`
  - **Command:**
    ```bash
    awk -F: '($3 == 0) {print}' /etc/passwd; getent group sudo wheel docker
    ```
  </details>

- [ ] **Audit `sudo -l` rules for NOPASSWD, wildcards & dangerous binaries** `CRITICAL` · `GTFOBins`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify sudo grants follow least privilege without shell escapes, wildcard injection, or preserved dangerous env vars (LD_PRELOAD).
  - **Tools:** `sudo`
  - **Command:**
    ```bash
    sudo -l  # Inspect env_keep, NOPASSWD, and command arguments
    ```
  </details>

- [ ] **Enumerate SUID/SGID binaries & compare against baseline** `HIGH` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Identify unexpected custom or writable SUID/SGID binaries capable of spawning elevated contexts or reading protected files.
  - **Tools:** `find`
  - **Command:**
    ```bash
    find / -perm -4000 -type f 2>/dev/null | sort
    ```
  </details>

- [ ] **Inspect Linux file capabilities (`getcap`)** `HIGH` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check for risky capabilities such as `cap_setuid`, `cap_dac_read_search`, or `cap_sys_admin` assigned to interpreters/utilities.
  - **Tools:** `getcap`
  - **Command:**
    ```bash
    getcap -r / 2>/dev/null
    ```
  </details>

- [ ] **Audit cron jobs, systemd timers, init scripts & writable scripts** `HIGH` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure scripts executed by root cron/timers and their parent directories are not group/world-writable; check PATH hijacking.
  - **Tools:** `crontab`, `systemctl`
  - **Command:**
    ```bash
    ls -la /etc/cron* /var/spool/cron/crontabs 2>/dev/null; systemctl list-timers --all
    ```
  </details>

- [ ] **Search for world-writable files/dirs, writable `/etc/passwd` & NFS squash** `HIGH` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm critical config files, service units, and library directories restrict write access strictly to root/owners.
  - **Tools:** `find`, `cat /etc/exports`
  - **Command:**
    ```bash
    find /etc -writable -type f 2>/dev/null; cat /etc/exports 2>/dev/null
    ```
  </details>

- [ ] **Audit SSH configs, authorized_keys, history & hardcoded secrets** `HIGH` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check `PermitRootLogin`, `PasswordAuthentication`, private key permissions (600), `.env` files, and leaked creds in logs/history.
  - **Tools:** `sshd -T`, `grep`
  - **Command:**
    ```bash
    grep -riE "PermitRootLogin|PasswordAuthentication|AllowUsers" /etc/ssh/sshd_config*
    ```
  </details>

- [ ] **Inspect internal listening sockets (`localhost` services) & processes** `MEDIUM` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Identify admin panels, databases, Docker sockets, or debuggers bound locally or running as root unnecessarily.
  - **Tools:** `ss`, `ps`
  - **Command:**
    ```bash
    ss -tulpn && ps auxf | head -n 40
    ```
  </details>

- [ ] **Verify membership in high-privilege groups (docker, lxd, disk, shadow)** `CRITICAL` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm non-admin users are excluded from groups equivalent to root access (e.g., `docker`, `lxd`, `adm` where sensitive).
  - **Tools:** `id`, `groups`
  - **Command:**
    ```bash
    ls -la /var/run/docker.sock /var/lib/lxd/unix.socket 2>/dev/null
    ```
  </details>

- [ ] **Check MAC (AppArmor/SELinux), firewall (nftables/ufw) & auditd** `MEDIUM` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify mandatory access control is enforcing, host firewall drops unnecessary inbound ports, and audit logs forward centrally.
  - **Tools:** `aa-status`, `sestatus`, `ufw`
  - **Command:**
    ```bash
    ufw status verbose 2>/dev/null; (sestatus || aa-status) 2>/dev/null
    ```
  </details>

- [ ] **Run baseline hardening / Lynis audit for configuration drift** `LOW` · `CIS Linux`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Generate a repeatable compliance snapshot covering sysctl kernel parameters, umask, password hashing, and mount flags (`noexec`, `nosuid`).
  - **Tools:** `lynis`, `linpeas (authorized)`
  - **Command:**
    ```bash
    lynis audit system --quick --no-colors
    ```
  </details>

---

### 8. Cloud Security (AWS/Azure/GCP)
> Standard: **CIS AWS/Azure/GCP** — Configuration and architecture assessment for AWS, Microsoft Azure, and Google Cloud Platform aligned with CIS Cloud Benchmarks.

- [ ] **Verify root/global-admin account MFA, no access keys & break-glass alerts** `CRITICAL` · `CIS Cloud`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm root/owner accounts use hardware MFA, carry zero long-lived API keys, and trigger instant alerts on sign-in.
  - **Tools:** `ScoutSuite`, `Prowler`
  - **Command:**
    ```bash
    aws iam get-account-summary | grep -E "MFA|AccessKeys"
    ```
  </details>

- [ ] **Audit IAM policies for wildcard `*` permissions & privilege escalation paths** `CRITICAL` · `CIS Cloud`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Look for `iam:PassRole`, `sts:AssumeRole`, `Action: *`, cross-account trust overly broad conditions, and unused admin roles.
  - **Tools:** `Prowler`, `Cloudsplaining`, `Pacu`
  - **Command:**
    ```bash
    aws iam list-policies --scope Local --only-attached
    ```
  </details>

- [ ] **Check long-lived static access keys, service account keys & rotation age** `HIGH` · `CIS Cloud`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Replace static keys with temporary workload federation (OIDC/IRSA/Workload Identity); revoke keys older than 90 days.
  - **Tools:** `IAM Credential Report`
  - **Command:**
    ```bash
    aws iam generate-credential-report && aws iam get-credential-report
    ```
  </details>

- [ ] **Check object storage buckets (S3 / Blob / GCS) for public access** `CRITICAL` · `CIS Cloud`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm Block Public Access is enforced at org/account level, bucket policies restrict anonymous list/read/write, and ACLs disabled.
  - **Tools:** `Prowler`, `ScoutSuite`
  - **Command:**
    ```bash
    aws s3api get-public-access-block --bucket <bucket-name>
    ```
  </details>

- [ ] **Verify encryption at rest (KMS/CMEK) & versioning on sensitive data** `HIGH` · `CIS Cloud`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure buckets, DBs, disks, snapshots, and backups are encrypted with managed keys and enforce TLS-only transport.
  - **Tools:** `ScoutSuite`, `Azure CLI`
  - **Command:**
    ```bash
    aws ec2 describe-volumes --query "Volumes[?Encrypted==\`false\`].VolumeId"
    ```
  </details>

- [ ] **Audit security groups / NSGs / firewall rules for 0.0.0.0/0 exposure** `CRITICAL` · `CIS Cloud`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm SSH (22), RDP (3389), databases, and internal APIs are never exposed globally to the internet; use Bastion/SSM/IAP.
  - **Tools:** `Prowler`, `gcloud`
  - **Command:**
    ```bash
    aws ec2 describe-security-groups --filters Name=ip-permission.cidr,Values=0.0.0.0/0
    ```
  </details>

- [ ] **Enforce IMDSv2 (AWS) / shielded VMs & restrict metadata access** `CRITICAL` · `MITRE T1552.005`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm EC2 instances require IMDSv2 hop-limit=1 to mitigate SSRF-based credential theft; restrict overly broad VM roles.
  - **Tools:** `AWS CLI`
  - **Command:**
    ```bash
    aws ec2 describe-instances --query "Reservations[].Instances[].MetadataOptions"
    ```
  </details>

- [ ] **Review serverless functions (Lambda/Functions) env vars, triggers & IAM** `HIGH` · `OWASP Serverless`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check for plaintext secrets in env vars, unauthenticated HTTP function URLs, over-privileged execution roles, and stale runtimes.
  - **Tools:** `Prowler`, `ScoutSuite`
  - **Command:**
    ```bash
    aws lambda list-functions --query "Functions[].{Name:FunctionName,Role:Role,Runtime:Runtime}"
    ```
  </details>

- [ ] **Check Secrets Manager / Key Vault / Secret Manager usage & rotation** `HIGH` · `CIS Cloud`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify application secrets are centrally managed with audit logging rather than stored in UserData, launch templates, or Terraform state.
  - **Tools:** `trufflehog`, `Prowler`
  - **Command:**
    ```bash
    # Inspect EC2 UserData & Terraform state buckets for plaintext secrets
    ```
  </details>

- [ ] **Verify CloudTrail / Activity Logs / Cloud Audit Logs & GuardDuty/Defender** `HIGH` · `CIS Cloud`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm immutable, multi-region logging flows to an isolated central account with alerting enabled for IAM and network anomalies.
  - **Tools:** `AWS/Azure/GCP CLI`
  - **Command:**
    ```bash
    aws cloudtrail describe-trails --query "trailList[].{Name:Name,MultiRegion:IsMultiRegionTrail}"
    ```
  </details>

- [ ] **Review multi-account guardrails (SCPs, Azure Policy, Org Policies)** `MEDIUM` · `CIS Cloud`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify preventive guardrails block disabling logs, creating public buckets, deploying unapproved regions, or leaving the org.
  - **Tools:** `AWS Organizations`
  - **Command:**
    ```bash
    aws organizations list-policies --filter SERVICE_CONTROL_POLICY
    ```
  </details>

- [ ] **Scan Infrastructure-as-Code (Terraform, Bicep, CloudFormation) pre-deploy** `MEDIUM` · `DevSecOps`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check IaC repositories for misconfigurations, public resources, open CIDRs, and unencrypted storage before provisioning.
  - **Tools:** `checkov`, `tfsec`, `trivy`
  - **Command:**
    ```bash
    trivy config ./terraform/
    ```
  </details>

---

### 9. Containers & Kubernetes
> Standard: **CIS Docker / K8s** — Container image supply chain, runtime isolation, Docker daemon security, and Kubernetes cluster hardening aligned with CIS K8s Benchmark.

- [ ] **Scan container images for known OS/library CVEs and secrets** `HIGH` · `CIS Docker`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check base images, pinned SHA digests, minimal distroless/alpine usage, and ensure no private keys or `.env` files are baked into layers.
  - **Tools:** `trivy`, `grype`
  - **Command:**
    ```bash
    trivy image --severity HIGH,CRITICAL <image:tag>
    ```
  </details>

- [ ] **Audit Dockerfiles for non-root USER, healthchecks & multi-stage builds** `MEDIUM` · `CIS Docker`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify containers do not run as UID 0 by default, omit build compilers from final images, and pin package versions.
  - **Tools:** `hadolint`
  - **Command:**
    ```bash
    hadolint Dockerfile
    ```
  </details>

- [ ] **Check for `--privileged`, dangerous capabilities & host namespace sharing** `CRITICAL` · `CIS K8s 5.2`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify workloads do not mount `/var/run/docker.sock`, host `/` paths, or enable `hostPID`, `hostNetwork`, `hostIPC`, or `CAP_SYS_ADMIN`.
  - **Tools:** `kubectl`, `kube-bench`
  - **Command:**
    ```bash
    kubectl get pods -A -o json | jq '.items[] | select(.spec.containers[].securityContext.privileged==true) | .metadata.name'
    ```
  </details>

- [ ] **Verify read-only root filesystem & `allowPrivilegeEscalation: false`** `HIGH` · `CIS K8s 5.2`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure pods enforce Pod Security Standards (`restricted` or `baseline`), drop `ALL` Linux capabilities, and use seccomp profiles.
  - **Tools:** `kubectl`
  - **Command:**
    ```bash
    kubectl get ns --show-labels | grep pod-security
    ```
  </details>

- [ ] **Confirm API server disables anonymous auth & restricts public access** `CRITICAL` · `CIS K8s 1.2`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify Kubernetes API (6443), kubelet (10250), and etcd (2379) require strong auth/mTLS and are not publicly reachable.
  - **Tools:** `kube-bench`, `curl`
  - **Command:**
    ```bash
    kube-bench run --targets master,node
    ```
  </details>

- [ ] **Audit ClusterRoleBindings, wildcards (`*`) & over-privileged ServiceAccounts** `CRITICAL` · `CIS K8s 5.1`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Look for `cluster-admin` bindings, `secrets` read access across namespaces, `pods/exec`, `impersonate`, and `bind`/`escalate` verbs.
  - **Tools:** `kubectl`, `kubiscan`, `rbac-lookup`
  - **Command:**
    ```bash
    kubectl get clusterrolebindings -o wide | grep cluster-admin
    ```
  </details>

- [ ] **Verify `automountServiceAccountToken: false` on pods not needing API access** `HIGH` · `CIS K8s 5.1`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Reduce blast radius after app RCE by preventing unnecessary projected service account JWT mounts inside workload pods.
  - **Tools:** `kubectl`
  - **Command:**
    ```bash
    kubectl get sa -A -o yaml | grep -B2 automountServiceAccountToken
    ```
  </details>

- [ ] **Audit NetworkPolicies (default-deny ingress/egress) & metadata egress** `HIGH` · `CIS K8s 5.3`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure sensitive namespaces enforce explicit NetworkPolicies restricting lateral pod-to-pod and cloud IMDS traffic.
  - **Tools:** `kubectl`
  - **Command:**
    ```bash
    kubectl get networkpolicies -A
    ```
  </details>

- [ ] **Check Secrets encryption at rest in etcd & external secret managers** `HIGH` · `CIS K8s 1.2`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify `EncryptionConfiguration` encrypts etcd secrets (KMS/aescbc) and prefer External Secrets / Vault / CSI drivers.
  - **Tools:** `kubectl`, `audit`
  - **Command:**
    ```bash
    # Confirm encryption-provider-config flag on kube-apiserver
    ```
  </details>

- [ ] **Review Ingress/TLS termination, dashboard exposure & registry auth** `HIGH` · `CIS K8s`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure K8s Dashboard, Grafana, Prometheus, and private registries require MFA/SSO and never leak credentials in pod env vars.
  - **Tools:** `kubectl`
  - **Command:**
    ```bash
    kubectl get ingress -A -o wide
    ```
  </details>

---

### 10. Mobile App Security (Android/iOS)
> Standard: **OWASP MASVS / MASTG** — Static and dynamic testing checklist for Android (APK/AAB) and iOS (IPA) applications mapped to OWASP MASTG / MASVS v2.

- [ ] **Decompile APK/IPA to inspect secrets, API keys, endpoints & debug flags** `HIGH` · `MASVS-RESILIENCE`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check strings, resources, BuildConfig, Info.plist, and embedded config files for hardcoded credentials or staging endpoints.
  - **Tools:** `jadx`, `MobSF`, `apktool`
  - **Command:**
    ```bash
    jadx-gui app.apk  # Inspect Manifest, BuildConfig & API clients
    ```
  </details>

- [ ] **Review AndroidManifest.xml (debuggable, allowBackup, exported components)** `CRITICAL` · `MASVS-PLATFORM`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify `android:debuggable="false"`, backups disabled for sensitive apps, and exported Activities/Services/Providers protected.
  - **Tools:** `apktool`, `aapt2`
  - **Command:**
    ```bash
    grep -iE "debuggable|allowBackup|exported=\"true\"|usesCleartextTraffic" AndroidManifest.xml
    ```
  </details>

- [ ] **Review iOS Info.plist (ATS exceptions, URL schemes, usage descriptions)** `HIGH` · `MASVS-PLATFORM`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm App Transport Security (`NSAllowsArbitraryLoads`) is not disabled globally and custom URL schemes validate inputs.
  - **Tools:** `plistutil`, `MobSF`
  - **Command:**
    ```bash
    # Check NSAppTransportSecurity and CFBundleURLTypes in Info.plist
    ```
  </details>

- [ ] **Inspect local storage (SharedPrefs, SQLite, Keychain/Keystore, caches)** `CRITICAL` · `MASVS-STORAGE`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure tokens, PII, and session secrets use Android Keystore / iOS Keychain (with proper accessibility flags) rather than plaintext files.
  - **Tools:** `adb`, `objection`, `Frida`
  - **Command:**
    ```bash
    adb shell run-as <pkg> ls -la /data/data/<pkg>/shared_prefs/
    ```
  </details>

- [ ] **Check logs, clipboard, keyboard cache & app-switcher screenshots** `MEDIUM` · `MASVS-STORAGE`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify sensitive fields suppress logs (`Log.d`), disable clipboard copy on secrets, use `FLAG_SECURE`/blur overlays on backgrounding.
  - **Tools:** `adb logcat`, `manual`
  - **Command:**
    ```bash
    adb logcat | grep -iE "token|password|bearer|session"
    ```
  </details>

- [ ] **Check TLS enforcement, certificate validation & pinning behavior** `HIGH` · `MASVS-NETWORK`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure no cleartext HTTP traffic, verify strict cert/hostname checks (no TrustAllManagers), and validate pinning for high-risk apps.
  - **Tools:** `Burp`, `mitmproxy`, `objection`
  - **Command:**
    ```bash
    # Inspect network_security_config.xml & proxy dynamic traffic
    ```
  </details>

- [ ] **Audit cryptographic APIs, hardcoded keys, weak hashes & random generators** `HIGH` · `MASVS-CRYPTO`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Flag ECB mode, static IVs/salts, MD5/SHA1 for security purposes, and non-CSPRNG token generation.
  - **Tools:** `MobSF`, `jadx`
  - **Command:**
    ```bash
    # Search for AES/ECB, DES, MD5, SHA-1, SecretKeySpec in source
    ```
  </details>

- [ ] **Test backend API endpoints uncovered from the mobile binary** `CRITICAL` · `MASVS-AUTH`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Apply full API checklist (BOLA, BFLA, JWT, rate limits) to every endpoint used by the mobile client.
  - **Tools:** `Burp Suite`
  - **Command:**
    ```bash
    # Never assume hidden mobile client UI enforces server authorization
    ```
  </details>

- [ ] **Audit WebViews, JavaScript bridges & deep link / universal link handling** `HIGH` · `MASVS-PLATFORM`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify `setJavaScriptEnabled`, `setAllowFileAccessFromFileURLs`, `@JavascriptInterface` validation, and deep link param sanitization.
  - **Tools:** `jadx`, `adb`
  - **Command:**
    ```bash
    adb shell am start -a android.intent.action.VIEW -d "myapp://test"
    ```
  </details>

- [ ] **Verify biometric authentication ties to cryptographic keystore objects** `HIGH` · `MASVS-AUTH`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure biometrics cannot be bypassed purely by hooking a boolean return value (`true`) instead of unlocking a bound CryptoObject.
  - **Tools:** `Frida`, `objection`
  - **Command:**
    ```bash
    # Confirm BiometricPrompt uses CryptoObject backed by Keystore
    ```
  </details>

- [ ] **Test root/jailbreak detection, tampering checks & code obfuscation** `MEDIUM` · `MASVS-RESILIENCE`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Evaluate ProGuard/R8/Swift obfuscation, anti-debugging, binary protections (PIE, ARC, stack canaries), and server-side attestation.
  - **Tools:** `checksec`, `objection`, `MobSF`
  - **Command:**
    ```bash
    # Use Play Integrity / App Attest server-side for high-value actions
    ```
  </details>

---

### 11. Wireless & RF Security
> Standard: **PTES / IEEE 802.11** — Enterprise Wi-Fi, WPA2/WPA3, 802.1X/EAP authentication, guest network isolation, and rogue access point resilience.

- [ ] **Perform passive RF survey identifying all authorized vs. rogue SSIDs/BSSIDs** `HIGH` · `IEEE 802.11`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Inventory frequencies (2.4/5/6 GHz), channels, encryption modes, vendor OUIs, and signal bleed outside physical premises.
  - **Tools:** `Kismet`, `airodump-ng`
  - **Command:**
    ```bash
    sudo airodump-ng <monitor_iface> -w site_survey
    ```
  </details>

- [ ] **Verify no legacy WEP, Open corporate SSIDs, or TKIP ciphers remain** `CRITICAL` · `CIS Wireless`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm strong WPA2-AES (CCMP) minimum or WPA3-SAE/Enterprise across every corporate and IoT wireless network.
  - **Tools:** `Kismet`, `iw`
  - **Command:**
    ```bash
    # Flag any WEP, TKIP, or unencrypted internal SSID immediately
    ```
  </details>

- [ ] **Audit WPA2/WPA3-Enterprise (802.1X / EAP) certificate validation** `CRITICAL` · `IEEE 802.1X`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify client supplicants strictly validate RADIUS server cert CN/SAN and CA chain to block rogue Evil Twin credential capture.
  - **Tools:** `eaphammer (authorized)`, `manual`
  - **Command:**
    ```bash
    # Test unmanaged/managed endpoint behavior against untrusted cert
    ```
  </details>

- [ ] **Check PSK strength, PMF (802.11w) & WPS status on pre-shared key SSIDs** `HIGH` · `CIS Wireless`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure WPS is disabled, passphrases resist offline dictionary testing, and Protected Management Frames (PMF) are enforced.
  - **Tools:** `Kismet`, `AP controller`
  - **Command:**
    ```bash
    # Verify PMF=Required (WPA3) or Capable/Required on WPA2
    ```
  </details>

- [ ] **Verify client-to-client isolation on guest & public wireless SSIDs** `HIGH` · `CIS Wireless`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm one guest client cannot ping, ARP-scan, or reach open services on another wireless peer in the same SSID.
  - **Tools:** `nmap`, `ping`
  - **Command:**
    ```bash
    # Test peer reachability between two authorized test laptops on Guest
    ```
  </details>

- [ ] **Verify wireless VLAN segmentation (Guest/IoT cannot reach Corp/Mgmt)** `CRITICAL` · `PCI-DSS / CIS`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Test routing, DNS leaks, IPv6 reachability, and captive portal bypass from Guest/BYOD SSIDs toward internal networks.
  - **Tools:** `nmap`, `traceroute`
  - **Command:**
    ```bash
    # Verify firewall blocks RFC1918 corp ranges & AP management UI
    ```
  </details>

- [ ] **Check WIDS/WIPS alerting for rogue APs, evil twins & deauth floods** `MEDIUM` · `CIS Wireless`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Validate wireless controllers detect spoofed BSSIDs and management-frame anomalies inside the testing window.
  - **Tools:** `SOC check`
  - **Command:**
    ```bash
    # Confirm blue team received test alert during authorized window
    ```
  </details>

- [ ] **Inventory Bluetooth / BLE / Zigbee beacons & non-Wi-Fi peripherals** `LOW` · `RF Hygiene`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check conference rooms, badges, locks, and medical/IoT devices for weak pairing, unencrypted broadcasts, or default PINs.
  - **Tools:** `btmon`, `nRF Connect`
  - **Command:**
    ```bash
    bluetoothctl scan on  # Passive discovery inside authorized area
    ```
  </details>

---

### 12. IoT, Hardware & Embedded
> Standard: **OWASP IoT Top 10 / ISVS** — Assessment of embedded devices, smart appliances, OT gateways, firmware images, hardware debug interfaces, and IoT cloud protocols.

- [ ] **Inspect PCB, IC markings, FCC ID & exposed debug headers (UART/JTAG/SWD)** `MEDIUM` · `OWASP I10`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Document MCU, flash chips, wireless modules, and test pins to assess whether physical access reveals debug shells or firmware.
  - **Tools:** `Multimeter`, `datasheet lookup`
  - **Command:**
    ```bash
    # Look up FCC ID photos & chip datasheets before probing pins
    ```
  </details>

- [ ] **Verify UART/JTAG/SWD debug ports are disabled or auth-protected in prod** `HIGH` · `OWASP I10`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm production units do not drop directly to root shell or expose bootloader bypasses on exposed serial/debug headers.
  - **Tools:** `Logic analyzer`, `minicom`
  - **Command:**
    ```bash
    # Measure TX/RX voltage safely before attaching USB-UART adapter
    ```
  </details>

- [ ] **Analyze firmware image for hardcoded creds, keys, certs & vulnerable libs** `CRITICAL` · `OWASP I1 / I6`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Extract filesystem (if authorized) and inspect `/etc/shadow`, web UI scripts, API tokens, BusyBox/OpenSSL versions, and debug bins.
  - **Tools:** `binwalk`, `firmwalker`, `trivy`
  - **Command:**
    ```bash
    binwalk -Me firmware.bin  # Extract & inspect filesystem offline
    ```
  </details>

- [ ] **Verify firmware update integrity (cryptographic signing & rollback defense)** `CRITICAL` · `OWASP I4`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm OTA updates occur over TLS, verify digital signatures prior to flashing, and reject tampered or downgraded images.
  - **Tools:** `Proxy`, `manual review`
  - **Command:**
    ```bash
    # Check signature validation in update script/binary & bootloader
    ```
  </details>

- [ ] **Scan device interfaces for default credentials, Telnet, FTP & debug HTTP** `CRITICAL` · `OWASP I1 / I2`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify unique per-device passwords, SSH key auth, and removal of insecure legacy management daemons.
  - **Tools:** `nmap`, `manual`
  - **Command:**
    ```bash
    nmap -p- -sV -sU --top-ports 50 <device_ip>
    ```
  </details>

- [ ] **Audit IoT messaging protocols (MQTT, CoAP, Modbus, RTSP) auth & TLS** `HIGH` · `OWASP I7`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Check MQTT broker anonymous connect/wildcard `#` subscribe, unencrypted telemetry, unauthenticated RTSP streams, and CoAP auth.
  - **Tools:** `mosquitto_sub`, `nmap`
  - **Command:**
    ```bash
    mosquitto_sub -h <broker> -p 1883 -t "#" -v  # Should be rejected
    ```
  </details>

- [ ] **Assess companion mobile app & cloud APIs (IDOR across device IDs)** `CRITICAL` · `OWASP I3`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify Device A's owner cannot control, view telemetry, or claim Device B by swapping serial numbers, MACs, or UUIDs.
  - **Tools:** `Burp Suite`, `Mobile checklist`
  - **Command:**
    ```bash
    # Test device-binding/onboarding flow for cross-account hijack
    ```
  </details>

- [ ] **Review secure boot, local data wiping & privacy defaults** `MEDIUM` · `OWASP I8 / I9`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify factory reset fully wipes Wi-Fi creds/tokens, minimal telemetry is transmitted, and physical tampering is documented.
  - **Tools:** `Device manual`, `proxy`
  - **Command:**
    ```bash
    # Capture outbound traffic during setup, idle & factory reset
    ```
  </details>

---

### 13. Social Engineering & Physical
> Standard: **PTES / NIST 800-53** — Authorized human-factor readiness, email spoofing defenses, physical perimeter security, badge cloning resistance, and incident reporting drills.

- [ ] **Verify explicit written approval for targets, pretexts & physical sites** `CRITICAL` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Ensure legal sign-off names permitted buildings, dates, pretext boundaries, and zero harassment/emotional-distress rules.
  - **Tools:** `Legal / HR sign-off`
  - **Command:**
    ```bash
    # Keep signed authorization letter physically accessible during site test
    ```
  </details>

- [ ] **Audit SPF, DKIM & DMARC (`p=reject` / `quarantine`) configuration** `HIGH` · `DMARC / RFC 7489`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify domain email authentication prevents unauthorized external spoofing of executive or IT addresses.
  - **Tools:** `dig`, `mxtoolbox`
  - **Command:**
    ```bash
    dig TXT _dmarc.example.com +short; dig TXT example.com +short | grep spf
    ```
  </details>

- [ ] **Verify phishing simulation metrics, click vs. report rate & MFA resilience** `HIGH` · `Security Awareness`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Measure how quickly employees report suspicious messages to SOC and verify phishing-resistant MFA (FIDO2/WebAuthn) deployment.
  - **Tools:** `GoPhish (authorized)`
  - **Command:**
    ```bash
    # Track report-time KPI, not solely punitive click counts
    ```
  </details>

- [ ] **Review vishing / helpdesk identity verification procedures** `HIGH` · `NIST 800-53`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm IT helpdesk enforces strict out-of-band callback or multi-factor verification prior to resetting passwords or MFA tokens.
  - **Tools:** `Tabletop / authorized call`
  - **Command:**
    ```bash
    # Test SOP adherence without manipulating unauthorized employees
    ```
  </details>

- [ ] **Evaluate perimeter fencing, cameras, exterior lighting & entry locks** `MEDIUM` · `Physical Audit`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Identify blind spots, propped service doors, exposed cabling boxes, weak hinges, or unattended loading docks.
  - **Tools:** `Site walkthrough checklist`
  - **Command:**
    ```bash
    # Document with timestamped photos strictly within approved areas
    ```
  </details>

- [ ] **Test badge access controls, tailgating awareness & visitor escort SOP** `HIGH` · `Physical Audit`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Observe whether visitors sign in, receive visible expiring badges, remain escorted, and if staff challenge tailgating politely.
  - **Tools:** `Site assessment notes`
  - **Command:**
    ```bash
    # Note RFID frequency/security (legacy 125kHz Prox vs. DESFire EV2/3)
    ```
  </details>

- [ ] **Inspect clean-desk hygiene, shred bins, server rooms & network jacks** `HIGH` · `ISO 27001`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Verify unattended workstations auto-lock, passwords aren't on sticky notes, Ethernet drops enforce 802.1X/MAC auth, and server racks lock.
  - **Tools:** `Walkthrough log`
  - **Command:**
    ```bash
    # Check conference rooms, reception desks, and printer trays
    ```
  </details>

- [ ] **Assess removable media policy (USB drop defense & endpoint blocking)** `MEDIUM` · `CIS Controls`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Confirm endpoints block untrusted USB HID/mass-storage devices or enforce allowlisting and clear user reporting guidance.
  - **Tools:** `Endpoint policy review`
  - **Command:**
    ```bash
    # Never deploy unauthorized malicious USB payloads
    ```
  </details>

---

### 14. Post-Exploitation & Reporting
> Standard: **PTES / CVSS v4.0 / v3.1** — Evidence integrity, impact validation, CVSS scoring, cleanup verification, executive/technical reporting, and remediation retesting.

- [ ] **Minimize footprint and avoid unnecessary sensitive data exfiltration** `CRITICAL` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Prove access/impact using the least intrusive evidence possible (e.g., `whoami`, sample masked row count rather than full DB dump).
  - **Tools:** `Manual hygiene`
  - **Command:**
    ```bash
    # Redact PII, tokens, hashes & secrets in screenshots/logs
    ```
  </details>

- [ ] **Maintain complete timeline log of actions, IPs, accounts & artifacts** `HIGH` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Track every test account modified, file uploaded, firewall rule toggled, or scheduled item touched to ensure spotless cleanup.
  - **Tools:** `Session log`
  - **Command:**
    ```bash
    # Cross-check every created artifact against cleanup checklist
    ```
  </details>

- [ ] **Score every finding consistently with CVSS v3.1 / v4.0 + business context** `HIGH` · `CVSS`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Pair base technical scores with real-world likelihood, compensating controls, and business impact (financial, regulatory, safety).
  - **Tools:** `CVSS Calculator`
  - **Command:**
    ```bash
    # Record full vector string alongside severity label
    ```
  </details>

- [ ] **Identify attack chains & systemic root causes (not just isolated bugs)** `HIGH` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Show how chained low/medium issues produce critical impact (e.g., info leak + SSRF + IMDSv1 = cloud admin).
  - **Tools:** `Diagram / narrative`
  - **Command:**
    ```bash
    # Group duplicate findings under unified root-cause fixes
    ```
  </details>

- [ ] **Draft Executive Summary for leadership (risk posture, trends, priorities)** `HIGH` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Summarize scope, overall risk posture, top strategic risks, positive strengths observed, and phased remediation roadmap without jargon.
  - **Tools:** `Report template`
  - **Command:**
    ```bash
    # Lead with business risk & prioritized 30/60/90-day actions
    ```
  </details>

- [ ] **Include reproducible technical steps, affected assets & sanitized PoC** `CRITICAL` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Provide exact URLs, HTTP requests/responses, timestamps, versions, and masked screenshots so engineers can reproduce quickly.
  - **Tools:** `Markdown / PDF`
  - **Command:**
    ```bash
    # Verify a reader unfamiliar with the test can reproduce each step
    ```
  </details>

- [ ] **Write concrete, vendor-specific remediation & verification guidance** `HIGH` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Give actionable code/config fixes, links to official standards (OWASP/CIS/NIST), and clear criteria for passing retest.
  - **Tools:** `OWASP Cheat Sheets`
  - **Command:**
    ```bash
    # Include both short-term mitigation and permanent fix
    ```
  </details>

- [ ] **Execute complete cleanup & obtain client confirmation of removed artifacts** `CRITICAL` · `PTES`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Delete temporary test files/shells, revert config changes, confirm test accounts disabled, and clear cached creds from testing host.
  - **Tools:** `Cleanup checklist`
  - **Command:**
    ```bash
    # Double-check uploaded files, DB rows & temporary IAM keys
    ```
  </details>

- [ ] **Deliver encrypted final report, run readout debrief & conduct retest** `HIGH` · `ISO 27001`
  <details><summary>Details, Tools & Command</summary>

  - **Objective:** Present findings live to engineering & leadership, securely purge engagement artifacts after retention window, and track retest status.
  - **Tools:** `Encrypted delivery`
  - **Command:**
    ```bash
    # Issue Retest Addendum documenting Fixed / Partial / Open status
    ```
  </details>

---

## Authorization & Legal

Use these checklists strictly on systems with **explicit written permission**, in-scope bug bounty programs, or isolated labs. Never perform unauthorized scanning, exploitation, or data access.
