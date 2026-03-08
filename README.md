---
description: Enterprise-grade blockchain settlement platform for shared expense management
---

# Introduction

DormPay is a blockchain-native settlement platform that eliminates coordination overhead in shared expense management through algorithmic debt optimization and atomic transaction settlement on Algorand.

## For Investors and Judges

Read the [Executive Summary](executive-summary.md) for market opportunity, technical innovation thesis, and competitive differentiation.

## For Engineers

Start with [System Design](architecture/system-design.md) for architecture details, state management, and failure handling.

## What is DormPay?

DormPay combines automated expense management with blockchain-powered settlements, creating a seamless experience for students and roommates managing shared costs.

## Key Features

```mermaid
graph TD
    A[DormPay Platform] --> B[Smart Bill Splitting]
    A --> C[Blockchain Payments]
    A --> D[AI Assistant]
    A --> E[Analytics Dashboard]
    
    B --> B1[Auto-calculate shares]
    B --> B2[Track payments]
    
    C --> C1[Instant settlements]
    C --> C2[Low fees]
    
    D --> D1[Natural language]
    D --> D2[Voice auth]
    
    E --> E1[Spending insights]
    E --> E2[Transaction history]
    
    style A fill:#e3f2fd
    style B fill:#f3e5f5
    style C fill:#fff3e0
    style D fill:#ffe0b2
    style E fill:#c8e6c9
```

### Smart Bill Splitting
Automatically calculate and track shared expenses across multiple participants with real-time status updates.

### Blockchain Payments
Instant, low-fee settlements using Algorand blockchain via Pera Wallet integration.

### AI Assistant
Natural language financial queries with voice authentication powered by Google Gemini.

### Analytics Dashboard
Visual insights into spending patterns, transaction history, and expense categories.

{% hint style="info" %}
**New to DormPay?** Start with our [Quick Start Guide](getting-started/quick-start.md) to get up and running in 5 minutes.
{% endhint %}

## Quick Links

* [Getting Started](getting-started/installation.md)
* [Architecture Overview](architecture/overview.md)
* [API Reference](api/authentication.md)
* [Blockchain Integration](blockchain/algorand-setup.md)

## Technology Stack

* **Frontend:** React 19, Vite, Tailwind CSS, Zustand
* **Backend:** Node.js, Express, Sequelize, MySQL
* **Blockchain:** Algorand SDK, Pera Wallet
* **AI:** Google Gemini, ElevenLabs
* **Auth:** Auth0
* **Deployment:** Vercel

## Use Cases

* Student dormitory expense sharing
* Roommate bill management
* Group trip cost splitting
* Shared subscription tracking
* Utility bill distribution

## Community

* GitHub: [Your Repository]
* Issues: [Report bugs]
* Discussions: [Join community]

## License

MIT License - Free to use and modify
