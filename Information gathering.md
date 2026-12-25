# Information Gathering & Web Reconnaissance

## 1. WHOIS Enumeration

**Definition:** WHOIS is a protocol used to retrieve information about a registered domain name.

**Purpose:**
- Find domain registration information.
- Identify the domain registrar.
- Find registration and expiration dates.
- Identify name servers.
- Find available registrant information.

**Tool Used:** `whois`

```bash
whois example.com
```

---

## 2. DNS Enumeration (Digging DNS)

**Definition:** DNS enumeration is the process of collecting information about a domain's DNS records and infrastructure.

**Purpose:**
- Discover IP addresses associated with a domain.
- Identify DNS name servers.
- Find mail servers.
- Identify other DNS records.
- Understand the domain's DNS infrastructure.

**Tools Used:**
- `dig`
- `nslookup`
- `host`
- `dnsenum`
- `fierce`
- `dnsrecon`
- `theHarvester`
- Online DNS Lookup Services

---

## 3. Subdomain Enumeration

**Definition:** Subdomain enumeration is the process of discovering subdomains associated with a target domain.

**Why Is Subdomain Enumeration Important?**

Subdomains may reveal:

- Development and staging environments.
- Hidden login portals.
- Legacy applications.
- Additional web applications.
- Potentially exposed information.

### Types of Subdomain Enumeration

There are two main types:

1. Active Subdomain Enumeration
2. Passive Subdomain Enumeration

### 3.1 Active Subdomain Enumeration

**Definition:** Active subdomain enumeration involves directly interacting with the target's infrastructure to discover subdomains.

**Common Techniques:**
- DNS Zone Transfer attempts.
- DNS brute-force enumeration.
- DNS record queries.

**Tools Used:**
- `ffuf`
- `dnsenum`
- `gobuster`
- `dnsrecon`
- `fierce`

### 3.2 Passive Subdomain Enumeration

**Definition:** Passive subdomain enumeration involves collecting subdomain information from external sources without directly querying the target's DNS infrastructure.

**Common Information Sources:**
- Certificate Transparency (CT) Logs.
- Search Engines.
- Public DNS Datasets.
- Online Reconnaissance Tools.
- Publicly available databases.

**Tools Used:**
- `crt.sh`
- `Censys`
- `theHarvester`

---

## 4. DNS Enumeration Tools

### 4.1 DNSenum

**Definition:** DNSenum is a DNS enumeration tool that collects information about a target domain.

**Key Features:**
- DNS Record Enumeration.
- DNS Zone Transfer Attempts.
- Subdomain Brute-Forcing.
- Google Search Scraping.
- Reverse Lookup.
- WHOIS Lookups.

**Example Command:**

```bash
dnsenum --enum example.com \
-f /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt -r
```

### 4.2 DNS Zone Transfer

**Definition:** DNS Zone Transfer (AXFR) is the process of transferring DNS records from a primary DNS server to a secondary DNS server.

If a DNS server is misconfigured and allows unauthorized zone transfers, it may expose DNS information.

**Information We May Discover:**
- Subdomains.
- Associated IP Addresses.
- Name Server (NS) Records.
- Other DNS Records.

**Example Command:**

```bash
dig axfr @nsztm1.digi.ninja zonetransfer.me
```

> **Note:** Zone transfers are normally restricted to authorized secondary DNS servers. Unauthorized access due to misconfiguration can expose DNS information.

---

## 5. Virtual Host (VHost) Enumeration

### What Is a Virtual Host?

**Definition:** A Virtual Host allows multiple websites to run on the same web server or IP address using different hostnames.

### Types of Virtual Hosting

1. **Name-Based Virtual Hosting:** Multiple websites share an IP address and are identified by their hostname.
2. **IP-Based Virtual Hosting:** Different websites use different IP addresses.
3. **Port-Based Virtual Hosting:** Different websites or services are hosted on different ports.

### Virtual Host Discovery Tools

- `gobuster`
- `feroxbuster`
- `ffuf`

### VHost Enumeration Using Gobuster

**Example 1:**

```bash
gobuster vhost \
-u http://example.com \
-w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt \
--append-domain
```

