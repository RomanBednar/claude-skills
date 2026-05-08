---
name: wstg
description: "OWASP Web Security Testing Guide (WSTG) v4.2 — comprehensive web application penetration testing methodology covering all 91 test cases across 12 categories: information gathering, configuration testing, identity management, authentication, authorization, session management, input validation (XSS, SQLi, SSTI, SSRF, command injection, etc.), error handling, cryptography, business logic, client-side testing, and API security. Use this skill whenever performing web security assessments, penetration tests, bug bounty hunting, vulnerability scanning, security audits, or when asked about web application security testing techniques, OWASP methodology, or how to find specific vulnerability classes. Also use when writing security test plans, conducting threat modeling for web apps, or reviewing web application security posture. Triggers on: pentest, penetration test, security test, vulnerability assessment, bug bounty, web hacking, OWASP, WSTG, XSS, SQL injection, CSRF, SSRF, SSTI, authentication bypass, authorization bypass, session hijacking, clickjacking, security audit, find vulnerabilities, security review of web app, hack, exploit, injection."
---

# OWASP Web Security Testing Guide (WSTG) v4.2

A systematic methodology for web application security testing based on the OWASP WSTG v4.2 (91 test cases, 12 categories). This skill provides the complete testing framework, techniques, tools, and payloads needed to conduct thorough web application penetration tests.

## Authorization Context

This skill is for **authorized security testing only**: penetration testing engagements with written scope, bug bounty programs with defined rules, CTF challenges, security research on owned systems, or defensive security assessments. Always verify you have explicit authorization before testing any target.

## How to Use This Skill

1. **Determine scope and approach** — identify the target, testing type (black/gray/white box), and which categories apply
2. **Follow the testing phases in order** — information gathering first, then work through relevant categories
3. **Read the detailed reference file** for each category you're testing — they contain specific techniques, payloads, and tools
4. **Document findings** using the reporting format in this guide

Reference files are in `references/` — read the relevant one when you reach that testing phase.

## Testing Methodology Overview

Testing is split into **passive** (observation, no direct attacks) and **active** (probing, exploitation) phases.

### Phase 1: Information Gathering (WSTG-INFO)
**Goal:** Map the attack surface before testing.

| ID | Test | Quick Technique |
|----|------|-----------------|
| INFO-01 | Search engine recon | Google dorks: `site:target.com filetype:pdf`, `intitle:"index of"`, Shodan, Wayback Machine |
| INFO-02 | Fingerprint web server | Banner grab via `curl -I`, response header ordering, error page analysis |
| INFO-03 | Review metafiles | Check `/robots.txt`, `/sitemap.xml`, `/.well-known/`, `<META>` tags |
| INFO-04 | Enumerate apps on server | Subdomain enum, vhost discovery, port scanning for web services |
| INFO-05 | Review webpage content | HTML comments, JS source, hidden fields, API keys in client code |
| INFO-06 | Identify entry points | Map all parameters (GET/POST/cookies/headers), file uploads, APIs |
| INFO-07 | Map execution paths | Spider the app, identify user roles and access levels, map workflows |
| INFO-08 | Fingerprint framework | X-Powered-By headers, default cookies, known file paths, error pages |
| INFO-09 | Fingerprint application | Version-specific behaviors, changelog files, admin panels |
| INFO-10 | Map architecture | Identify WAF, CDN, load balancers, reverse proxies, backend services |

**Read:** `references/01-information-gathering.md` for detailed techniques and tools.

### Phase 2: Configuration & Deployment (WSTG-CONF)
**Goal:** Find misconfigurations in infrastructure and deployment.

