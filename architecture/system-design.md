# System Design

## Overview

DormPay implements a hybrid architecture combining serverless compute (Vercel), relational persistence (MySQL), blockchain settlement (Algorand), and external AI services (Gemini, ElevenLabs). The system maintains dual state across database and blockchain with eventual consistency guarantees.

## Component Architecture

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Browser[Browser SPA]
        PeraWallet[Pera Wallet Extension]
    end
    
    subgraph Frontend["Frontend Layer - Vercel Edge"]
        React[React 19 SPA]
        Zustand[Zustand State Store]
        AuthSDK[Auth0 React SDK]
        AlgoSDK[Algorand JS SDK]
    end
    
    subgraph Backend["Backend Layer - Vercel Serverless"]
        API[Express REST API]
        AuthMiddleware[JWT Validation Middleware]
        Controllers[Business Logic Controllers]
        ORM[Sequelize ORM]
    end
    
    subgraph Persistence["Persistence Layer"]
        MySQL[(MySQL 8.0)]
        AlgorandNet[Algorand TestNet]
    end
    
    subgraph External["External Services"]
        Auth0[Auth0 Identity]
        Gemini[Google Gemini LLM]
        ElevenLabs[ElevenLabs Voice]
    end
    
    Browser -->|HTTPS| React
    React -->|State Mutations| Zustand
    React -->|Auth Flow| AuthSDK
    React -->|Transaction Signing| PeraWallet
    PeraWallet -->|Signed Txn| AlgoSDK
    AlgoSDK -->|Submit Txn| AlgorandNet
    
    React -->|REST API| API
    API -->|Validate JWT| AuthMiddleware
    AuthMiddleware -->|Verify Token| Auth0
    API -->|Business Logic| Controllers
    Controllers -->|Data Access| ORM
    ORM -->|SQL Queries| MySQL
    Controllers -->|Settlement Txn| AlgorandNet
    Controllers -->|LLM Parsing| Gemini
    Controllers -->|Voice Synthesis| ElevenLabs
    
    style Client fill:#e3f2fd
    style Frontend fill:#f3e5f5
    style Backend fill:#fff3e0
    style Persistence fill:#c8e6c9
    style External fill:#ffe0b2