**Example 2: HTB Lab**

```bash
gobuster vhost \
-u http://154.57.164.76:40781/ \
-w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt \
--append-domain \
--domain inlanefreight.htb
```

---

## 6. Subdomain Enumeration Using Certificate Transparency Logs

### What Are Certificate Transparency Logs?

**Definition:** Certificate Transparency (CT) Logs are publicly accessible records of issued SSL/TLS certificates.

These certificates may contain domain names and subdomains, making CT logs useful for passive subdomain enumeration.

**Tools Used:**
- `crt.sh`
- `Censys`

### crt.sh Lookup

**Example Command:**

```bash
curl -s "https://crt.sh/?q=facebook.com&output=json" | jq -r '.[]
| select(.name_value | contains("dev")) | .name_value' | sort -u
```

**Command Explanation:**

- `curl -s`: Retrieves data silently from crt.sh.
- `output=json`: Requests JSON output.
- `jq`: Processes JSON data.
- `select()`: Filters matching certificate entries.
- `contains("dev")`: Finds entries containing `dev`.
- `sort -u`: Sorts results and removes duplicates.

---

## 7. Web Technology Fingerprinting

**Definition:** Fingerprinting is the process of identifying the technologies, software, and infrastructure used by a web application.

### Why Is Fingerprinting Important?

- **Targeted Testing:** Helps identify technologies that need further security testing.
- **Identifying Misconfigurations:** Helps detect potentially insecure configurations.
- **Prioritizing Targets:** Helps prioritize applications and components for further investigation.
- **Building a Profile:** Helps understand the target's technology stack.

### Fingerprinting Techniques

1. **Banner Grabbing:** Collecting information from service banners.
2. **HTTP Header Analysis:** Examining HTTP response headers.
3. **Response Probing:** Observing how a server responds to specific requests.
4. **Page Content Analysis:** Identifying technologies through HTML, scripts, and other page content.

### Fingerprinting Tools

- `Wappalyzer`
- `BuiltWith`
- `WhatWeb`
- `Nmap`
- `Netcraft`
- `WAFW00F`

### 7.1 Banner Grabbing Using cURL

**Definition:** Banner grabbing is a technique used to collect information about a server or service through its responses.

**Command:**

```bash
curl -I https://example.com
```

`-I` retrieves HTTP response headers.

### 7.2 WAF Detection Using wafw00f

**Definition:** A Web Application Firewall (WAF) helps protect web applications by filtering and monitoring HTTP traffic.

`wafw00f` is a tool used to identify whether a website is protected by a known WAF.

**Command:**

```bash
wafw00f https://example.com
```

### 7.3 Vulnerability Assessment Using Nikto

**Definition:** Nikto is a web server scanning tool that checks for potentially dangerous files, outdated software, and common server misconfigurations.

**Command:**

```bash
nikto -h https://example.com -Tuning b
```

---

## 8. Web Crawling

**Definition:** Web crawling is the process of automatically discovering and collecting information from web pages by following links.

### What Information Can Web Crawling Discover?

- Internal Links.
- External Links.
- HTML Comments.
- Page Metadata.
- JavaScript References.
- Publicly accessible files.
- Website Structure.

### 8.1 robots.txt in Web Reconnaissance

**Definition:** `robots.txt` is a file that provides instructions to web crawlers about which parts of a website they should or should not crawl.

**Why Is robots.txt Important?**

- **Discovering Paths:** May reveal interesting directories and URLs.
- **Mapping Website Structure:** Provides clues about the website's organization.
- **Identifying Crawl Restrictions:** Shows which paths website owners ask crawlers to avoid.
- **Identifying Honeypot Paths:** May reveal paths used to monitor unwanted crawler activity.

**Example:**

```text
https://example.com/robots.txt
```

> **Important:** robots.txt is not an access-control mechanism. Disallowed paths may still be publicly accessible.

---

## 9. Web Reconnaissance and .well-known URIs

**Definition:** The `.well-known` URI path is a standardized location used by websites to expose specific service information and configuration files.

**Example:**

```text
https://example.com/.well-known/openid-configuration
```

