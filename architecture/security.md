# Security Architecture

## Threat Model (STRIDE Analysis)

### Spoofing

#### Threat: User Identity Spoofing
**Attack Vector**: Attacker obtains victim's JWT token and impersonates user

**Likelihood**: Medium  
**Impact**: High (unauthorized access to financial data and transactions)

**Mitigations**:
- JWT tokens signed with RS256 asymmetric encryption
- Token expiration: 24 hours
- Token stored in memory only (not localStorage)
- HTTPS-only transmission
- Token revocation on logout

**Residual Risk**: Token theft via XSS or compromised client device

**Additional Controls Needed**:
- Implement token binding to client fingerprint
- Add IP address validation
- Implement anomaly detection for unusual access patterns

#### Threat: Wallet Address Spoofing
**Attack Vector**: Attacker submits transaction with forged sender address

**Likelihood**: Low  
**Impact**: Critical (unauthorized fund transfer)

**Mitigations**:
- All transactions signed client-side with private key
- Pera Wallet validates signature before submission
- Algorand network validates signature on-chain
- Private key never transmitted to backend

**Residual Risk**: None (cryptographically impossible without private key)

#### Threat: Voice Profile Spoofing
**Attack Vector**: Attacker uses recorded audio to bypass voice authentication

**Likelihood**: High  
**Impact**: Medium (unauthorized transaction approval)

**Mitigations**:
- Challenge-response protocol (random phrase generation)
- Liveness detection via audio analysis
- Rate limiting on voice verification attempts

**Residual Risk**: High-quality audio synthesis or replay attacks

**Additional Controls Needed**:
- Implement acoustic environment analysis
- Add visual liveness detection (camera)
- Require multi-factor authentication for high-value transactions

### Tampering

#### Threat: Transaction Amount Tampering
**Attack Vector**: Attacker modifies transaction amount before blockchain submission

**Likelihood**: Low  
**Impact**: Critical (unauthorized fund transfer)

**Mitigations**:
- Transaction built and signed client-side
- Signature verification on Algorand network
- Amount displayed in Pera Wallet for user confirmation
- Backend validates transaction matches database record

**Residual Risk**: None (signature invalidated if amount modified)

#### Threat: Database Record Tampering
**Attack Vector**: SQL injection to modify expense amounts or participant shares

**Likelihood**: Low  
**Impact**: High (financial fraud)

**Mitigations**:
- Sequelize ORM with parameterized queries
- No raw SQL execution
- Input validation on all API endpoints
- Database user has minimal privileges (no DROP, ALTER)

**Residual Risk**: ORM vulnerability or misconfiguration

**Additional Controls Needed**:
- Implement database audit logging
- Add integrity checks (checksums) on critical records
- Regular security scanning of dependencies

#### Threat: Expense Description XSS
**Attack Vector**: Attacker injects malicious JavaScript in expense description

**Likelihood**: Medium  
**Impact**: High (session hijacking, credential theft)

**Mitigations**:
- React automatically escapes rendered content
- Content Security Policy headers
- Input sanitization on backend
- No `dangerouslySetInnerHTML` usage

**Residual Risk**: CSP misconfiguration or React bypass

**Additional Controls Needed**:
- Implement strict CSP with nonce-based script execution
- Add input length limits (max 500 characters)
- Implement output encoding validation

### Repudiation

#### Threat: Transaction Repudiation
**Attack Vector**: User claims they didn't authorize a transaction

**Likelihood**: Medium  
**Impact**: Medium (dispute resolution complexity)

**Mitigations**:
- All transactions signed with user's private key
- Blockchain provides immutable audit trail
- Transaction ID stored in database with timestamp
- Pera Wallet logs transaction approval

**Residual Risk**: User claims device was compromised

**Additional Controls Needed**:
- Implement transaction notification emails
- Add transaction history export feature
- Require email confirmation for transactions > $100

#### Threat: Expense Addition Repudiation
**Attack Vector**: User claims they didn't add an expense

**Likelihood**: Low  
**Impact**: Low (social dispute, not financial loss)

**Mitigations**:
- Database records `created_by` user ID
- Timestamp recorded for all expenses
- Audit log tracks all modifications