```

## State Ownership Model

### Frontend State (Zustand)
**Ownership**: Client-side ephemeral state
**Lifecycle**: Browser session
**Persistence**: localStorage for wallet address only

**State Slices**:
- `authStore`: User profile, JWT token, sync status
- `walletStore`: Connected address, balance, assets, transaction history

**State Transitions**:
```
DISCONNECTED → CONNECTING → CONNECTED → DISCONNECTING → DISCONNECTED
```

**Failure Recovery**: On page reload, attempt Pera Wallet session reconnection. If failed, restore wallet address from localStorage but require re-authentication for transactions.

### Backend State (MySQL)
**Ownership**: Source of truth for business entities
**Lifecycle**: Persistent
**Consistency**: ACID guarantees via InnoDB

**Entity Ownership**:
- Users: Auth0 sub as external key
- Split Bills: Creator owns, participants have read/write based on admin flag
- Expenses: Immutable after creation (no updates, only new records)
- Transactions: Immutable blockchain record mirror

**Concurrency Control**: Optimistic locking via `updated_at` timestamp comparison. No pessimistic locks to avoid deadlocks in serverless environment.

### Blockchain State (Algorand)
**Ownership**: Immutable settlement record
**Lifecycle**: Permanent (4-second finality)
**Consistency**: Byzantine fault tolerant consensus

**State Representation**:
- Transaction ID: Unique identifier
- Sender/Receiver: Algorand addresses
- Amount: microAlgos (1 ALGO = 1,000,000 microAlgos)
- Note: UTF-8 encoded metadata (max 1KB)

**Finality Model**: Transaction considered final after 4 seconds (1 block confirmation). No rollback possible after confirmation.

## Trust Boundaries

### Boundary 1: Client → Frontend
**Trust Level**: Zero trust
**Validation**: All user input sanitized and validated

**Attack Vectors**:
- XSS via unsanitized expense descriptions
- CSRF via forged API requests
- Session hijacking via stolen JWT

**Mitigation**:
- Content Security Policy headers
- SameSite cookie attributes
- JWT stored in memory (not localStorage)
- HTTPS-only communication

### Boundary 2: Frontend → Backend
**Trust Level**: Authenticated trust
**Validation**: JWT signature verification via Auth0 public key

**Attack Vectors**:
- JWT forgery
- Token replay
- Man-in-the-middle

**Mitigation**:
- RS256 asymmetric signing
- Short token expiration (24h)
- TLS 1.3 encryption
- Token revocation on logout

### Boundary 3: Backend → Database
**Trust Level**: Internal trust
**Validation**: Parameterized queries only

**Attack Vectors**:
- SQL injection
- Connection pool exhaustion
- Credential exposure

**Mitigation**:
- Sequelize ORM with parameterized queries
- Connection pooling with max limits
- Environment variable secrets
- SSL/TLS database connections

### Boundary 4: Backend → Blockchain
**Trust Level**: Cryptographic trust
**Validation**: Transaction signature verification

**Attack Vectors**:
- Transaction malleability
- Replay attacks
- Front-running

**Mitigation**:
- Client-side signing (private key never leaves wallet)
- Nonce-based replay prevention
- Transaction confirmation polling

### Boundary 5: User → Pera Wallet
**Trust Level**: Wallet-managed trust
**Validation**: User approval required for all transactions

**Attack Vectors**:
- Phishing attacks
- Malicious transaction injection
- Wallet compromise

**Mitigation**:
- Transaction preview in wallet UI
- User confirmation required
- Private key isolation in wallet

## Data Flow Patterns

### Pattern 1: User Authentication
```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as Auth0
    participant B as Backend
    participant D as Database
    
    U->>F: Click Login
    F->>A: Redirect to Auth0 login
    A->>U: Present login form
    U->>A: Submit credentials
    A->>A: Verify credentials
    A->>F: Redirect with authorization code
    F->>A: Exchange code for JWT
    A->>F: Return access token + ID token
    F->>F: Store token in memory
    F->>B: GET /api/users/profile + JWT
    B->>A: Verify JWT signature
    A->>B: Token valid
    B->>D: SELECT user WHERE auth0_sub = ?
    alt User exists
        D->>B: Return user record
        B->>F: Return user profile
    else User not found
        B->>D: INSERT user (auth0_sub, email, username)
        D->>B: Return new user record
        B->>F: Return user profile
    end
    F->>F: Update authStore
    F->>U: Redirect to dashboard
```

**Failure Modes**:
- Auth0 service outage: Display error, retry with exponential backoff
- JWT verification failure: Clear token, redirect to login
- Database connection failure: Return 503, client retries
- User creation race condition: Handle unique constraint violation, retry SELECT

### Pattern 2: Blockchain Transaction Settlement
```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant P as Pera Wallet
    participant A as Algorand
    participant B as Backend
    participant D as Database
    
    U->>F: Initiate payment (amount, recipient)
    F->>F: Validate input (amount > 0, valid address)
    F->>A: GET /v2/transactions/params
    A->>F: Return suggested params (fee, round, genesis)
    F->>F: Build unsigned transaction
    F->>P: Request signature
    P->>U: Display transaction preview
    U->>P: Approve transaction
    P->>P: Sign with private key
    P->>F: Return signed transaction bytes
    F->>A: POST /v2/transactions (signed txn)
    A->>A: Validate signature
    A->>A: Validate balance
    A->>A: Add to mempool
    A->>F: Return transaction ID
    F->>F: Update UI (optimistic: pending)
    
    loop Poll for confirmation (max 10s)
        F->>A: GET /v2/transactions/pending/{txId}
        alt Confirmed
            A->>F: Return confirmed round
            F->>B: POST /api/transactions (txId, amount, addresses)
            B->>D: INSERT transaction (status=confirmed)
            D->>B: Success
            B->>F: Return transaction record
            F->>F: Update UI (confirmed)
        else Still pending
            A->>F: Return pending status
            F->>F: Continue polling
        else Failed
            A->>F: Return error
            F->>F: Update UI (failed)
            F->>U: Display error message
        end
    end
