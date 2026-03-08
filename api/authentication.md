# Authentication

DormPay uses Auth0 for authentication with JWT Bearer tokens.

## Overview

All API requests require authentication using JWT tokens obtained from Auth0.

## Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Auth0
    participant Backend
    
    User->>Frontend: Login
    Frontend->>Auth0: Authenticate
    Auth0->>Frontend: JWT Token
    Frontend->>Backend: API Request + Token
    Backend->>Backend: Validate JWT
    Backend->>Frontend: Response
    
    Note over Frontend,Backend: Token included in all requests
```

## Getting Access Token

### Frontend (React)

```javascript
import { useAuth0 } from '@auth0/auth0-react';

const { getAccessTokenSilently } = useAuth0();

const token = await getAccessTokenSilently();
```

### Making Authenticated Requests

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: process.env.VITE_API_URL
});

api.interceptors.request.use(async (config) => {
  const token = await getAccessTokenSilently();
  config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Use the API
const response = await api.get('/api/users/profile');
```

## Request Headers

Include the JWT token in the Authorization header:

```http
GET /api/users/profile HTTP/1.1
Host: api.dormpay.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

## Token Validation

The backend validates tokens using Auth0 configuration:

```javascript
const { auth } = require('express-oauth2-jwt-bearer');

const checkJwt = auth({
  audience: process.env.AUTH0_AUDIENCE,
  issuerBaseURL: process.env.AUTH0_ISSUER_BASE_URL,
  tokenSigningAlg: 'RS256'
});

app.use('/api', checkJwt);
```

## User Identification

The backend extracts user identity from the JWT:

```javascript
// Token contains 'sub' claim (Auth0 user ID)
const userSub = req.auth.payload.sub;

// Find user in database
const user = await User.findOne({ 
  where: { auth0_sub: userSub } 
});
```

## Error Responses

{% tabs %}
{% tab title="401 Unauthorized" %}
Missing or invalid token:

```json
{
  "error": "Invalid or missing authentication token"
}
```
{% endtab %}

{% tab title="403 Forbidden" %}
Valid token but insufficient permissions:

```json
{
  "error": "You are not authorized to access this resource"
}
```
{% endtab %}
{% endtabs %}

{% hint style="danger" %}
**Security:** Never expose JWT tokens in logs, URLs, or client-side storage. Always use HTTPS in production.
{% endhint %}

## Token Refresh

Auth0 automatically handles token refresh. The `getAccessTokenSilently` function:

* Returns cached token if valid
* Refreshes token if expired
* Prompts login if refresh fails

## Security Best Practices

### Never Expose Tokens

* Don't log tokens
* Don't store in localStorage (use memory)
* Don't include in URLs

### Token Expiration

Tokens expire after 24 hours. The SDK handles refresh automatically.

### HTTPS Only

Always use HTTPS in production to prevent token interception.

## Testing Authentication

### Get Test Token

For development, you can get a token manually:

```bash
curl --request POST \
  --url https://YOUR_DOMAIN.auth0.com/oauth/token \
  --header 'content-type: application/json' \
  --data '{
    "client_id":"YOUR_CLIENT_ID",
    "client_secret":"YOUR_CLIENT_SECRET",
    "audience":"YOUR_API_IDENTIFIER",
    "grant_type":"client_credentials"
  }'
```

### Test API with Token

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:8000/api/users/profile
```

## Next Steps

* [Users API](users.md)
* [Wallet API](wallet.md)
* [Security Architecture](../architecture/security.md)