**Residual Risk**: Shared account access

**Additional Controls Needed**:
- Implement expense modification history
- Add email notifications for expense additions
- Require expense approval workflow for bills > $500

### Information Disclosure

#### Threat: JWT Token Leakage
**Attack Vector**: Token exposed in logs, error messages, or network traffic

**Likelihood**: Medium  
**Impact**: High (unauthorized access)

**Mitigations**:
- Tokens not logged on backend
- HTTPS-only transmission
- Token stored in memory (not localStorage)
- Error messages don't include token content

**Residual Risk**: Token visible in browser DevTools

**Additional Controls Needed**:
- Implement token encryption at rest
- Add token usage monitoring
- Implement geographic anomaly detection

#### Threat: Wallet Private Key Exposure
**Attack Vector**: Private key transmitted to backend or stored insecurely

**Likelihood**: Low  
**Impact**: Critical (complete fund loss)

**Mitigations**:
- Private key never leaves Pera Wallet
- All signing happens client-side
- Backend never requests private key
- Pera Wallet encrypts private key at rest

**Residual Risk**: Pera Wallet compromise or phishing

**Additional Controls Needed**:
- Educate users on phishing prevention
- Implement transaction amount limits
- Add withdrawal delay for large amounts

#### Threat: User Financial Data Exposure
**Attack Vector**: Database breach exposes transaction history and balances

**Likelihood**: Low  
**Impact**: High (privacy violation)

**Mitigations**:
- Database encryption at rest (provider-managed)
- SSL/TLS for database connections
- Minimal data retention (no credit card numbers)
- Access control via database user permissions

**Residual Risk**: Database credential compromise

**Additional Controls Needed**:
- Implement field-level encryption for sensitive data
- Add data access audit logging
- Implement data retention policies (delete old transactions)

### Denial of Service

#### Threat: API Rate Limiting Bypass
**Attack Vector**: Attacker floods API with requests to exhaust resources

**Likelihood**: High  
**Impact**: High (service unavailability)

**Mitigations**:
- Vercel automatic rate limiting (100 req/10s per IP)
- Database connection pooling (max 10 connections)
- Cloudflare DDoS protection (if enabled)

**Residual Risk**: Distributed attack from multiple IPs

**Additional Controls Needed**:
- Implement per-user rate limiting (authenticated requests)
- Add CAPTCHA for expensive operations
- Implement request queuing with priority

#### Threat: Database Connection Pool Exhaustion
**Attack Vector**: Slow queries or connection leaks exhaust pool

**Likelihood**: Medium  
**Impact**: High (service unavailability)

**Mitigations**:
- Connection pool max size: 10
- Connection timeout: 10 seconds
- Idle connection eviction: 5 seconds
- Query timeout: 30 seconds

**Residual Risk**: Slow queries under high load

**Additional Controls Needed**:
- Implement circuit breaker pattern
- Add query performance monitoring
- Implement connection pool metrics

#### Threat: Blockchain Network Spam
**Attack Vector**: Attacker submits many transactions to congest network

**Likelihood**: Low  
**Impact**: Medium (transaction delays)

**Mitigations**:
- Algorand has built-in spam prevention (transaction fees)
- Rate limiting on transaction submission (1 per 5s per user)
- Transaction queue with max size

**Residual Risk**: Algorand network congestion from external sources

**Additional Controls Needed**:
- Implement transaction priority queue
- Add fee estimation with dynamic adjustment
- Implement transaction batching

### Elevation of Privilege

#### Threat: Non-Admin User Adds Members to Split Bill
**Attack Vector**: Attacker modifies API request to add `is_admin: true`

**Likelihood**: Medium  
**Impact**: Medium (unauthorized bill modification)

**Mitigations**:
- Backend validates user is admin before allowing member addition
- `is_admin` flag ignored in request body
- Only bill creator can grant admin privileges

**Residual Risk**: Authorization logic bypass

**Additional Controls Needed**:
- Implement role-based access control (RBAC)
- Add audit logging for privilege escalation attempts
- Implement admin action notifications

#### Threat: Non-Participant Accesses Split Bill
**Attack Vector**: Attacker guesses bill ID and accesses via API