### Common .well-known Resources

| Resource | Purpose |
|---|---|
| `security.txt` | Provides security contact information and vulnerability disclosure instructions. |
| `change-password` | Provides a standardized location for password-change functionality. |
| `openid-configuration` | Provides OpenID Connect provider configuration. |
| `assetlinks.json` | Establishes relationships between websites and Android applications. |
| `mta-sts.txt` | Provides SMTP MTA Strict Transport Security policy information. |

**Example URLs:**

```text
https://example.com/.well-known/security.txt
https://example.com/.well-known/change-password
https://example.com/.well-known/openid-configuration
https://example.com/.well-known/assetlinks.json
https://example.com/.well-known/mta-sts.txt
```

---

## 10. Web Crawling Tools (Creepy Crawlies)

### Common Crawling Tools

**1. Burp Suite Spider / Crawler**
- Discovers website content and links.
- Maps application structure.

**2. OWASP ZAP**
- Provides automated crawling.
- Discovers web pages and application resources.

**3. Scrapy**
- A Python framework for extracting information from websites.

Installation:

```bash
pip3 install scrapy
```

**4. Apache Nutch**
- An extensible and scalable web crawling framework.

**5. ReconSpider**
- A reconnaissance crawler that collects information from websites.

---

## 11. Automating Reconnaissance

### Why Automate Reconnaissance?

Automation helps make reconnaissance more efficient and organized.

**Benefits:**

1. **Efficiency:** Reduces repetitive manual work.
2. **Scalability:** Makes it easier to handle multiple targets.
3. **Consistency:** Helps maintain a repeatable workflow.
4. **Comprehensive Coverage:** Helps collect information from multiple sources.
5. **Integration:** Allows different reconnaissance tools to work together.

### Reconnaissance Frameworks and Tools

- FinalRecon
- Recon-ng
- theHarvester
- SpiderFoot
- OSINT Framework

### 11.1 FinalRecon

**Definition:** FinalRecon is an automated web reconnaissance tool that collects information about a target domain.

**Key Features:**

- HTTP Header Information.
- WHOIS Lookup.
- SSL Certificate Information.
- Web Crawling.
- Internal and External Link Discovery.
- Image Discovery.
- robots.txt Analysis.
- sitemap.xml Analysis.
- JavaScript Link Extraction.
- Wayback Machine Integration.
- DNS Enumeration.
- Subdomain Enumeration.
- Directory Enumeration.

---

## 12. Quick Revision

| Topic | Definition |
|---|---|
| WHOIS | Collecting domain registration information. |
| DNS Enumeration | Collecting DNS records and infrastructure information. |
| Subdomain Enumeration | Discovering subdomains associated with a domain. |
| Active Enumeration | Directly interacting with target infrastructure to discover information. |
| Passive Enumeration | Collecting information from external public sources. |
| DNS Zone Transfer | Transferring DNS records between DNS servers. |
| Virtual Host | Hosting multiple websites on a server using different hostnames, IPs, or ports. |
| Fingerprinting | Identifying technologies and software used by a web application. |
| Banner Grabbing | Collecting service information from server responses. |
| WAF | A security layer that filters and monitors web traffic. |
| Web Crawling | Automatically discovering pages and links on a website. |
| robots.txt | Provides crawling instructions to web crawlers. |
| .well-known | A standardized location for specific website resources. |
| Automation | Using tools and scripts to perform repetitive reconnaissance tasks. |

---

## 13. Important Learning Points

- Information Gathering is an important part of Web Reconnaissance.
- WHOIS helps identify domain registration details.
- DNS enumeration helps understand domain infrastructure.
- Subdomain enumeration helps discover additional web assets.
- Active and Passive enumeration use different discovery methods.
- Virtual Host enumeration can reveal websites hosted on the same server.
- Certificate Transparency logs are useful for passive subdomain discovery.
- Fingerprinting helps identify the target's technology stack.
- Web crawling helps map the application's structure.
- Automation makes reconnaissance more efficient and repeatable.

**Lab Practice:** Use these techniques only on HTB labs, CTF environments, or systems where you have explicit authorization to perform security testing.
