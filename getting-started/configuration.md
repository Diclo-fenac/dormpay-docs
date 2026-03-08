# Configuration

## Environment Variables

DormPay requires environment variables for both frontend and backend services.

## Backend Configuration

### Required Variables

{% tabs %}
{% tab title="Database" %}
```bash
# MySQL Database Connection
DB_HOST=your-mysql-host.com
DB_USER=your-db-user
DB_PASSWORD=your-secure-password
DB_NAME=campus_wallet
DB_PORT=3306

# SSL Configuration (Production)
DB_SSL=true
DB_CA_CERT=base64-encoded-certificate
```

**Notes**:
- Use managed MySQL service (Aiven, PlanetScale, AWS RDS)
- Enable SSL/TLS for production
- Use strong passwords (min 16 characters)
{% endtab %}

{% tab title="Authentication" %}
```bash
# Auth0 Configuration
AUTH0_AUDIENCE=https://api.dormpay.com
AUTH0_ISSUER_BASE_URL=https://your-tenant.auth0.com
```

**Setup**:
1. Create Auth0 account at https://auth0.com
2. Create new API in Auth0 dashboard
3. Copy API Identifier as AUTH0_AUDIENCE
4. Copy Domain as AUTH0_ISSUER_BASE_URL
{% endtab %}

{% tab title="Blockchain" %}
```bash
# Algorand Network Configuration
ALGOD_SERVER=https://testnet-api.algonode.cloud
ALGOD_PORT=443
ALGOD_TOKEN=

# Algorand Indexer
INDEXER_SERVER=https://testnet-idx.algonode.cloud
INDEXER_PORT=443
INDEXER_TOKEN=

# Funder Account (TestNet Only)
FUNDER_MNEMONIC=your-25-word-mnemonic-phrase
```

**Notes**:
- Use public AlgoNode endpoints for TestNet
- FUNDER_MNEMONIC is optional (for auto-funding new wallets)
- For MainNet, use private node or paid service
{% endtab %}

{% tab title="AI Services" %}
```bash
# Google Gemini API
GEMINI_API_KEY=your-gemini-api-key

# ElevenLabs Voice API
ELEVENLABS_API_KEY=your-elevenlabs-api-key
```

**Setup**:
- Gemini: https://makersuite.google.com/app/apikey
- ElevenLabs: https://elevenlabs.io/api
{% endtab %}

{% tab title="Email" %}
```bash
# SMTP Configuration (Optional)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
```

**Notes**:
- Required for email notifications
- Use app-specific password for Gmail
- Configure SPF/DKIM for production
{% endtab %}

{% tab title="Other" %}
```bash
# Frontend URL (CORS)
FRONTEND_URL=http://localhost:5173

# Node Environment
NODE_ENV=development

# Server Port
PORT=8000
```
{% endtab %}
{% endtabs %}

## Frontend Configuration

### Required Variables

Create `.env` file in `frontend/` directory:

```bash
# Backend API URL
VITE_API_URL=http://localhost:8000

# Auth0 Configuration
VITE_AUTH0_DOMAIN=your-tenant.auth0.com
VITE_AUTH0_CLIENT_ID=your-client-id
VITE_AUTH0_AUDIENCE=https://api.dormpay.com
```

### Auth0 Frontend Setup

1. Go to Auth0 Dashboard → Applications
2. Create new "Single Page Application"
3. Configure settings:
   - **Allowed Callback URLs**: `http://localhost:5173`
   - **Allowed Logout URLs**: `http://localhost:5173`
   - **Allowed Web Origins**: `http://localhost:5173`
4. Copy Client ID to `VITE_AUTH0_CLIENT_ID`

## Production Configuration

### Security Checklist

- [ ] Use strong database passwords (min 16 characters)
- [ ] Enable database SSL/TLS
- [ ] Use environment-specific Auth0 tenants
- [ ] Rotate API keys regularly
- [ ] Use secrets management (AWS Secrets Manager, Vault)
- [ ] Enable HTTPS only
- [ ] Configure CORS to production domain only
- [ ] Set NODE_ENV=production

### Vercel Deployment

1. Go to Vercel Dashboard → Project Settings
2. Navigate to Environment Variables
3. Add all backend variables
4. Set different values for Production/Preview/Development

### Database Configuration

**Connection Pooling** (Production):
```javascript
pool: {
  max: 2,        // Serverless: keep low
  min: 0,        // Release idle connections
  acquire: 10000,
  idle: 0,       // Close immediately
  evict: 5000    // Check every 5s
}
```

**Why Low Pool Size?**
- Serverless functions create new connections
- High pool size exhausts database connections
- Each function instance has its own pool

## Configuration Validation

### Backend Health Check

```bash
curl http://localhost:8000/api/health
```

Expected response:
```json
{
  "status": "ok",
  "timestamp": "2026-03-08T10:00:00.000Z"
}
```

### Database Connection Test

```bash
cd backend
npm run db:migrate
```

Expected output:
```
✅ Database connection established
✅ Database synced
```

### Auth0 Configuration Test

```bash
curl -X POST https://your-tenant.auth0.com/oauth/token \
  -H 'content-type: application/json' \
  -d '{
    "client_id":"YOUR_CLIENT_ID",
    "client_secret":"YOUR_CLIENT_SECRET",
    "audience":"YOUR_API_IDENTIFIER",
    "grant_type":"client_credentials"
  }'
```

Expected response:
```json
{
  "access_token": "eyJhbGc...",
  "token_type": "Bearer",
  "expires_in": 86400
}
```

## Troubleshooting

### Database Connection Failed

**Error**: `SequelizeConnectionError: connect ECONNREFUSED`

**Solutions**:
1. Verify DB_HOST is correct
2. Check database is running
3. Verify firewall allows connection
4. Check database credentials

### Auth0 Token Validation Failed

**Error**: `UnauthorizedError: Invalid token`

**Solutions**:
1. Verify AUTH0_AUDIENCE matches API identifier
2. Verify AUTH0_ISSUER_BASE_URL includes `https://`
3. Check token hasn't expired
4. Verify Auth0 API is enabled

### Algorand Connection Failed

**Error**: `Network request failed`

**Solutions**:
1. Verify ALGOD_SERVER URL is correct
2. Check internet connection
3. Try alternative endpoint: `https://testnet-api.4160.nodely.io`
4. Check Algorand network status

### CORS Error

**Error**: `Access-Control-Allow-Origin header is missing`

**Solutions**:
1. Verify FRONTEND_URL matches frontend domain
2. Check CORS configuration in backend
3. Ensure credentials: true if using cookies
4. Verify frontend makes requests to correct API URL

## Next Steps

- [Quick Start Guide](quick-start.md)
- [System Design](../architecture/system-design.md)
- [Security Architecture](../architecture/security.md)