**Likelihood**: Medium  
**Impact**: Medium (information disclosure)

**Mitigations**:
- Backend validates user is participant before returning bill data
- Bill IDs are sequential integers (predictable)
- No public bill listing endpoint

**Residual Risk**: Bill ID enumeration attack

**Additional Controls Needed**:
- Implement UUIDs instead of sequential IDs
- Add access attempt logging
- Implement rate limiting on bill access

## Authentication Architecture

### Auth0 Integration

**Protocol**: OAuth 2.0 / OpenID Connect  
**Token Type**: JWT (JSON Web Token)  
**Signing Algorithm**: RS256 (RSA with SHA-256)  
**Token Lifetime**: 24 hours  
**Refresh Strategy**: Silent authentication via Auth0 SDK

### Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as Auth0
    participant B as Backend
    participant D as Database
    
    U->>F: Click Login
    F->>A: Redirect to /authorize
    A->>U: Present login form
    U->>A: Submit credentials
    A->>A: Verify credentials
    A->>F: Redirect with authorization code
    F->>A: POST /oauth/token (code)
    A->>F: Return access_token + id_token
    F->>F: Store token in memory
    
    Note over F,B: All subsequent API requests
    F->>B: API request + Authorization: Bearer {token}
    B->>B: Extract token from header
    B->>A: Verify token signature (JWKS)
    A->>B: Token valid + claims
    B->>D: SELECT user WHERE auth0_sub = claims.sub
    D->>B: Return user record
    B->>B: Attach user to request context
    B->>F: Return API response
```

### Token Validation

**Backend Validation Steps**:
1. Extract token from `Authorization: Bearer {token}` header
2. Decode token header to get `kid` (key ID)
3. Fetch Auth0 JWKS (JSON Web Key Set) from `/.well-known/jwks.json`
4. Verify token signature using public key matching `kid`
5. Verify token claims:
   - `iss` (issuer) matches Auth0 domain
   - `aud` (audience) matches API identifier
   - `exp` (expiration) is in the future
   - `iat` (issued at) is in the past
6. Extract `sub` (subject) claim as user identifier

**Failure Handling**:
- Invalid signature: Return 401 Unauthorized
- Expired token: Return 401 with `token_expired` error code
- Missing token: Return 401 with `token_missing` error code
- Invalid audience: Return 403 Forbidden

### Session Management

**Token Storage**: Memory only (React state)  
**Token Persistence**: None (user must re-authenticate on page reload)  
**Token Refresh**: Automatic via Auth0 SDK `getAccessTokenSilently()`  
**Logout**: Clear token from memory + call Auth0 logout endpoint

**Security Rationale**: Storing tokens in localStorage exposes them to XSS attacks. Memory-only storage requires re-authentication on page reload but prevents token theft.

### Multi-Factor Authentication

**Status**: Not implemented  
**Recommendation**: Enable Auth0 MFA for production deployment

**MFA Options**:
- SMS one-time password
- Authenticator app (TOTP)
- Email verification code

**Implementation**: Configure in Auth0 dashboard, no code changes required

## Authorization Architecture

### Role-Based Access Control

**Roles**:
- `user`: Standard user (all authenticated users)
- `admin`: Split bill administrator (bill creator + designated admins)

**Permissions**:

| Resource | Action | User | Admin |
|----------|--------|------|-------|
| Split Bill | View | If participant | If participant |
| Split Bill | Create | Yes | Yes |
| Split Bill | Add Members | No | Yes |
| Split Bill | Delete | No | If creator |
| Expense | View | If participant | If participant |
| Expense | Create | If participant | If participant |
| Expense | Delete | No | No (immutable) |
| Transaction | View | If sender or receiver | N/A |
| Transaction | Create | If sender | N/A |

### Authorization Enforcement

**Middleware**: `authMiddleware.js`

```javascript
const checkJwt = auth({
  audience: process.env.AUTH0_AUDIENCE,
  issuerBaseURL: process.env.AUTH0_ISSUER_BASE_URL,
  tokenSigningAlg: 'RS256'
});

// Apply to all /api routes
app.use('/api', checkJwt);