```

**Failure Modes**:
- User rejects in wallet: Cancel transaction, no state change
- Insufficient balance: Algorand rejects, display error
- Network timeout: Retry transaction submission
- Confirmation timeout: Mark as pending, background job polls
- Database insert failure: Transaction confirmed on-chain but not recorded (reconciliation job required)

### Pattern 3: Split Bill Expense Addition with Debt Recalculation
```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend
    participant D as Database
    
    U->>F: Add expense (description, amount, participants)
    F->>B: POST /api/split-bills/{id}/expenses + JWT
    B->>B: Validate JWT
    B->>D: BEGIN TRANSACTION
    B->>D: SELECT split_bill WHERE id = ? FOR UPDATE
    D->>B: Return bill (locked)
    B->>B: Verify user is participant
    B->>D: INSERT expense (description, amount, paid_by, split_among)
    D->>B: Return expense ID
    B->>D: SELECT all expenses WHERE split_bill_id = ?
    D->>B: Return expense list
    B->>B: Calculate net balances (creditors/debtors)
    B->>B: Run greedy matching algorithm
    B->>D: UPDATE participants SET share_amount, paid_amount, status
    D->>B: Success
    B->>D: UPDATE split_bill SET total_amount
    D->>B: Success
    B->>D: COMMIT TRANSACTION
    B->>F: Return updated bill with new balances
    F->>F: Update UI with new expense and balances
```

**Failure Modes**:
- Concurrent expense addition: Row-level lock prevents race condition
- Database deadlock: Rollback transaction, retry with exponential backoff
- Calculation overflow: Validate amount < MAX_DECIMAL before insert
- Participant not found: Return 403, no state change

**Concurrency Guarantees**:
- Row-level locking via `SELECT FOR UPDATE` prevents concurrent modifications
- Transaction isolation level: READ COMMITTED
- Deadlock detection: MySQL automatically detects and rolls back

## Async Flow Patterns

### Pattern 1: Blockchain Confirmation Polling
**Problem**: Algorand transaction confirmation is asynchronous (4s average)

**Solution**: Frontend polls Algorand node every 1s for max 10s

**Implementation**:
```javascript
async function waitForConfirmation(txId, maxRounds = 10) {
  const startRound = await algodClient.status().do().lastRound;
  let currentRound = startRound;
  
  while (currentRound < startRound + maxRounds) {
    try {
      const pendingInfo = await algodClient
        .pendingTransactionInformation(txId)
        .do();
      
      if (pendingInfo.confirmedRound) {
        return pendingInfo; // Success
      }
    } catch (error) {
      if (error.status === 404) {
        throw new Error('Transaction not found');
      }
    }
    
    await sleep(1000);
    currentRound++;
  }
  
  throw new Error('Transaction confirmation timeout');
}
```

**Failure Recovery**: If timeout occurs, transaction may still confirm later. Background reconciliation job polls pending transactions every 5 minutes.

### Pattern 2: Voice Profile Creation
**Problem**: Voice profile creation requires multiple audio samples (3-5 samples)

**Solution**: Multi-step upload with server-side aggregation

**Implementation**:
1. Frontend records 3 audio samples (3s each)
2. Upload samples sequentially to backend
3. Backend stores samples temporarily
4. After 3rd sample, backend calls ElevenLabs API to create profile
5. Backend stores profile ID in database
6. Frontend receives confirmation

**Failure Recovery**: If profile creation fails, delete temporary samples and prompt user to retry.

### Pattern 3: LLM Expense Parsing
**Problem**: Gemini API has variable latency (500ms - 3s)

**Solution**: Async parsing with loading state

**Implementation**:
1. User submits natural language expense
2. Frontend displays loading indicator
3. Backend calls Gemini API with structured prompt
4. Gemini returns JSON with extracted fields
5. Backend validates extracted data
6. Backend creates expense record
7. Frontend updates UI

**Failure Recovery**: If LLM parsing fails, fall back to manual form entry.

## State Consistency Model

### Consistency Guarantee: Eventual Consistency

**Problem**: System maintains state in two locations:
1. MySQL (business logic state)
2. Algorand (settlement state)

**Challenge**: Blockchain transaction may confirm after database insert fails, or vice versa.

### Consistency Scenarios

#### Scenario 1: Database Insert Success, Blockchain Confirmation Success
**State**: Consistent
**Action**: None required

#### Scenario 2: Database Insert Failure, Blockchain Confirmation Success
**State**: Inconsistent (transaction confirmed but not recorded)
**Detection**: Reconciliation job queries Algorand for transactions not in database
**Resolution**: Insert missing transaction record with `reconciled=true` flag

#### Scenario 3: Database Insert Success, Blockchain Confirmation Failure
**State**: Inconsistent (transaction recorded but not confirmed)
**Detection**: Transaction status remains `pending` beyond timeout threshold
**Resolution**: Mark transaction as `failed`, notify user

#### Scenario 4: Database Insert Success, Blockchain Confirmation Timeout
**State**: Unknown (transaction may confirm later)
**Detection**: Transaction status `pending` beyond 10s
**Resolution**: Background job polls Algorand every 5 minutes, updates status when confirmed

### Reconciliation Job

**Frequency**: Every 5 minutes

**Algorithm**:
```
1. Query database for transactions with status='pending' AND created_at < NOW() - 10 minutes
2. For each transaction:
   a. Query Algorand for transaction status
   b. If confirmed: UPDATE status='confirmed', block_round=X
   c. If not found: UPDATE status='failed'
