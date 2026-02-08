# API Contract: GET /api/auth/me

## Endpoint
`GET /api/auth/me`

## Purpose
Get current authenticated user's profile information.

## Request
Authorization: Bearer {jwt-token}

No body required.

## Response (Success - 200)
```json
{
  "user": {
    "id": "uuid-string",
    "email": "user@example.com",
    "role": "owner",
    "isVerified": false
  }
}
```

## Response (Error - 401)
```json
{
  "error": "AuthenticationError",
  "message": "Invalid or missing token"
}
```

## Security
- Requires valid JWT in Authorization header
- Token validated on each request
- No rate limiting (lightweight endpoint)</content>
<parameter name="filePath">/Users/gersumasfaw/MarefiyaAI/specs/001-user-auth/contracts/me.yaml