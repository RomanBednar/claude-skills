# Cryptography Testing — WSTG-CRYP (01–04)

## CRYP-01: Weak Transport Layer Security

### Test with testssl.sh
```bash
testssl.sh https://target.com
testssl.sh --severity HIGH https://target.com
```

### Test with sslyze
```bash
sslyze target.com
sslyze --regular target.com
```

### Check For
- **Protocols:** SSLv2, SSLv3, TLS 1.0, TLS 1.1 should be disabled; TLS 1.2+ required
- **Weak ciphers:** RC4, DES, 3DES, EXPORT, NULL ciphers
- **Key exchange:** DHE <2048 bits, ECDHE with weak curves
- **Certificate issues:** Expired, self-signed, wrong hostname, weak signature (SHA-1)
- **Known vulnerabilities:**
  - BEAST (TLS 1.0 + CBC)
  - POODLE (SSLv3)
  - Heartbleed (OpenSSL)
  - CRIME/BREACH (compression)
  - DROWN (SSLv2)
  - ROBOT (RSA key exchange)
  - Lucky13 (CBC padding)
  - Logjam (DHE < 1024)
  - FREAK (EXPORT ciphers)

### Minimum Acceptable Configuration
| Parameter | Minimum |
|-----------|---------|
| TLS Version | TLS 1.2 (prefer 1.3) |
| RSA Key | 2048 bits |
| ECDHE Curve | P-256 or higher |
| DH Parameters | 2048 bits |
| Hash | SHA-256 or higher |
| Cipher Mode | GCM preferred (avoid CBC) |
| Certificate | SHA-256 signed, valid chain |

### nmap SSL Scripts
```bash
nmap --script ssl-enum-ciphers -p 443 target.com
nmap --script ssl-heartbleed -p 443 target.com
nmap --script ssl-poodle -p 443 target.com
```

---

## CRYP-02: Padding Oracle

### What It Is
A padding oracle attack exploits the difference in error responses when CBC-padded ciphertext has valid vs invalid padding. This can be used to decrypt ciphertext without the key.

### Detection
1. Capture an encrypted value (cookie, token, parameter)
2. Modify the last byte of a ciphertext block
3. Submit and compare responses:
   - **Different error for padding vs application errors** → padding oracle exists
   - **Timing difference** → timing-based padding oracle

### Tools
```bash
# PadBuster
padbuster https://target.com/page?token=ENCRYPTED_TOKEN ENCRYPTED_TOKEN 8
padbuster https://target.com/page?token=ENCRYPTED_TOKEN ENCRYPTED_TOKEN 16

# Burp Scanner detects padding oracle automatically
```

### Indicators
- `BadPaddingException` in error messages
- Different HTTP status codes for different modifications
- Timing variations in responses

---

## CRYP-03: Sensitive Data over Unencrypted Channels

### Test
- Any HTTP (non-HTTPS) endpoints handling sensitive data?
- Mixed content on HTTPS pages (HTTP resources loaded)?
- API endpoints accessible over HTTP?
- Internal services communicating unencrypted?

```bash
# Check for HTTP availability
curl -I http://target.com
curl -I http://target.com/login
curl -I http://target.com/api/user

# Check for redirect
curl -sI http://target.com | grep -i location
```

### What Constitutes Sensitive Data
- Credentials (username, password, API keys)
- Session tokens
- Personal data (PII)
- Financial data (credit cards, bank details)
- Health records
- Authentication tokens

---

## CRYP-04: Weak Encryption

### Weak Algorithms to Flag
| Algorithm | Status | Issue |
|-----------|--------|-------|
| MD5 | Broken | Collision attacks |
| SHA-1 | Deprecated | Collision attacks demonstrated |
| DES | Broken | 56-bit key too short |
| 3DES | Deprecated | Sweet32 attack, slow |
| RC4 | Broken | Statistical biases |
| Blowfish | Weak | Small block size (64-bit) |
| ECB mode | Insecure | Patterns preserved in ciphertext |

### Acceptable Algorithms
| Purpose | Algorithm |
|---------|-----------|
| Hashing | SHA-256, SHA-3, BLAKE2 |
| Password hashing | bcrypt, scrypt, Argon2 |
| Symmetric encryption | AES-128/256 (GCM mode) |
| Asymmetric encryption | RSA-2048+, ECDSA P-256+ |
| Key exchange | ECDHE, DHE (2048+ bits) |
| MAC | HMAC-SHA256 |

### Detection Points
- Password storage: look for MD5/SHA1 hashes (no salt = critical)
- Session tokens: check for predictable patterns
- API keys: hardcoded, weak generation
- JWT: `alg: "none"` vulnerability, weak HS256 secrets
- Database encryption: ECB mode creates visible patterns
