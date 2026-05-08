# Session Management Testing — WSTG-SESS (01–09)

## SESS-01: Session Management Schema

### Analyze Session Tokens
- Collect multiple tokens, analyze with Burp Sequencer
- Check entropy (should be high — unpredictable)
- Check token length (should be ≥128 bits)
- Look for patterns: timestamps, sequential parts, user-derived data

### Cookie Attributes to Check
```
Set-Cookie: session=abc123; Secure; HttpOnly; SameSite=Strict; Path=/; Domain=.target.com; Max-Age=3600
```

---

## SESS-02: Cookie Attributes

| Attribute | Required | Purpose |
|-----------|----------|---------|
| Secure | Yes | Only sent over HTTPS |
| HttpOnly | Yes | Not accessible via JavaScript (XSS mitigation) |
| SameSite | Yes | CSRF protection (Strict or Lax) |
| Path | Recommended | Scope to specific paths |
| Domain | Careful | Avoid overly broad (`.example.com` shares with subdomains) |
| Max-Age/Expires | Recommended | Session lifetime |

### Test
```bash
curl -sI https://target.com/login -X POST -d "user=test&pass=test" | grep -i set-cookie
```

---

## SESS-03: Session Fixation

### Test
1. Get a session ID before authenticating
2. Authenticate using that session ID
3. Check if the session ID changes after login
4. If it doesn't change → session fixation vulnerability

### Attack Scenario
```
Attacker gets: JSESSIONID=ATTACKERKNOWNID
Attacker tricks victim into using: https://target.com/login;jsessionid=ATTACKERKNOWNID
Victim logs in → session ID unchanged → attacker can use same ID
```

---

## SESS-04: Exposed Session Variables

### Check For
- Session ID in URL (GET parameter) — leaked in Referer header, bookmarks, logs
- Session ID in error messages
- Session ID in hidden form fields
- Predictable session variable values

---

## SESS-05: CSRF

### Testing Steps
1. Identify state-changing requests (POST/PUT/DELETE)
2. Check for CSRF token in request
3. If present, test:
   - Remove the token entirely
   - Use an empty token
   - Use a token from another session
   - Use a token from another user
   - Modify one character of the token
   - Reuse an old token
4. Check SameSite cookie attribute

### CSRF PoC Template
```html
<html>
<body>
<form action="https://target.com/transfer" method="POST">
  <input type="hidden" name="to" value="attacker"/>
  <input type="hidden" name="amount" value="10000"/>
</form>
<script>document.forms[0].submit();</script>
</body>
</html>
```

### JSON CSRF
```html
<form action="https://target.com/api/settings" method="POST" enctype="text/plain">
  <input name='{"admin":true,"ignore":"' value='"}' type="hidden"/>
</form>
```

---

## SESS-06: Logout

### Test
1. Log in and note session token
2. Log out
3. Replay the old session token — should be rejected
4. Check if cookies are cleared client-side
5. Check if session is invalidated server-side

---

## SESS-07: Session Timeout

### Test
- Idle timeout: leave session idle, try after 15, 30, 60 min
- Absolute timeout: keep session active, check if it expires after fixed period
- Is timeout enforced server-side (not just client-side JS redirect)?

---

## SESS-08: Session Puzzling

### Test
- Find functions that set session variables (login, password reset, registration)
- Access one function to set session context
- Navigate to another function that reads same session variable
- Check if you can bypass authentication or authorization this way

---

## SESS-09: Session Hijacking

### Test
1. Log in as victim, access authenticated function
2. Remove cookies without `Secure` attribute (or without HSTS protection)
3. If remaining cookies allow access → session hijacking possible
4. Test with attacker account: inject victim's cookies → check access

### Mitigations to Verify
- Secure flag on all session cookies
- HSTS with includeSubDomains
- Full HSTS adoption on apex domain

### Tools
- OWASP ZAP, JHijack
