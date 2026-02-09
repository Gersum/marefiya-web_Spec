# API Contract: POST /api/verification/start

## Endpoint
`POST /api/verification/start`

## Purpose
Initiate user verification process (Fayda placeholder).

## Request
Authorization: Bearer {jwt-token}

No body required.

## Response (Success - 200, Placeholder)
```json
{
  "message": "Verification flow coming soon. Please check back later."
}
```

## Response (Success - 200, Admin Test Mode)
```json
{
  "success": true,
  "isVerified": true,
  "message": "Verification completed (test mode)"
}
```

## Response (Error - 401)
```json
{
  "error": "AuthenticationError",
  "message": "Invalid or missing token"
}
```

## Response (Error - 403)
```json
{
  "error": "ForbiddenError",
  "message": "Admin access required for test mode"
}
```

## Security
- Requires authentication
- Admin-only for test isVerified toggle
- Placeholder for future Fayda integration</content>
<parameter name="filePath">/Users/gersumasfaw/MarefiyaAI/specs/001-user-auth/contracts/verification-start.yaml