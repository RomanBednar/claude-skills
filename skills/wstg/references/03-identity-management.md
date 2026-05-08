# Identity Management Testing — WSTG-IDNT (01–05)

## IDNT-01: Role Definitions

### Test
- Map all user roles (anonymous, user, moderator, admin, superadmin)
- Document permissions per role
- Test accessing functions of higher-privileged roles
- Verify role separation is enforced server-side, not just via UI

### Methodology
1. Create accounts at each privilege level
2. Map accessible endpoints per role
3. Compare: try accessing Role B's endpoints with Role A's session

---

## IDNT-02: User Registration

### Test For
- Can register with existing username? (account takeover)
- SQL injection in registration fields
- XSS in username/profile fields (stored XSS)
- Email validation bypass
- Registration with special characters: `admin'--`, `admin@target.com`
- Rate limiting on registration endpoint
- Can register with privileged role names? (`admin`, `root`)
- Username length limits and truncation attacks

### Payloads
```
admin'--
admin' OR '1'='1
<script>alert(1)</script>
admin@target.com (if target uses email as username)
ADMIN (case sensitivity test)
admin (with trailing space)
```

---

## IDNT-03: Account Provisioning

### Test
- How are new accounts provisioned? (self-service, admin-created, SSO)
- What default permissions are assigned?
- Can provisioning be automated/abused?
- Is there approval workflow? Can it be bypassed?
- Test bulk account creation for abuse

---

## IDNT-04: Account Enumeration

### Techniques
**Login page:** Compare responses for valid vs invalid usernames
```
Valid user + wrong password → "Invalid password"
Invalid user + wrong password → "User does not exist"
```
This difference confirms user existence.

**Registration page:** "This email is already registered"
**Password reset:** "Email sent" vs "No account found"
**Timing attack:** Valid username takes longer to process (hash comparison)

### Timing-Based Enumeration
```bash
# Measure response time for known-valid vs invalid users
time curl -s -o /dev/null -X POST https://target.com/login -d "user=admin&pass=wrong"
time curl -s -o /dev/null -X POST https://target.com/login -d "user=nonexistent123&pass=wrong"
```

### Tools
- Burp Intruder (compare response length/time)
- Custom scripts with precise timing

### Remediation Check
All error messages should be identical: "Invalid credentials"

---

## IDNT-05: Username Policy

### Test
- Minimum/maximum length enforcement
- Allowed characters
- Predictable patterns (sequential IDs, email-based)
- Case sensitivity handling
- Unicode/homoglyph attacks: `аdmin` (Cyrillic 'а' vs Latin 'a')
