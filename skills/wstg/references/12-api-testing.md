# API Testing — WSTG-APIT (01)

## APIT-01: GraphQL Testing

### Discovery
Common GraphQL endpoints:
```
/graphql
/graphiql
/v1/graphql
/api/graphql
/query
/gql
```

### Introspection Query
```graphql
{
  __schema {
    types {
      name
      fields {
        name
        type {
          name
        }
      }
    }
  }
}
```

### Full Introspection (for complete schema)
```graphql
query IntrospectionQuery {
  __schema {
    queryType { name }
    mutationType { name }
    subscriptionType { name }
    types {
      ...FullType
    }
    directives {
      name
      description
      locations
      args {
        ...InputValue
      }
    }
  }
}

fragment FullType on __Type {
  kind
  name
  description
  fields(includeDeprecated: true) {
    name
    description
    args {
      ...InputValue
    }
    type {
      ...TypeRef
    }
    isDeprecated
    deprecationReason
  }
  inputFields {
    ...InputValue
  }
  interfaces {
    ...TypeRef
  }
  enumValues(includeDeprecated: true) {
    name
    description
    isDeprecated
    deprecationReason
  }
  possibleTypes {
    ...TypeRef
  }
}

fragment InputValue on __InputValue {
  name
  description
  type { ...TypeRef }
  defaultValue
}

fragment TypeRef on __Type {
  kind
  name
  ofType {
    kind
    name
    ofType {
      kind
      name
    }
  }
}
```

### Authorization Testing
```graphql
# Try accessing other users' data
{ user(id: "other_user_id") { email, password_hash } }

# Try admin-only queries
{ allUsers { id, email, role } }

# Try mutations without auth
mutation { deleteUser(id: "victim_id") { success } }
```

### Injection Testing in Variables
```graphql
# SQL Injection via variables
query {
  user(name: "' OR 1=1--") { id email }
}

# XSS via stored data
mutation {
  updateProfile(bio: "<script>alert(1)</script>") { success }
}
```

### Denial of Service

**Deeply nested query:**
```graphql
query {
  user(id: 1) {
    friends {
      friends {
        friends {
          friends {
            friends {
              name
            }
          }
        }
      }
    }
  }
}
```

**Batching attack:**
```json
[
  {"query": "{ user(id: 1) { name } }"},
  {"query": "{ user(id: 2) { name } }"},
  {"query": "{ user(id: 3) { name } }"},
  ...
  {"query": "{ user(id: 1000) { name } }"}
]
```

**Alias-based batching (brute force):**
```graphql
query {
  a1: login(username: "admin", password: "pass1") { token }
  a2: login(username: "admin", password: "pass2") { token }
  a3: login(username: "admin", password: "pass3") { token }
}
```

### Tools
- **GraphQL Voyager** — visual schema explorer
- **GraphQL Playground** — interactive query editor
- **InQL** — Burp Suite extension for GraphQL
- **GraphQL Raider** — Burp extension
- **Altair** — GraphQL client
- **graphql-cop** — security auditor
- **CrackQL** — GraphQL brute-force tool

### Remediation Checks
- Is introspection disabled in production?
- Query depth limiting implemented?
- Query complexity limiting implemented?
- Rate limiting on queries?
- Input validation on all variables?
- Authorization on field-level (not just type-level)?
- Batching limited or disabled?
- Error messages generic (no schema leaks)?

---

## General API Security Tests (Beyond GraphQL)

### REST API Testing
- Authentication: Bearer tokens, API keys, OAuth
- Authorization: BOLA/IDOR, BFLA (function-level), mass assignment
- Rate limiting: per endpoint, per user, per IP
- Input validation: SQLi, XSS, command injection in all parameters
- Data exposure: excessive data returned, verbose errors
- Mass assignment: send extra fields in PUT/PATCH requests

### OWASP API Security Top 10 (Cross-reference)
1. Broken Object Level Authorization (BOLA)
2. Broken Authentication
3. Broken Object Property Level Authorization
4. Unrestricted Resource Consumption
5. Broken Function Level Authorization (BFLA)
6. Unrestricted Access to Sensitive Business Flows
7. Server-Side Request Forgery
8. Security Misconfiguration
9. Improper Inventory Management
10. Unsafe Consumption of APIs
