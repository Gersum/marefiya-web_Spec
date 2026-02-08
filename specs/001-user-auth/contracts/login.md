# API Contract: POST /api/auth/login

## Endpoint
`POST /api/auth/login`

## Purpose
Authenticate user with email and password, return JWT token.

## Request
```json
{
  "email": "user@example.com",
  "password": "securepassword123"
}
```

**Validation**:
- email: string, valid email format
- password: string, required

## Response (Success - 200)
```json
{
  "user": {
    "id": "uuid-string",
    "email": "user@example.com",
    "role": "owner",
    "isVerified": false
  },
  "token": "jwt-token-string"
}
```

## Response (Error - 401)
```json
{
  "error": "AuthenticationError",
  "message": "Invalid credentials"
}
```

## Response (Error - 429)
```json
{
  "error": "RateLimitError",
  "message": "Too many login attempts"
}
```

## Security
- Rate limited: 5 attempts per minute per IP
- Account lockout after 10 failed attempts (future)
- Timing attack protection (constant-time comparison)
- No password hints in error messages</content>
<parameter name="filePath">/Users/gersumasfaw/MarefiyaAI/specs/001-user-auth/contracts/login.yaml