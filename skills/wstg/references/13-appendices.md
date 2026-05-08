# Appendices — Tools, Fuzz Vectors, Encoded Injection, DevTools

## Appendix A: Testing Tools

### Proxy & Scanner Tools
| Tool | Purpose |
|------|---------|
| OWASP ZAP | Free integrated proxy/scanner |
| Burp Suite | Industry-standard proxy/scanner |
| Caido | Modern alternative to Burp |
| w3af | Web attack and audit framework |

### Recon Tools
| Tool | Purpose |
|------|---------|
| Nmap | Network/port/service scanning |
| subfinder | Subdomain enumeration |
| amass | Attack surface mapping |
| httpx | HTTP probing |
| nuclei | Template-based vulnerability scanner |
| whatweb | Web technology fingerprinting |
| wafw00f | WAF detection |

### Vulnerability-Specific Tools
| Tool | Purpose |
|------|---------|
| sqlmap | Automated SQL injection |
| dalfox | XSS scanner |
| XSStrike | XSS detection |
| tplmap | SSTI exploitation |
| commix | Command injection |
| SSRFmap | SSRF exploitation |
| Gopherus | Gopher payload generation |
| padbuster | Padding oracle exploitation |
| testssl.sh | TLS/SSL testing |
| sslyze | SSL/TLS analysis |

### Fuzzing & Discovery
| Tool | Purpose |
|------|---------|
| ffuf | Fast web fuzzer |
| wfuzz | Web application fuzzer |
| gobuster | Directory/file brute-force |
| feroxbuster | Recursive content discovery |
| dirb | Web content scanner |
| arjun | Hidden parameter discovery |

### Password & Brute Force
| Tool | Purpose |
|------|---------|
| Hydra | Remote brute-force |
| Patator | Multi-protocol brute-force |
| John the Ripper | Password cracker |
| Hashcat | GPU password cracker |

### Exploitation Frameworks
| Tool | Purpose |
|------|---------|
| Metasploit | Exploitation framework |
| Burp Intruder | Automated request manipulation |

### Browser Extensions
| Extension | Purpose |
|-----------|---------|
| Wappalyzer | Technology detection |
| Cookie Editor | Cookie manipulation |
| FoxyProxy | Proxy switching |
| User-Agent Switcher | UA manipulation |

### Linux Distributions for Testing
- Kali Linux (most popular)
- Parrot Security OS
- BlackArch
- Pentoo

---

## Appendix B: Fuzz Vector Sources

### XSS Payloads
- PortSwigger XSS cheat sheet: https://portswigger.net/web-security/cross-site-scripting/cheat-sheet
- AwesomeXSS collection
- PayloadsAllTheThings XSS section

### General Fuzzing
- **SecLists** (Daniel Miessler) — the go-to wordlist collection
  - Discovery/Web-Content
  - Fuzzing
  - Passwords
  - Payloads
- **FuzzDB** — comprehensive attack patterns
- **PayloadsAllTheThings** — payload collection by vulnerability type
- **Big List of Naughty Strings** — strings known to cause issues
- **Bo0oM Fuzz List** — combined fuzzing lists

### Specialized
- Open Redirect payloads collection
- EdOverflow Bug Bounty Cheat Sheet

---

## Appendix C: Encoded Injection

### Encoding Types for Filter Bypass

**URL Encoding:**
```
< → %3C        > → %3E
" → %22        ' → %27
/ → %2F        \ → %5C
```

**Double URL Encoding:**
```
< → %253C      > → %253E
" → %2522      ' → %2527
```

**HTML Entity Encoding:**
```
< → &lt;       > → &gt;
" → &quot;     ' → &#x27;
/ → &#x2F;
```

**HTML Numeric Encoding:**
```
< → &#60;      > → &#62;
" → &#34;      ' → &#39;
```

**JavaScript Encoding:**
```javascript
alert(1)  →  alert(1)
alert(1)  →  String.fromCharCode(97,108,101,114,116)(49)
```

**UTF-7 Encoding (legacy browsers):**
```
+ADw-script+AD4-alert(1)+ADw-/script+AD4-
```

**Multi-byte/Overlong UTF-8:**
```
/ → %c0%af   (overlong encoding)
< → %c0%bc   (overlong encoding)
```

**Base64:**
```
PHNjcmlwdD5hbGVydCgxKTwvc2NyaXB0Pg==  →  <script>alert(1)</script>

Usage: data:text/html;base64,PHNjcmlwdD5hbGVydCgxKTwvc2NyaXB0Pg==
```

### Encoding Chain Strategy
1. Try unencoded payload first
2. URL-encode special characters
3. Double URL-encode
4. HTML entity encode
5. Mix encoding types
6. Try Unicode/overlong encodings
7. Try multi-byte character injection

---

## Appendix D: Leveraging DevTools

### Network Panel
- Inspect all requests/responses
- Check for sensitive data in headers, cookies, response bodies
- Identify API endpoints and parameters
- Monitor WebSocket frames
- Check for mixed content (HTTP on HTTPS page)

### Console
- Execute JavaScript to inspect storage, cookies, DOM
- Look for error messages revealing internal info
- Test for DOM XSS by setting sources

### Application/Storage Panel
- Inspect cookies (flags: Secure, HttpOnly, SameSite)
- Review localStorage and sessionStorage contents
- Examine IndexedDB databases
- Check Service Workers and cache storage

### Elements/Inspector Panel
- Find hidden form fields
- Identify disabled buttons (re-enable via DOM)
- Review inline event handlers
- Check for commented-out code

### Sources/Debugger Panel
- Set breakpoints on sensitive functions
- Trace data flow from sources to sinks (DOM XSS)
- Inspect JavaScript source maps (may reveal original source)
- Find hardcoded secrets in JS bundles

### DevTools Capabilities by Browser
| Feature | Chrome | Firefox | Safari | Edge |
|---------|--------|---------|--------|------|
| Network interception | Yes | Yes | Yes | Yes |
| Storage inspection | Yes | Yes | Yes | Yes |
| JS debugging | Yes | Yes | Yes | Yes |
| Performance profiling | Yes | Yes | Yes | Yes |
| WebSocket inspection | Yes | Yes | Limited | Yes |
| Service worker debug | Yes | Yes | Yes | Yes |