// Extract user from token
app.use('/api', async (req, res, next) => {
  const userSub = req.auth.payload.sub;
  const user = await User.findOne({ where: { auth0_sub: userSub } });
  
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  
  req.user = user;
  next();
});
```

**Resource-Level Authorization**:

```javascript
// Example: Add member to split bill
async function addMembers(req, res) {
  const billId = req.params.id;
  const bill = await SplitBill.findByPk(billId);
  
  if (!bill) {
    return res.status(404).json({ error: 'Bill not found' });
  }
  
  // Check if user is participant
  const participant = await SplitBillParticipant.findOne({
    where: { split_bill_id: billId, user_id: req.user.id }
  });
  
  if (!participant) {
    return res.status(403).json({ error: 'Not a participant' });
  }
  
  // Check if user is admin
  if (!participant.is_admin) {
    return res.status(403).json({ error: 'Admin privileges required' });
  }
  
  // Proceed with adding members
  // ...
}
```

## Input Validation

### API Request Validation

**Strategy**: Validate all inputs at API boundary before processing

**Validation Rules**:

| Field | Type | Constraints | Sanitization |
|-------|------|-------------|--------------|
| username | string | 3-50 chars, alphanumeric + underscore | Trim, lowercase |
| email | string | Valid email format | Trim, lowercase |
| amount | number | > 0, max 1,000,000 | Parse float, round to 6 decimals |
| description | string | 1-500 chars | Trim, escape HTML |
| wallet_address | string | 58 chars, valid Algorand address | Trim, validate checksum |
| txn_id | string | 52 chars, base32 | Trim, uppercase |

**Implementation**:

```javascript
// Example: Validate expense creation
function validateExpense(data) {
  const errors = [];
  
  if (!data.description || data.description.trim().length === 0) {
    errors.push('Description is required');
  }
  
  if (data.description.length > 500) {
    errors.push('Description must be less than 500 characters');
  }
  
  if (!data.amount || data.amount <= 0) {
    errors.push('Amount must be greater than 0');
  }
  
  if (data.amount > 1000000) {
    errors.push('Amount must be less than 1,000,000');
  }
  
  if (errors.length > 0) {
    throw new ValidationError(errors);
  }
  
  return {
    description: sanitizeHtml(data.description.trim()),
    amount: parseFloat(data.amount).toFixed(6)
  };
}
```

### SQL Injection Prevention

**Strategy**: Use ORM with parameterized queries exclusively

**Sequelize Example**:
```javascript
// SAFE: Parameterized query
const user = await User.findOne({
  where: { username: req.body.username }
});

// UNSAFE: Raw query (never use)
const user = await sequelize.query(
  `SELECT * FROM users WHERE username = '${req.body.username}'`
);
```

**Enforcement**: Code review checklist includes "No raw SQL queries"

### XSS Prevention

**Strategy**: React automatic escaping + Content Security Policy

**React Escaping**: All user-generated content rendered via JSX is automatically escaped

**Unsafe Patterns** (forbidden):
```javascript
// NEVER use dangerouslySetInnerHTML
<div dangerouslySetInnerHTML={{ __html: userInput }} />
```

**Content Security Policy**:
```
Content-Security-Policy: 
  default-src 'self';
  script-src 'self' 'nonce-{random}';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https:;
  connect-src 'self' https://testnet-api.algonode.cloud https://*.auth0.com;
  frame-ancestors 'none';
