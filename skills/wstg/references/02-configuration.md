# Configuration & Deployment Testing — WSTG-CONF (01–11)

## CONF-01: Network/Infrastructure Configuration

### Test For
- Default installations with unnecessary services running
- Administrative interfaces accessible from internet (Tomcat Manager, phpMyAdmin)
- Unnecessary open ports
- Default SNMP community strings
- Missing network segmentation

### Commands
```bash
nmap -sC -sV -p- target.com
nmap --script http-default-accounts target.com
```

---

## CONF-02: Application Platform Configuration

### Test For
- Debug mode enabled in production
- Default error pages exposing framework/version
- Directory listing enabled
- Unnecessary HTTP methods (TRACE, PUT, DELETE)
- Server-side includes enabled unnecessarily
- Verbose error messages

### Checks
```bash
curl -s https://target.com/nonexistent_page_12345 | head -50  # default error page
curl -X TRACE https://target.com/
curl -X OPTIONS https://target.com/ -I
```

---

## CONF-03: File Extension Handling

### Test Upload/Access with Uncommon Extensions
```
.php5, .phtml, .pht, .phps    — PHP alternatives
.asp, .aspx, .ashx, .asmx     — ASP.NET
.jsp, .jspx, .jsw, .jsv       — Java
.shtml, .shtm                 — SSI
.cgi, .pl                     — CGI/Perl
.py                            — Python
.rb                            — Ruby
```

### Double Extension Bypass
```
shell.php.jpg
shell.php.png
shell.php%00.jpg   (null byte — older systems)
shell.php;.jpg     (IIS semicolon)
```

---

## CONF-04: Backup & Unreferenced Files

### Common Backup Patterns
```
/config.php.bak         /config.php~
/config.php.old         /config.php.orig
/config.php.save        /config.php.swp
/.config.php.swp        /config.php.1
/web.config.bak         /web.config.old
/backup.zip             /backup.tar.gz
/db_backup.sql          /dump.sql
/.git/                  /.svn/
/.env                   /.env.local
/.env.production        /.env.staging
/wp-config.php.bak      /settings.py.bak
```

### Git Exposure
```bash
curl -s https://target.com/.git/HEAD
curl -s https://target.com/.git/config
# If exposed, use git-dumper:
git-dumper https://target.com/.git/ ./dumped_repo
```

### Automated Discovery
```bash
ffuf -u https://target.com/FUZZ -w /path/to/SecLists/Discovery/Web-Content/common.txt -mc 200,301,302,403
feroxbuster -u https://target.com -w wordlist.txt -x php,bak,old,txt,zip
gobuster dir -u https://target.com -w wordlist.txt -x bak,old,env,sql,zip
```

---

## CONF-05: Admin Interfaces

### Common Admin Paths by Platform
**Generic:** `/admin`, `/administrator`, `/admin.php`, `/cpanel`, `/manager`, `/console`

**WordPress:** `/wp-admin/`, `/wp-login.php`
**PHP:** `/phpmyadmin/`, `/phpinfo.php`, `/adminer.php`
**Tomcat:** `:8080/manager/html`, `:8080/host-manager/html`
**WebLogic:** `:7001/console`
**Jenkins:** `:8080/`, `:8443/`
**JBoss:** `:8080/admin-console`, `:9990/console`
**Spring Boot:** `/actuator`, `/actuator/env`, `/actuator/health`

### Default Credentials to Test
Consult: CIRT.net default password database, SecLists default credentials

---

## CONF-06: HTTP Methods

### Test
```bash
nmap -p 443 --script http-methods target.com
curl -X OPTIONS https://target.com/ -I
curl -X PUT https://target.com/test.html -d "test"
curl -X TRACE https://target.com/ -I
```

### Method Override Headers
```
X-HTTP-Method-Override: PUT
X-Method-Override: PUT
X-HTTP-Method: DELETE
_method=PUT (as POST parameter)
```

### Access Control Bypass via Methods
If GET to `/admin` returns 403, try:
```bash
curl -X HEAD https://target.com/admin
curl -X POST https://target.com/admin
curl -X FOOBAR https://target.com/admin  # arbitrary methods
```

---

## CONF-07: HSTS

### Verify
```bash
curl -sI https://target.com | grep -i strict-transport
```
Check for: `max-age` (should be ≥31536000), `includeSubDomains`, `preload`

---

## CONF-08: RIA Cross-Domain Policy

### Check
```bash
curl -s https://target.com/crossdomain.xml
curl -s https://target.com/clientaccesspolicy.xml
```
Look for overly permissive: `<allow-access-from domain="*"/>`

---

## CONF-09: File Permissions

Test for world-readable sensitive files, writable web directories.

---

## CONF-10: Subdomain Takeover

### Identify Dangling DNS Records
```bash
subfinder -d target.com | httpx -status-code -title
# Look for NXDOMAIN or service error pages from:
# - AWS S3, CloudFront, Elastic Beanstalk
# - Heroku, GitHub Pages, Shopify
# - Azure, Fastly, Pantheon
```

### Indicators
- CNAME points to unclaimed resource
- Error pages like "NoSuchBucket", "There isn't a GitHub Pages site here"

### Tools
- subjack, can-i-take-over-xyz, nuclei subdomain takeover templates

---

## CONF-11: Cloud Storage

### Test Public Access
```bash
# AWS S3
aws s3 ls s3://target-bucket --no-sign-request
curl https://target-bucket.s3.amazonaws.com/

# Azure Blob
curl https://targetaccount.blob.core.windows.net/containername?restype=container&comp=list

# GCP
curl https://storage.googleapis.com/target-bucket/
```