3. Query Algorand for recent transactions to user wallets
4. For each Algorand transaction:
   a. Check if exists in database
   b. If not: INSERT with reconciled=true flag
```

**Failure Handling**: If reconciliation job fails, alert operations team. Manual intervention required.

## Rollback Mechanisms

### Database Rollback
**Mechanism**: MySQL transaction ROLLBACK
**Trigger**: Any error during transaction
**Guarantee**: ACID compliance ensures atomic rollback

### Blockchain Rollback
**Mechanism**: None (blockchain transactions are immutable)
**Mitigation**: Implement compensating transaction (reverse payment)
**Limitation**: Requires recipient cooperation

### Application State Rollback
**Mechanism**: Optimistic UI updates with revert on failure
**Implementation**:
```javascript
// Optimistic update
dispatch({ type: 'ADD_EXPENSE_PENDING', payload: expense });

try {
  const result = await api.post('/api/expenses', expense);
  dispatch({ type: 'ADD_EXPENSE_SUCCESS', payload: result });
} catch (error) {
  dispatch({ type: 'ADD_EXPENSE_FAILURE', payload: error });
  // Revert optimistic update
  dispatch({ type: 'REMOVE_EXPENSE', payload: expense.id });
}
```

## Performance Characteristics

### API Response Times (Target)
- Authentication: p95 < 200ms
- Expense creation: p95 < 300ms
- Balance calculation: p95 < 500ms
- Transaction submission: p95 < 1000ms (includes blockchain)

### Database Query Performance
- User lookup by auth0_sub: < 10ms (indexed)
- Split bill list: < 50ms (indexed on user_id)
- Expense list: < 100ms (indexed on split_bill_id)
- Balance calculation: < 200ms (in-memory aggregation)

### Blockchain Performance
- Transaction submission: 100-200ms
- Transaction confirmation: 4s average (1 block)
- Balance query: 50-100ms

### Bottlenecks
1. **Database connection pool**: Max 10 connections in serverless environment
2. **Blockchain confirmation**: 4s minimum latency
3. **LLM API**: 500ms - 3s variable latency
4. **Voice synthesis**: 1-2s per request

## Scalability Constraints

### Current Limits
- **Concurrent users**: ~1,000 (database connection pool limit)
- **Transactions per second**: ~100 (database write throughput)
- **Split bill participants**: ~100 (debt optimization algorithm not tested beyond)
- **Expenses per bill**: ~1,000 (balance calculation becomes slow)

### Scaling Strategy
1. **Database**: Implement read replicas for query offloading
2. **API**: Horizontal scaling via Vercel serverless auto-scaling
3. **Blockchain**: Implement transaction batching for high-volume scenarios
4. **Caching**: Add Redis for frequently accessed data (user profiles, balances)

## Failure Modes and Recovery

### Critical Failures

#### 1. Database Unavailable
**Impact**: All API requests fail
**Detection**: Health check endpoint returns 503
**Recovery**: 
- Automatic retry with exponential backoff
- Failover to read replica (if available)
- Alert operations team if downtime > 5 minutes

#### 2. Algorand Network Unavailable
**Impact**: Transaction submission fails
**Detection**: Algorand API returns timeout or 503
**Recovery**:
- Queue transactions in database with status='queued'
- Background job retries submission every 1 minute
- Alert operations team if downtime > 15 minutes

#### 3. Auth0 Service Unavailable
**Impact**: New logins fail, existing sessions continue
**Detection**: Auth0 API returns timeout or 503
**Recovery**:
- Display maintenance message to users
- Existing JWT tokens continue to work until expiration
- No automatic recovery (depends on Auth0)

### Non-Critical Failures

#### 4. LLM API Unavailable
**Impact**: Natural language expense parsing fails
**Detection**: Gemini API returns timeout or 503
**Recovery**:
- Fall back to manual form entry
- Retry LLM parsing in background
- No data loss

#### 5. Voice Synthesis Unavailable
**Impact**: Voice responses not generated
**Detection**: ElevenLabs API returns timeout or 503
**Recovery**:
- Return text-only response
- No retry (non-critical feature)

## Monitoring and Observability

### Required Metrics
- API response time (p50, p95, p99)
- Database query time
- Blockchain transaction confirmation time
- Error rate by endpoint
- Active user count
- Transaction volume
- Database connection pool utilization

### Required Alerts
- API error rate > 5% for 5 minutes
- Database connection pool > 80% for 5 minutes
- Blockchain transaction failure rate > 10%
- Auth0 authentication failure rate > 20%

### Logging Strategy
- Structured JSON logs
- Request ID tracing across services
- PII redaction (email, wallet addresses)
- Log retention: 30 days

## Production Deployment Checklist

- [ ] Security audit completed
- [ ] Load testing to 10,000 concurrent users
- [ ] Database backup and restore tested
- [ ] Disaster recovery plan documented
- [ ] Monitoring dashboards configured
- [ ] Alert thresholds configured
- [ ] Incident response playbook created
- [ ] Rate limiting implemented
- [ ] DDoS protection enabled
- [ ] SSL/TLS certificates configured
- [ ] Environment variables secured
- [ ] Database connection pooling optimized
- [ ] Blockchain transaction retry logic tested
- [ ] Reconciliation job tested
- [ ] Documentation complete

## Missing Visuals

1. **Component Interaction Diagram**: Detailed sequence diagram for each major flow
2. **State Machine Diagram**: Transaction lifecycle states
3. **Database ER Diagram**: Complete schema with relationships
4. **Deployment Architecture**: Multi-region setup with failover
5. **Monitoring Dashboard**: Example Grafana/Datadog dashboard

## Validation Notes

1. **Load Testing**: Performance characteristics are estimates, require validation under load
2. **Scalability Limits**: Participant limits (100) and expense limits (1,000) are untested assumptions
3. **Reconciliation Job**: Implementation exists but not tested in production
4. **Failure Recovery**: Automatic recovery mechanisms not fully implemented
5. **Monitoring**: Metrics defined but dashboards not configured
