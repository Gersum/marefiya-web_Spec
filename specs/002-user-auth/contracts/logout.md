# API Contract: POST /api/auth/logout

## Endpoint
`POST /api/auth/logout`

## Purpose
Log out current user by clearing authentication tokens.

## Request
Authorization: Bearer {jwt-token} (optional, for validation)

No body required.

## Response (Success - 200)
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

## Security
- Stateless logout (client clears tokens)
- Optional token validation for consistency
- No rate limiting needed</content>
<parameter name="filePath">/Users/gersumasfaw/MarefiyaAI/specs/001-user-auth/contracts/logout.yaml