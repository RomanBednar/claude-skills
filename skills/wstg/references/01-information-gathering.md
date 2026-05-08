# Information Gathering — WSTG-INFO (01–10)

## Table of Contents
- [INFO-01: Search Engine Recon](#info-01-search-engine-recon)
- [INFO-02: Fingerprint Web Server](#info-02-fingerprint-web-server)
- [INFO-03: Review Metafiles](#info-03-review-metafiles)
- [INFO-04: Enumerate Applications](#info-04-enumerate-applications)
- [INFO-05: Review Webpage Content](#info-05-review-webpage-content)
- [INFO-06: Identify Entry Points](#info-06-identify-entry-points)
- [INFO-07: Map Execution Paths](#info-07-map-execution-paths)
- [INFO-08: Fingerprint Framework](#info-08-fingerprint-framework)
- [INFO-09: Fingerprint Application](#info-09-fingerprint-application)
- [INFO-10: Map Architecture](#info-10-map-architecture)

---

## INFO-01: Search Engine Recon

### Google Dorks
```
site:target.com
site:target.com filetype:pdf
site:target.com filetype:doc|docx|xls|xlsx|ppt|pptx
site:target.com filetype:sql|db|log|bak|env
site:target.com intitle:"index of"
site:target.com inurl:admin
site:target.com inurl:login
site:target.com intext:"error" | "warning" | "exception"
site:target.com ext:php intitle:phpinfo "published by the PHP Group"
site:target.com inurl:wp-content | inurl:wp-includes
cache:target.com
```

### Other Search Engines
- **Shodan:** `hostname:target.com` — find internet-facing services, ports, banners
- **Censys:** certificate-based discovery
- **Wayback Machine:** historical snapshots reveal removed pages, old configs
- **GitHub/GitLab:** search for `target.com` in code, API keys, credentials
- **Pastebin/Ghostbin:** leaked credentials, config data
- **DuckDuckGo, Bing, Baidu:** different indexes may reveal different content

### Google Hacking Database Categories
- Footholds, Files with usernames, Sensitive directories, Web server detection
- Vulnerable files/servers, Error messages, Juicy info, Passwords, Shopping info

---

## INFO-02: Fingerprint Web Server

### Banner Grabbing
```bash
curl -I https://target.com
nmap -sV -p 80,443 target.com
openssl s_client -connect target.com:443 < /dev/null 2>/dev/null | head -20
echo -e "HEAD / HTTP/1.0\r\nHost: target.com\r\n\r\n" | nc target.com 80
```

### Response Header Analysis
- **Apache:** Date, Server, Last-Modified, ETag, Accept-Ranges, Content-Length, Connection, Content-Type
- **Nginx:** Server, Date, Content-Type (Server header first)
- **IIS:** Server, X-Powered-By, X-AspNet-Version

### Malformed Request Fingerprinting
Send invalid HTTP methods and observe error page format:
```bash
echo -e "INVALID / HTTP/1.1\r\nHost: target.com\r\n\r\n" | nc target.com 80
```
- Apache returns `400 Bad Request` with distinctive HTML
- Nginx returns `400 Bad Request` with different HTML structure
- IIS returns its own distinctive error format

### Tools
- Nmap `http-headers` script
- Netcraft online fingerprinting
- Wappalyzer browser extension

---

## INFO-03: Review Metafiles

### Files to Check
```
/robots.txt         — disallowed paths reveal hidden content
/sitemap.xml        — full site map
/.well-known/       — security.txt, openid-configuration
/humans.txt         — team info
/security.txt       — security contact info
/.well-known/security.txt
```

### HTML Meta Tags
```html
<META NAME="robots" CONTENT="noindex,nofollow">  <!-- hidden pages -->
<META NAME="author" CONTENT="...">
<META NAME="generator" CONTENT="WordPress 5.x">
```

---

## INFO-04: Enumerate Applications

### Subdomain Enumeration
```bash
subfinder -d target.com -o subdomains.txt
amass enum -d target.com
dnsrecon -d target.com -t brt
```

### Virtual Host Discovery
```bash
ffuf -w /path/to/vhosts.txt -u http://target.com -H "Host: FUZZ.target.com" -fs <default_size>
gobuster vhost -u http://target.com -w wordlist.txt
```

### Port Scanning
```bash
nmap -sC -sV -p- target.com
masscan target.com -p0-65535 --rate=1000
```

---

## INFO-05: Review Webpage Content

### What to Look For
- HTML comments: `<!-- TODO: remove before prod -->`, `<!-- debug: ... -->`
- JavaScript source: hardcoded API keys, endpoints, secrets
- Hidden form fields: `<input type="hidden" name="debug" value="true">`
- Client-side validation logic (business rules exposed)
- Error messages with stack traces or internal paths
- Links to internal/staging environments
- Email addresses and developer names

### Commands
```bash
curl -s https://target.com | grep -i "<!--"
curl -s https://target.com | grep -iE "(api[_-]?key|secret|password|token)"
```

---

## INFO-06: Identify Entry Points

### Map All Inputs
- **URL parameters:** `?id=1&action=view`
- **POST body:** form fields, JSON payloads
- **HTTP headers:** Cookie, Referer, User-Agent, X-Forwarded-For, Accept-Language
- **File uploads:** multipart/form-data
- **API endpoints:** REST paths, GraphQL queries
- **WebSocket messages**
- **Hidden parameters:** use tools like Arjun, ParamSpider

### Tools
```bash
arjun -u https://target.com/endpoint   # hidden parameter discovery
paramspider -d target.com               # parameter URLs from archives
```

---

## INFO-07: Map Execution Paths

Use Burp Spider or ZAP Spider to crawl the application. Manually explore:
- All user roles and their accessible functions
- Multi-step workflows (registration, checkout, password reset)
- File upload and download paths
- API documentation (Swagger/OpenAPI)

---

## INFO-08: Fingerprint Framework

### Common Framework Indicators
| Framework | Indicators |
|-----------|------------|
| WordPress | `/wp-admin/`, `/wp-content/`, `wp-login.php`, `X-Pingback` header |
| Drupal | `/CHANGELOG.txt`, `/core/misc/drupal.js`, `X-Generator: Drupal` |
| Django | `csrfmiddlewaretoken`, Django error pages |
| Rails | `X-Runtime`, `_session_id` cookie, `authenticity_token` |
| Laravel | `XSRF-TOKEN` cookie, `laravel_session` cookie |
| ASP.NET | `__VIEWSTATE`, `__EVENTVALIDATION`, `.aspx` extensions |
| Spring | `JSESSIONID`, `/actuator/`, spring-specific error pages |
| Express/Node | `X-Powered-By: Express`, `connect.sid` cookie |

### Tools
- Wappalyzer, BuiltWith, WhatWeb
```bash
whatweb target.com
```

---

## INFO-09: Fingerprint Application

Check for version-identifying files:
```
/CHANGELOG.md
/VERSION
/package.json
/composer.json
/Gemfile.lock
/readme.html (WordPress)
```

---

## INFO-10: Map Architecture

### Identify Components
- **WAF:** ModSecurity, Cloudflare, AWS WAF — test with `wafw00f target.com`
- **CDN:** Cloudflare, Akamai, Fastly — check DNS, response headers
- **Load Balancer:** varying `Server` headers, `X-Backend-Server` leaks
- **Reverse Proxy:** `X-Forwarded-For`, `Via` headers
- **Backend Services:** database type (error messages), message queues, caches
- **Third-party integrations:** payment gateways, SSO providers, analytics

```bash
wafw00f https://target.com
```
