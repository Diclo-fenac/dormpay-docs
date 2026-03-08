# Installation

This guide will help you set up DormPay on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

* Node.js 16 or higher
* npm or yarn
* MySQL 8.0 or higher
* Git

{% hint style="warning" %}
**Important:** Make sure your Node.js version is 16 or higher. You can check with `node --version`
{% endhint %}

## Clone Repository

```bash
git clone https://github.com/yourusername/dormpay.git
cd dormpay
```

## Backend Setup

### Install Dependencies

```bash
cd backend
npm install
```

### Configure Environment

Create `.env` file from example:

```bash
cp .env.example .env
```

Edit `.env` with your configuration:

{% tabs %}
{% tab title="Database" %}
```bash
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=campus_wallet
DB_PORT=3306
```
{% endtab %}

{% tab title="Auth0" %}
```bash
AUTH0_AUDIENCE=your-api-identifier
AUTH0_ISSUER_BASE_URL=https://your-domain.auth0.com
```
{% endtab %}

{% tab title="Algorand" %}
```bash
ALGOD_SERVER=https://testnet-api.algonode.cloud
ALGOD_PORT=443
INDEXER_SERVER=https://testnet-idx.algonode.cloud
INDEXER_PORT=443
```
{% endtab %}

{% tab title="AI Services" %}
```bash
GEMINI_API_KEY=your-gemini-key
ELEVENLABS_API_KEY=your-elevenlabs-key
```
{% endtab %}

{% tab title="Other" %}
```bash
FRONTEND_URL=http://localhost:5173
```
{% endtab %}
{% endtabs %}

### Database Setup

Create database and run migrations:

```bash
mysql -u root -p
CREATE DATABASE campus_wallet;
exit;

npm run db:migrate
```

### Start Backend Server

```bash
npm run dev
```

Backend will run on `http://localhost:8000`

## Frontend Setup

### Install Dependencies

```bash
cd frontend
npm install
```

### Configure Environment

Create `.env` file:

```bash
cp .env.example .env
```

Edit `.env`:

```bash
VITE_API_URL=http://localhost:8000
VITE_AUTH0_DOMAIN=your-domain.auth0.com
VITE_AUTH0_CLIENT_ID=your-client-id
VITE_AUTH0_AUDIENCE=your-api-identifier
```

### Start Frontend Server

```bash
npm run dev
```

Frontend will run on `http://localhost:5173`

## Verify Installation

1. Open `http://localhost:5173` in your browser
2. Check backend health: `http://localhost:8000/api/health`
3. View API docs: `http://localhost:8000/api/docs`

## Next Steps

* [Quick Start Guide](quick-start.md)
* [Configuration Details](configuration.md)
* [Algorand Setup](../blockchain/algorand-setup.md)
