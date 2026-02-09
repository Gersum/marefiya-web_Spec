# API Contract: POST /api/auth/register

## Endpoint
`POST /api/auth/register`

## Purpose
Register a new user account with email and password.

## Request
```json
{
  "email": "user@example.com",
  "password": "securepassword123",
  "name": "John Doe"  // optional
}
```

**Validation**:
- email: string, valid email format, max 255 chars
- password: string, min 8 chars, max 128 chars
- name: string, optional, max 100 chars

## Response (Success - 201)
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

## Response (Error - 400)
```json
{
  "error": "ValidationError",
  "message": "Email already exists" | "Invalid email format" | "Password too short"
}
```

## Response (Error - 429)
```json
{
  "error": "RateLimitError",
  "message": "Too many requests"
}
```

## Security
- Rate limited: 10 registrations per hour per IP
- Password hashed with bcrypt before storage
- Email uniqueness check
- No sensitive data in response</content>
<parameter name="filePath">/Users/gersumasfaw/MarefiyaAI/specs/001-user-auth/contracts/register.yaml