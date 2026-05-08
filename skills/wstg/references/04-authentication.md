# Authentication Testing — WSTG-ATHN (01–10)

## ATHN-01: Credentials over Encrypted Channel

### Test
- Login form served over HTTPS?
- Form POSTs to HTTPS endpoint?
- No mixed content on login page?
- API endpoints use HTTPS for auth?
- Mobile app uses certificate pinning?

```bash
curl -v http://target.com/login 2>&1 | grep -i "location:"  # should redirect to HTTPS
```

---

## ATHN-02: Default Credentials

### Common Defaults to Test
```
admin:admin          admin:password       admin:123456
administrator:admin  root:root            root:toor
test:test            guest:guest          user:user
admin:changeme       tomcat:tomcat        manager:manager
admin:admin123       sa:sa (SQL Server)   postgres:postgres
```

### Resources
- CIRT.net Default Passwords: https://cirt.net/passwords
- SecLists default credentials: `SecLists/Passwords/Default-Credentials/`
- Google: `"default password" <product name>`

### Platform-Specific
| Platform | Default Creds |
|----------|---------------|
| Tomcat | tomcat:tomcat, admin:admin, manager:manager |
| WordPress | admin:admin (check during install) |
| phpMyAdmin | root:(empty), root:root |
| Jenkins | admin:admin (pre-2.x) |
| MongoDB | No auth by default |
| Redis | No auth by default |
| Elasticsearch | No auth by default (pre-8.x) |

---

## ATHN-03: Weak Lockout Mechanism

### Test Procedure
1. Attempt 3 incorrect logins → try correct password (should succeed)
2. Attempt 5 incorrect logins → try correct password
3. Attempt 10 incorrect logins → check if locked
4. If locked, test lockout duration (5, 10, 15, 30 min)
5. Does lockout apply to all accounts or per-IP?
6. Can lockout be used for DoS (lock out admin)?

### CAPTCHA Bypass Techniques
1. Submit without CAPTCHA field
2. Submit with empty CAPTCHA
3. Reuse previous CAPTCHA solution
4. Check if CAPTCHA is validated server-side
5. Check alt-text or filename of CAPTCHA image
6. Test if clearing cookies resets CAPTCHA requirement
7. Check for API endpoints without CAPTCHA
8. OCR tools: Tesseract, anti-captcha services

---

## ATHN-04: Authentication Bypass

### Forced Browsing
Access protected pages directly without logging in:
```
/admin/dashboard
/api/v1/users
/internal/config
```

### Parameter Tampering
```
# Cookie manipulation
Cookie: isAdmin=true; role=admin

# URL parameter
?authenticated=yes&role=admin

# POST body
{"username":"admin","password":"anything","admin":true}

# Hidden field modification
<input type="hidden" name="admin" value="yes">
```

### Session ID Prediction
- Collect multiple session IDs
- Analyze for sequential patterns or predictable elements
- Tools: Burp Sequencer for entropy analysis

### SQL Injection in Login
```
Username: admin'--
Username: ' OR '1'='1'--
Username: admin' OR 1=1--
Password: ' OR '1'='1
```

### JWT Attacks (if applicable)
```
# Change algorithm to none
{"alg":"none","typ":"JWT"}

# Change algorithm from RS256 to HS256
# Brute-force weak secrets
# Key confusion attacks
```

---

## ATHN-05: Remember Password / Stay Logged In

### Test
- What does "Remember Me" store? (token vs credentials)
- Is the remember-me token predictable?
- Does it expire?
- Can it be stolen via XSS?
- Is it invalidated on password change?

---

## ATHN-06: Browser Cache Weakness

### Test
- After logout, press Back button — is sensitive data visible?
- Check response headers for caching directives:
```bash
curl -sI https://target.com/account | grep -iE "(cache-control|pragma|expires)"
```
- Required: `Cache-Control: no-cache, no-store, must-revalidate`
- Check browser cache directories for stored sensitive pages

---

## ATHN-07: Weak Password Policy

### Test
- Minimum length (should be ≥8, ideally ≥12)
- Complexity requirements (upper, lower, digit, special)
- Maximum length (should allow at least 64+ chars)
- Common password rejection (password123, qwerty)
- Password history (prevent reuse of last N passwords)
- Passphrases allowed?

### Test Payloads
```
a           (too short)
aaaaaaa     (no complexity)
password    (common password)
Password1   (meets basic rules but common)
P@ssw0rd    (common pattern)
<very long string 1000+ chars>  (test max length)
```

---

## ATHN-08: Weak Security Questions

### Test
- Are questions guessable? (mother's maiden name, pet name)
- Can answers be found via OSINT?
- Is there a limited question set?
- Can you brute-force answers?
- Are answers case-sensitive?

---

## ATHN-09: Password Change/Reset

### Password Change
- Can change without providing old password?
- Is the old password verified server-side?
- CSRF protection on change form?

### Password Reset
- Is the reset token predictable?
- Token expiration time? (should be short, ~15-60 min)
- Is the token single-use?
- Can the reset link be reused?
- Host header injection for link poisoning:
```
POST /password-reset HTTP/1.1
Host: evil.com
...
email=victim@target.com
```
- Token entropy analysis with Burp Sequencer

---

## ATHN-10: Alternative Authentication Channels

### Test
- Is mobile API authentication as strong as web?
- Legacy API endpoints with weaker auth?
- SSO bypass — can you authenticate directly?
- Different auth mechanisms for different channels?
- OAuth/OIDC implementation flaws
