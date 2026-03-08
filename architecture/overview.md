# Architecture Overview

DormPay is built on a modern serverless architecture with clear separation between frontend, backend, and external services.

## System Architecture

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Browser[Browser]
        Pera[Pera Wallet]
        Mobile[Mobile App]
    end
    
    subgraph Frontend["Frontend Layer"]
        React[React 19 + Vite]
        Zustand[State Management]
        Auth0Client[Auth0 SDK]
        PeraSDK[Pera Wallet SDK]
    end
    
    subgraph Backend["Backend Layer"]
        Express[Node.js + Express]
        Sequelize[Sequelize ORM]
        JWT[JWT Validation]
        Swagger[API Docs]
    end
    
    subgraph Services["External Services"]
        MySQL[(MySQL Database)]
        Algorand[Algorand TestNet]
        Gemini[Google Gemini AI]
        ElevenLabs[ElevenLabs Voice]
    end
    
    Client -->|HTTPS| Frontend
    Frontend -->|REST API| Backend
    Backend --> MySQL
    Backend --> Algorand
    Backend --> Gemini
    Backend --> ElevenLabs
    
    style Client fill:#e3f2fd
    style Frontend fill:#f3e5f5
    style Backend fill:#fff3e0
    style Services fill:#e8f5e9
```

{% hint style="info" %}
**Architecture Pattern:** DormPay follows a serverless microservices architecture with clear separation of concerns between frontend, backend, and external services.
{% endhint %}

## Core Components

### Frontend Application

**Technology:** React 19 with Vite

**Responsibilities:**
* User interface rendering
* Client-side routing
* State management
* Wallet integration
* API communication

**Key Features:**
* Server-side rendering ready
* Hot module replacement
* Code splitting
* Optimized builds

### Backend API

**Technology:** Node.js with Express

**Responsibilities:**
* Business logic execution
* Database operations
* Authentication/authorization
* External service integration
* API documentation

**Key Features:**
* RESTful architecture
* JWT validation
* Request logging
* Error handling
* Swagger docs

### Database Layer

**Technology:** MySQL 8.0

**Responsibilities:**
* Persistent data storage
* Relational data management
* Transaction support
* Query optimization

**Key Features:**
* ACID compliance
* Foreign key constraints
* Indexed queries
* SSL connections

### Blockchain Layer

**Technology:** Algorand TestNet

**Responsibilities:**
* Payment processing
* Transaction verification
* Wallet management
* Balance queries

**Key Features:**
* Low transaction fees
* Fast finality (4 seconds)
* High throughput
* Secure consensus

### AI Services

**Technology:** Google Gemini + ElevenLabs

**Responsibilities:**
* Natural language processing
* Financial insights
* Voice synthesis
* Context understanding

**Key Features:**
* Real-time responses
* Multi-turn conversations
* Voice authentication
* Personalized context

## Data Flow

### User Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as Auth0
    participant B as Backend
    participant D as Database
    
    U->>F: Click "Login"
    F->>A: Redirect to Auth0
    A->>U: Show login page
    U->>A: Enter credentials
    A->>F: Return JWT token
    F->>F: Store token
    F->>B: API request + JWT
    B->>B: Validate JWT
    B->>D: Sync user profile
    D->>B: Profile saved
    B->>F: Success response
```

### Payment Transaction Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant P as Pera Wallet
    participant A as Algorand
    participant B as Backend
    participant R as Recipient
    
    U->>F: Initiate payment
    F->>F: Build transaction
    F->>P: Request signature
    P->>U: Approve transaction?
    U->>P: Approve
    P->>F: Signed transaction
    F->>A: Submit transaction
    A->>A: Validate & confirm
    A->>F: Transaction ID
    F->>B: Record transaction
    B->>R: Send notification
    B->>F: Success
```

### Split Bill Flow

```mermaid
flowchart TD
    A[User creates split bill] --> B[Backend creates bill record]
    B --> C[Add participants]
    C --> D[User adds expenses]
    D --> E[Backend recalculates shares]
    E --> F{All settled?}
    F -->|No| G[Participants settle via blockchain]
    G --> H[Backend tracks payment]
    H --> E
    F -->|Yes| I[Mark bill as settled]
    I --> J[Send notifications]
    
    style A fill:#e3f2fd
    style E fill:#fff3e0
    style I fill:#c8e6c9
```

## Deployment Architecture

### Serverless Deployment

Both frontend and backend are deployed on Vercel as serverless functions.

**Benefits:**
* Auto-scaling
* Zero server management
* Global CDN
* Automatic HTTPS
* Environment isolation

**Considerations:**
* Cold start latency
* Execution time limits
* Connection pooling
* Stateless design

### Database Hosting

MySQL database hosted on cloud provider (Aiven, PlanetScale, etc.)

**Features:**
* SSL/TLS encryption
* Automatic backups
* Connection pooling
* High availability

## Security Architecture

### Authentication

* Auth0 OAuth2/OIDC
* JWT Bearer tokens
* Token refresh mechanism
* Secure token storage

### Authorization

* Role-based access control
* Resource ownership validation
* Admin privilege checks
* Participant verification

### Data Protection

* SSL/TLS for all connections
* Database encryption at rest
* Secure environment variables
* Input validation and sanitization

### Blockchain Security

* Client-side transaction signing
* Private key never leaves wallet
* Transaction verification
* Address validation

## Scalability Considerations

### Horizontal Scaling

* Stateless backend design
* Database connection pooling
* CDN for static assets
* API rate limiting

### Performance Optimization

* Database query optimization
* Response caching
* Lazy loading
* Code splitting

### Monitoring

* Health check endpoints
* Error logging
* Performance metrics
* Transaction tracking

## Technology Decisions

### Why React?

* Component reusability
* Large ecosystem
* Strong community
* Modern features

### Why Node.js?

* JavaScript everywhere
* Async I/O performance
* NPM ecosystem
* Easy deployment

### Why Algorand?

* Low transaction fees
* Fast finality
* Developer-friendly
* Sustainable consensus

### Why MySQL?

* ACID compliance
* Mature ecosystem
* Relational data model
* Wide hosting support

## Next Steps

* [Frontend Architecture](frontend.md)
* [Backend Architecture](backend.md)
* [Database Schema](database.md)
* [Security Details](security.md)
