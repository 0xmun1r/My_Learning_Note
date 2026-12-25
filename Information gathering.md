# Information gathering start from here.

##  who is enumeration 
[  find out info for domain registry ]
 Tools: whois 

##  Digging DNS 
[ Finding DNS record information ]
Tools Use: dig, nslookup, host, dnsenum, fierce, dnsrecon, theHervester & Online DNS lookup service.

##  Subdomain Enumeration 
* Development and staging environment
* Hidden login portals
* Legacy Applications 
* Sensitive Information

There are two types of subdomain enumeration: 1. Active Subdomain Enumeration & 2. Passive Subdomain Enumeration.

1. Active Subdomain Enumeration
This involves directly interacting with the target domain's DNS servers to uncover subdomains. Like: DNS zone transfer, brute-force enumeration.

### Tools for bruteforce: ffuf, dnsenum, gobuster

2. Passive Subdomain Enumeration
This relies on external sources of information to discover subdomains without directly querying the target's DNS servers. resources from , Certificate Transparency (CT) logs, search engines, various online tools.

Tools Used for DNS 
 ### DNSEnum: The tool offers several key functions:

- DNS Record Enumeration
- Zone Transfer Attempts
- Subdomain Brute-Forcing
- Google Scraping
- Reverse Lookup
- WHOIS Lookups

``` 
dnsenum --enum inlanefreight.com -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt -r 
```

### DNS Zone Transfers

DNS Zone Transfer is the process of transferring DNS records from a primary DNS server to a secondary DNS server. If misconfigured, it can expose all DNS records and help security researchers discover subdomains and other infrastructure information.

**What we can get after a successful zone transfer**
- Subdomains: A complete list of subdomains
- IP Addresses
- Name Server Records

``` 
dig axfr @nsztm1.digi.ninja zonetransfer.me 
```


### Virtual Hosts

A Virtual Host allows multiple websites to run on a single web server or IP address using different hostnames.

There are three types of virtual hosting, 
1. Name-based Virtual Hosting
2. IP-Based Virtual Hosting
3. Port-Based Virtual Hosting

**Virtual Host Discovery Tools**
- gobuster
- feroxbuster
- ffuf

**VHost enumeration by gobuster**

```
gobuster vhost -u http://example.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt --append-domain
```

```
gobuster vhost -u http://154.57.164.76:40781/ -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt --append-domain --domain inlanefreight.htb
```

**Subdomain Finding using Certificate Transparency log**

 Tools Use : 
- crt.sh
- Censys

**crt.sh lookup**

```

curl -s "https://crt.sh/?q=facebook.com&output=json" | jq -r '.[]
 | select(.name_value | contains("dev")) | .name_value' | sort -u
```


### Fingerprinting

Fingerprinting serves as a cornerstone of web reconnaissance for several reasons:
- Targeted Attacks
- Identifying Misconfigurations
- Prioritising Targets
- Building a Comprehensive Profile

There are several techniques used for web server and technology fingerprinting:
- Banner Grabbing
- Analysing HTTP Headers
- Probing for Specific Responses
- Analysing Page Content

Tools Use for Fingerprinting
- wappalyzer
- builwith
- whatweb
- nmap
- netcraft
- wafw00f


 Banner Grabbing by cURL 
 ```
 curl -I inlanefreight.com
 ```
 
 Web Application Firewalls (WAF) detection by wafw00f
 ```
 wafw00f inlanefreight.com
 ```
 
 Vulnerability Assesment by Nito
 ```
 nikto -h inlanefreight.com -Tuning b
 ```
 
 ### Web Crawling 
 
 Web crawling gives us extracting valuable information
- Links (Internal and External)
- Comments
- Metadata
- Sensitive Files

 **robots.txt in Web Reconnaissance**
 - Uncovering Hidden Directories
 - Mapping Web Structure
 - Ditecting Crawler Traps : : Some websites intentionally include "honeypot" directories in robots.txt to lure malicious bots. Identifying such traps can provide insights into the target's security awareness and defensive measures.
 
 ### Web Recon and .well-known
 
 i.e, https://example.com/.well-known/openid-configuration
 
 .well-known URI suffix
 - security.txt
 - /.well-known/change-password
 - openid-configuration
 - assetlinks.json
 - mta-sts.txt
 
 ### Creepy Crawlies
 
 Tools Use in Crawling
 - Burp suite spider
 - OWASP ZAP
 - Scraapy ```pip3 install scrapy```
 - Apache Nutch
 - ReconSpider
 
### Automating Recon
Why Automating Reconnaissance need
- Efficiency
- Scalability
- Consistency
- Comprehensive Coverage
- Integration


Reconnaissance Frameworks
- FinalRecon
- Recon-ng
- theHarvester
- SpiderFoot
- OSINT Framework

**FinalRecon**
FinalRecon offers a wealth of recon information:
- Header Information
- Whois Lookup
- SSL Certificate Information
- Crawler
- Internal/External Links
- Images, robots.txt, sitemap.xml
- Links in JavaScript, Wayback Machine
- DNS Enumeration
- Subdomain Enumeration
- Directory Enumeration
- Wayback Machine