| ID | Test | Quick Technique |
|----|------|-----------------|
| CONF-01 | Network/infra config | Default configs, unnecessary services, open ports, admin interfaces |
| CONF-02 | App platform config | Default error pages, debug modes, unnecessary HTTP methods |
| CONF-03 | File extension handling | Upload `.php5`, `.phtml`, `.shtml`; test MIME type handling |
| CONF-04 | Backup/unreferenced files | Probe for `.bak`, `.old`, `.swp`, `~`, `.git/`, `.svn/`, `.env` |
| CONF-05 | Admin interfaces | Brute-force `/admin`, `/manager`, `/console`; check alt ports |
| CONF-06 | HTTP methods | Test PUT, DELETE, TRACE, CONNECT; check method override headers |
| CONF-07 | HSTS | Verify Strict-Transport-Security header, includeSubDomains, preload |
| CONF-08 | RIA cross-domain policy | Check `crossdomain.xml`, `clientaccesspolicy.xml` for overly permissive rules |
| CONF-09 | File permissions | World-readable configs, writable web directories |
| CONF-10 | Subdomain takeover | Dangling CNAMEs to decommissioned services (S3, Heroku, GitHub Pages) |
| CONF-11 | Cloud storage | Public S3 buckets, Azure blobs, GCP storage with misconfigured ACLs |

**Read:** `references/02-configuration.md`

### Phase 3: Identity Management (WSTG-IDNT)
**Goal:** Test user identity lifecycle and account controls.

| ID | Test | Quick Technique |
|----|------|-----------------|
| IDNT-01 | Role definitions | Map all roles, test role boundary enforcement |
| IDNT-02 | User registration | Register with special chars, existing usernames, SQL injection in fields |
| IDNT-03 | Account provisioning | Test account creation workflow, default permissions assigned |
| IDNT-04 | Account enumeration | Diff error messages (login, registration, password reset), timing attacks |
| IDNT-05 | Username policy | Test username format requirements, predictable patterns |

**Read:** `references/03-identity-management.md`

### Phase 4: Authentication (WSTG-ATHN)
**Goal:** Break or bypass authentication mechanisms.

| ID | Test | Quick Technique |
|----|------|-----------------|
| ATHN-01 | Encrypted channel | Verify credentials only sent over HTTPS, no mixed content |
| ATHN-02 | Default credentials | Test admin:admin, test common defaults per platform, check `CIRT.net` |
| ATHN-03 | Weak lockout | Test threshold (3-10 attempts), lockout duration, CAPTCHA bypass |
| ATHN-04 | Auth bypass | Forced browsing, parameter tampering (`admin=true`), session ID prediction |
| ATHN-05 | Remember password | Check token storage, cookie security, session lifetime |
| ATHN-06 | Browser cache | Verify `Cache-Control: no-store`, test Back button after logout |
| ATHN-07 | Password policy | Test minimum length, complexity, common password rejection |
| ATHN-08 | Security questions | Test guessability, brute-forceability, enumeration via questions |
| ATHN-09 | Password change/reset | Test without old password, predictable reset tokens, token expiry |
| ATHN-10 | Alternative channels | Test mobile API, legacy endpoints, SSO for weaker auth |

**Read:** `references/04-authentication.md`

### Phase 5: Authorization (WSTG-ATHZ)
**Goal:** Bypass access controls and escalate privileges.

| ID | Test | Quick Technique |
|----|------|-----------------|
| ATHZ-01 | Directory traversal/LFI | `../../../etc/passwd`, path encoding, null bytes, OS-specific paths |
| ATHZ-02 | Authorization bypass | Access other users' resources, test horizontal/vertical escalation |
| ATHZ-03 | Privilege escalation | Modify role parameters, access admin functions as regular user |
| ATHZ-04 | IDOR | Change IDs in URLs/params (`?user_id=2`), test UUID guessability |

**Read:** `references/05-authorization.md`

### Phase 6: Session Management (WSTG-SESS)
**Goal:** Attack session handling mechanisms.

| ID | Test | Quick Technique |
|----|------|-----------------|
| SESS-01 | Session schema | Analyze token entropy, randomness, cookie attributes |
| SESS-02 | Cookie attributes | Check Secure, HttpOnly, SameSite, Path, Domain flags |
| SESS-03 | Session fixation | Set session ID before auth, check if new ID issued on login |
| SESS-04 | Exposed session vars | Session ID in URL, referrer header, logs |
| SESS-05 | CSRF | Test state-changing ops without CSRF token, token reuse, SameSite bypass |
| SESS-06 | Logout | Verify session invalidation server-side, test token reuse after logout |
| SESS-07 | Session timeout | Test idle and absolute timeouts, verify server-side enforcement |
| SESS-08 | Session puzzling | Session variable overloading across different app functions |
| SESS-09 | Session hijacking | Cookie theft via XSS, network sniffing, HSTS bypass |

