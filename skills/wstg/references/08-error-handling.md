# Error Handling Testing — WSTG-ERRH (01–02)

## ERRH-01: Improper Error Handling

### Test Methodology
Trigger errors through various means and observe responses:

1. **Invalid input:** Submit unexpected data types, oversized input, special characters
2. **Invalid requests:** Wrong HTTP methods, missing required parameters
3. **Non-existent resources:** Request paths that don't exist
4. **Forced authentication failures:** Wrong credentials, expired tokens
5. **Application logic errors:** Invalid state transitions, race conditions

### What to Look For in Error Responses
- Framework/language version disclosure (`X-Powered-By`, `Server` headers)
- Internal path disclosure (`/var/www/html/app/config.php`)
- Database error messages with query structure
- Stack traces with class/method names
- Environment variables
- Third-party service credentials or connection strings
- Source code snippets
- Internal IP addresses

### Error-Triggering Payloads
```
# Type confusion
?id=abc (expects integer)
?id[]=1 (array instead of scalar)
?id=99999999999999999999 (integer overflow)

# Malformed input
?param=%00 (null byte)
?param=%ff (invalid UTF-8)
?param=<invalid-xml> (for XML parsers)

# Missing parameters
Remove required POST fields
Remove Authorization header
Remove Content-Type header

# HTTP errors
Request non-existent endpoint → 404 handling
Send oversized request → 413 handling
Send malformed JSON/XML → 400 handling
Use unsupported HTTP method → 405 handling
```

---

## ERRH-02: Stack Traces

### Common Stack Trace Indicators
| Framework | Stack Trace Appearance |
|-----------|----------------------|
| Java/Tomcat | `java.lang.NullPointerException`, `at com.example.Class.method(File.java:123)` |
| .NET/IIS | `System.NullReferenceException`, `Stack Trace:`, `[NullReferenceException]` |
| PHP | `Fatal error:`, `Warning:`, `Notice:`, includes file path and line number |
| Python/Django | `Traceback (most recent call last):`, `File "/path/to/file.py"` |
| Ruby/Rails | `ActionController::RoutingError`, full gem trace |
| Node.js | `TypeError:`, `at Object.<anonymous> (/path/file.js:123:45)` |

### Exploitation
- Stack traces reveal internal architecture, file paths, library versions
- Use disclosed paths for path traversal or LFI
- Use library/framework versions to search for known CVEs
- Database errors can reveal table/column names for SQL injection

### Remediation Verification
- Custom error pages for all HTTP error codes (400, 403, 404, 500)
- Generic error messages in production ("An error occurred")
- Error details logged server-side only
- No framework-default error pages in production