```

## Cryptographic Controls

### Blockchain Transaction Signing

**Algorithm**: Ed25519 (EdDSA)  
**Key Length**: 256 bits  
**Signature Length**: 64 bytes

**Signing Process**:
1. User initiates transaction in frontend
2. Frontend builds unsigned transaction object
3. Frontend passes transaction to Pera Wallet
4. Pera Wallet displays transaction details to user
5. User approves transaction
6. Pera Wallet signs transaction with private key (never exposed)
7. Pera Wallet returns signed transaction bytes
8. Frontend submits signed transaction to Algorand network

**Security Properties**:
- Private key never leaves Pera Wallet
- Signature verification on Algorand network
- Transaction immutability after signing
- Replay attack prevention via nonce

### JWT Token Signing

**Algorithm**: RS256 (RSA with SHA-256)  
**Key Length**: 2048 bits  
**Token Structure**: `{header}.{payload}.{signature}`

**Signing Process** (Auth0):
1. User authenticates with Auth0
2. Auth0 generates JWT with user claims
3. Auth0 signs JWT with private key
4. Auth0 returns JWT to frontend

**Verification Process** (Backend):
1. Backend receives JWT in Authorization header
2. Backend fetches Auth0 public key (JWKS)
3. Backend verifies signature using public key
4. Backend validates token claims (expiration, audience, issuer)

**Security Properties**:
- Asymmetric encryption (private key only at Auth0)
- Signature verification prevents tampering
- Token expiration prevents indefinite use
- Audience validation prevents token reuse across services

### Password Hashing

**Responsibility**: Auth0 (not implemented in DormPay backend)  
**Algorithm**: bcrypt (Auth0 default)  
**Work Factor**: 10 rounds

**Security Rationale**: Delegating authentication to Auth0 eliminates password storage and hashing complexity from application code.

## Network Security

### TLS/SSL Configuration

**Protocol**: TLS 1.3  
**Certificate**: Vercel-managed (automatic renewal)  
**Cipher Suites**: Modern ciphers only (no RC4, 3DES)

**Enforcement**:
- All HTTP requests redirected to HTTPS
- HSTS header: `Strict-Transport-Security: max-age=31536000; includeSubDomains`
- No mixed content (all resources loaded via HTTPS)

### CORS Configuration

**Allowed Origins**: Frontend domain only (environment variable)  
**Allowed Methods**: GET, POST, PUT, DELETE  
**Allowed Headers**: Authorization, Content-Type  
**Credentials**: Allowed (for cookies, if used)

**Implementation**:
```javascript
app.use(cors({
  origin: function (origin, callback) {
    const allowedOrigins = process.env.FRONTEND_URL.split(',');
    if (!origin || allowedOrigins.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  credentials: true
}));
```

### Rate Limiting

**Current Implementation**: Vercel default (100 requests per 10 seconds per IP)

**Required Implementation**:
- Per-user rate limiting: 60 requests per minute
- Per-endpoint rate limiting:
  - Login: 5 attempts per 15 minutes
  - Transaction submission: 1 per 5 seconds
  - Voice verification: 3 attempts per hour
  - Expense creation: 10 per minute

**Implementation Strategy**: Redis-backed rate limiter with sliding window

## Data Protection

### Encryption at Rest

**Database**: Provider-managed encryption (MySQL)  
**Blockchain**: Public ledger (no encryption)  
**Secrets**: Environment variables (Vercel encrypted storage)

**Sensitive Data**:
- Passwords: Not stored (Auth0 handles)
- Private keys: Not stored (Pera Wallet handles)
- JWT tokens: Not stored (memory only)
- Voice samples: Temporary storage, deleted after profile creation

### Encryption in Transit

**All Communication**: TLS 1.3  
**Database Connection**: SSL/TLS with certificate verification  
**External APIs**: HTTPS only

### Data Retention

**User Data**: Retained indefinitely (until account deletion)  
**Transaction History**: Retained indefinitely (audit trail)  
**Voice Samples**: Deleted immediately after profile creation  
**Logs**: Retained for 30 days

**Deletion Policy**:
- User requests account deletion
- Backend soft-deletes user record (sets `deleted_at` timestamp)
- Background job hard-deletes after 30 days
- Blockchain transactions remain (immutable)

## Incident Response

### Security Incident Classification

**P0 (Critical)**: Active breach, data exfiltration, service outage  
**P1 (High)**: Vulnerability discovered, potential breach  
**P2 (Medium)**: Security misconfiguration, non-critical vulnerability  
**P3 (Low)**: Security improvement opportunity

### Incident Response Procedure

1. **Detection**: Monitoring alerts, user reports, security scan
2. **Triage**: Assess severity, impact, and scope
3. **Containment**: Isolate affected systems, revoke compromised credentials
4. **Investigation**: Analyze logs, identify root cause
5. **Remediation**: Patch vulnerability, restore service
6. **Communication**: Notify affected users, regulatory bodies (if required)
7. **Post-Mortem**: Document incident, implement preventive measures

### Security Contacts

**Security Email**: security@dormpay.com (not yet configured)  
**Escalation**: Operations team → CTO → Legal (if data breach)

## Compliance

### GDPR Compliance

**Status**: Partial compliance  
**Required Actions**:
- Implement data export feature (user can download all data)
- Implement data deletion feature (user can request account deletion)
- Add privacy policy and terms of service
- Implement cookie consent banner
- Add data processing agreement with Auth0, Vercel, MySQL provider

### PCI DSS Compliance

**Status**: Not applicable (no credit card processing)  
**Note**: Blockchain transactions only, no traditional payment processing

### SOC 2 Compliance

**Status**: Not compliant  
**Required Actions**:
- Implement access control policies
- Implement change management procedures
- Implement incident response procedures
- Implement vendor risk management
- Conduct annual security audit

## Security Testing

### Penetration Testing

**Status**: Not conducted  
**Recommendation**: Conduct before production launch

**Scope**:
- Authentication bypass attempts
- Authorization bypass attempts
- SQL injection testing
- XSS testing
- CSRF testing
- API fuzzing
- Rate limiting bypass attempts

### Vulnerability Scanning

**Status**: Not implemented  
**Recommendation**: Implement automated scanning

**Tools**:
- Dependabot (GitHub) for dependency vulnerabilities
- Snyk for container and code scanning
- OWASP ZAP for web application scanning

### Security Code Review

**Status**: Not conducted  
**Recommendation**: Conduct before production launch

**Focus Areas**:
- Authentication and authorization logic
- Input validation and sanitization
- Cryptographic implementations
- Secret management
- Error handling and logging

## Known Security Gaps

### Critical Gaps

1. **No Rate Limiting**: API endpoints vulnerable to brute force and DoS attacks
2. **No Transaction Rollback**: Failed blockchain transactions cannot be reversed
3. **Voice Replay Attacks**: Voice verification vulnerable to high-quality audio replay
4. **Predictable Bill IDs**: Sequential integer IDs enable enumeration attacks

### High Priority Gaps

5. **No Multi-Factor Authentication**: Single-factor authentication (password only)
6. **No Anomaly Detection**: No monitoring for unusual access patterns
7. **No Data Encryption**: Database fields not encrypted (provider-managed only)
8. **No Security Audit**: No third-party security assessment

### Medium Priority Gaps

9. **No CAPTCHA**: No bot prevention on public endpoints
10. **No IP Whitelisting**: No geographic access restrictions
11. **No Security Headers**: Missing some recommended headers (X-Frame-Options, etc.)
12. **No Secrets Rotation**: No automated rotation of API keys and credentials

## Security Roadmap

### Phase 1 (Pre-Production)
- Implement rate limiting on all endpoints
- Conduct security code review
- Implement security headers
- Add CAPTCHA on login and registration
- Conduct penetration testing

### Phase 2 (Post-Launch)
- Enable Auth0 MFA
- Implement anomaly detection
- Implement UUIDs for resource IDs
- Add transaction rollback mechanism
- Implement secrets rotation

### Phase 3 (Enterprise)
- Conduct SOC 2 audit
- Implement field-level encryption
- Add IP whitelisting
- Implement advanced threat detection
- Obtain security certifications

## Missing Visuals

1. **Threat Model Diagram**: Visual representation of attack surfaces and trust boundaries
2. **Authentication Flow Diagram**: Detailed sequence diagram with failure paths
3. **Authorization Matrix**: Visual table of roles and permissions
4. **Network Architecture Diagram**: Firewall rules, network segmentation
5. **Incident Response Flowchart**: Decision tree for incident handling

## Validation Notes

1. **Penetration Testing**: Security controls not validated by third-party testing
2. **Load Testing**: Rate limiting thresholds not validated under load
3. **Compliance**: GDPR and SOC 2 compliance not formally assessed
4. **Cryptographic Review**: Cryptographic implementations not reviewed by expert
5. **Incident Response**: Incident response procedures not tested via simulation