**Read:** `references/06-session-management.md`

### Phase 7: Input Validation (WSTG-INPV) — THE MOST CRITICAL CATEGORY
**Goal:** Find injection vulnerabilities across all input vectors.

| ID | Test | Quick Technique |
|----|------|-----------------|
| INPV-01 | Reflected XSS | `<script>alert(1)</script>`, event handlers, SVG, encoding bypasses |
| INPV-02 | Stored XSS | Inject in profiles, comments, filenames — trigger on other users |
| INPV-03 | HTTP verb tampering | Override verb with `X-HTTP-Method-Override`, `_method` param |
| INPV-04 | HTTP param pollution | Duplicate params: `?id=1&id=2`, test backend param precedence |
| INPV-05 | SQL injection | `' OR 1=1--`, UNION SELECT, blind boolean/time-based, out-of-band |
| INPV-06 | LDAP injection | `*)(uid=*))(|(uid=*`, test LDAP filter syntax |
| INPV-07 | XML injection | XXE: `<!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>` |
| INPV-08 | SSI injection | `<!--#exec cmd="id"-->` |
| INPV-09 | XPath injection | `' or '1'='1` in XPath queries |
| INPV-10 | IMAP/SMTP injection | CRLF in email headers/parameters |
| INPV-11 | Code injection | `; system('id');`, eval() exploitation, LFI/RFI |
| INPV-12 | Command injection | `; id`, `| whoami`, `` `id` ``, `$(id)` |
| INPV-13 | Format string | `%s%s%s%s%s`, `%x.%x.%x` |
| INPV-14 | Incubated vuln | Stored payloads triggered later (log injection, batch processing) |
| INPV-15 | HTTP splitting/smuggling | CRLF injection: `%0d%0a`, request smuggling via CL/TE mismatch |
| INPV-16 | HTTP incoming requests | Server-side parameter injection, verb tunneling |
| INPV-17 | Host header injection | Modify Host header for password reset poisoning, cache poisoning |
| INPV-18 | SSTI | `{{7*7}}`, `${7*7}`, `<%= 7*7 %>` — test template engines (Jinja2, Twig, Freemarker) |
| INPV-19 | SSRF | `http://169.254.169.254/latest/meta-data/`, `http://127.0.0.1`, DNS rebinding |

**Read:** `references/07-input-validation.md` — contains extensive payloads and DB-specific SQLi techniques.

### Phase 8: Error Handling (WSTG-ERRH)
| ID | Test | Quick Technique |
|----|------|-----------------|
| ERRH-01 | Improper error handling | Trigger errors with malformed input, check for verbose error messages |
| ERRH-02 | Stack traces | Cause exceptions, look for framework/code paths in responses |

**Read:** `references/08-error-handling.md`

### Phase 9: Cryptography (WSTG-CRYP)
| ID | Test | Quick Technique |
|----|------|-----------------|
| CRYP-01 | Weak TLS | Test with `testssl.sh`, `sslyze`; check for SSLv3, weak ciphers, expired certs |
| CRYP-02 | Padding oracle | Test CBC padding: change last byte of ciphertext, observe error differences |
| CRYP-03 | Unencrypted channels | Find sensitive data over HTTP, mixed content issues |
| CRYP-04 | Weak encryption | Identify weak algorithms (MD5, SHA1, DES, RC4), insecure key storage |

**Read:** `references/09-cryptography.md`

### Phase 10: Business Logic (WSTG-BUSL)
| ID | Test | Quick Technique |
|----|------|-----------------|
| BUSL-00 | Intro to business logic | Understand the application's business rules and intended workflow |
| BUSL-01 | Data validation | Bypass client-side validation, test boundary values, negative numbers |
| BUSL-02 | Forge requests | Replay/modify legitimate requests, skip steps in workflows |
| BUSL-03 | Integrity checks | Tamper with prices, quantities, checksums in transit |
| BUSL-04 | Process timing | Race conditions, TOCTOU bugs, concurrent request manipulation |
| BUSL-05 | Function use limits | Bypass rate limits, exceed quotas, abuse free trials |
| BUSL-06 | Workflow circumvention | Skip payment, bypass email verification, jump checkout steps |
| BUSL-07 | App misuse defenses | Detect and test rate limiting, WAF rules, abuse prevention |
| BUSL-08 | Unexpected file types | Upload `.exe`, `.svg`, `.html` where only images expected |
| BUSL-09 | Malicious file upload | Web shells, polyglot files, oversized files, path traversal in filename |

**Read:** `references/10-business-logic.md`

### Phase 11: Client-Side Testing (WSTG-CLNT)
| ID | Test | Quick Technique |
|----|------|-----------------|
| CLNT-01 | DOM-based XSS | Find sources (location.hash, document.referrer) flowing to sinks (innerHTML, eval) |
| CLNT-02 | JS execution | Identify `eval()`, `setTimeout()`, `Function()` with user input |
| CLNT-03 | HTML injection | Inject HTML without script execution, phishing via injected content |
| CLNT-04 | Client-side redirect | Open redirect via `window.location`, `document.location` |
| CLNT-05 | CSS injection | `expression()`, `url()`, data exfiltration via CSS selectors |
| CLNT-06 | Resource manipulation | Client-side control of loaded resources (script src, iframe src) |
| CLNT-07 | CORS misconfiguration | Test `Access-Control-Allow-Origin: *`, reflected origin, null origin |
| CLNT-08 | Cross-site flashing | Flash-based XSS (legacy) |
| CLNT-09 | Clickjacking | Missing `X-Frame-Options` / CSP `frame-ancestors`, UI redress attacks |
| CLNT-10 | WebSockets | Test for auth on WS connections, injection in WS messages |
| CLNT-11 | Web messaging | `postMessage()` origin validation, message handler injection |
| CLNT-12 | Browser storage | Sensitive data in localStorage/sessionStorage/IndexedDB |
| CLNT-13 | XSSI | Cross-site script inclusion via `<script src>` to authenticated endpoints |

**Read:** `references/11-client-side.md`

### Phase 12: API Testing (WSTG-APIT)
| ID | Test | Quick Technique |
|----|------|-----------------|
| APIT-01 | GraphQL | Introspection query, query depth/complexity DoS, batching attacks, injection in variables |

**Read:** `references/12-api-testing.md`

## Reporting Findings

Structure each finding with:
1. **Title** and **WSTG ID** (e.g., WSTG-INPV-05 SQL Injection)
2. **Severity** — Critical / High / Medium / Low / Informational
3. **Description** — what the vulnerability is
4. **Proof of Concept** — exact steps to reproduce, including requests/responses
5. **Impact** — what an attacker could achieve
6. **Remediation** — specific fix recommendations
7. **CVSS score** (if required by engagement)

## Essential Tools

| Category | Tools |
|----------|-------|
| Proxy/Scanner | Burp Suite, OWASP ZAP, Caido |
| Recon | Nmap, subfinder, amass, httpx, nuclei |
| SQLi | sqlmap |
| XSS | dalfox, XSStrike |
| Fuzzing | ffuf, wfuzz, gobuster, feroxbuster |
| SSL/TLS | testssl.sh, sslyze |
| Exploitation | Metasploit, custom scripts |
| Wordlists | SecLists, FuzzDB, PayloadsAllTheThings |

## Priority-Based Testing Strategy

When time is limited, prioritize in this order:
1. **Authentication & Authorization** — highest impact if broken
2. **Input validation** — SQLi, XSS, SSRF, SSTI, command injection
3. **Session management** — CSRF, session fixation, weak tokens
4. **Business logic** — workflow bypass, privilege escalation
5. **Configuration** — exposed admin panels, backup files, debug modes
6. **Client-side** — DOM XSS, CORS, clickjacking
7. **Cryptography** — weak TLS, sensitive data in transit
8. **Information gathering** — always first, informs all other phases
