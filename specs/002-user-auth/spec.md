# Feature Specification: User Authentication System

**Feature Branch**: `001-user-auth`  
**Created**: 2026-02-08  
**Status**: Draft  
**Input**: User description: "Specify the first major feature for the Marefiya web application: a secure, production-grade authentication system with role-based access control (RBAC), user registration/login/logout, and integration points for future Fayda verification.

User Value & Goals:
- Allow users to register and log in securely using email + password (for MVP).
- Issue JWT tokens with role and verification status in the payload.
- Support three roles: owner (can list/edit properties), moderator (can flag/deactivate users), admin (full control).
- Protect owner-scoped endpoints (e.g., /api/user/properties/*) so only authenticated owners or admins can access their own resources.
- Prepare the system for future Fayda eKYC integration: include isVerified boolean on user, and a placeholder flow where verified users get trust bonuses in matching later.
- Provide a simple /profile page showing user info (email, role, verification status) and a button/link to start verification (placeholder for now).

Key Behaviors & Acceptance Criteria:
- Registration (POST /api/auth/register): accepts { email, password, name? }, creates user with role='owner' by default, isVerified=false, hashes password (bcrypt), returns { user: {id, email, role, isVerified}, token }.
- Login (POST /api/auth/login): verifies credentials, returns same user + token on success, 401 on failure.
- Logout: client-side token clearance, with optional POST /api/auth/logout endpoint for consistency (server stateless for MVP).
- Me endpoint (GET /api/auth/me): requires Bearer token, returns current user info.
- RBAC Enforcement: In API route handlers, extract token from Authorization header, validate JWT (using jose or jsonwebtoken), check role and ownership (e.g., for PATCH /api/user/properties/[id], ensure property.ownerId === user.id or user.role === 'admin').
- Error handling: 401 Unauthorized (missing/invalid token), 403 Forbidden (wrong role or not owner), clear messages.
- Security: Use httpOnly + secure cookies for token storage if possible (or localStorage with caution), rate-limit auth endpoints, validate inputs (zod or similar), no password leaks in responses.
- Fayda Placeholder: Add a /api/verification/start endpoint (stub) that returns "Verification flow coming soon" or mock success for testing isVerified toggle (admin-only for now).
- Client-side: Use AuthContext (React Context) to hold user/token, provide login/register/logout functions, protect routes/components (e.g., redirect unauthenticated users from /list-property/manage).
- UI: Simple login/register forms using shadcn/ui (Input, Button, Card, Form), responsive, dark mode compatible.
- Database: Use Prisma to store users in MongoDB Atlas (model: id String @id @default(uuid()), email String @unique, passwordHash String, role String, isVerified Boolean @default(false), createdAt DateTime @default(now())).
- Token: JWT with payload { userId, email, role, isVerified, exp }, sign with strong secret from env (JWT_SECRET).

Non-Functional:
- Follow constitution rules: Next.js App Router, TypeScript, Server Components where possible, Tailwind + shadcn, Prisma for DB.
- Add basic error boundaries and loading states.
- Include unit tests for auth helpers (login/register logic, token validation).
- Make it extensible: easy to swap password auth with Fayda OIDC later (Fayda uses OIDC + eSignet as per official docs).

Technical Notes from Research:
- Fayda is built on MOSIP, supports OIDC/OAuth 2.0 for relying parties, provides real-time biometric auth and eKYC.
- Official docs: https://id.gov.et/api and https://nidp.atlassian.net/wiki/spaces/FAPIQ/pages/633733136/Fayda+Platform+API+Specification.
- For MVP, use email/password; later integrate Fayda via OIDC provider (eSignet) for higher trust.
- Keep auth stateless (JWT), but add refresh tokens in future iterations.

Output Structure:
- Detailed spec.md with sections: Overview, User Stories, Acceptance Criteria, API Contracts (request/response schemas), Security Considerations, Database Schema, Future Extensibility.
- Keep it focused, clear, and actionable for the next /speckit.plan step."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - User Registration and Login (Priority: P1)

As a new user, I want to register an account with email and password, then log in securely to access the platform.

**Why this priority**: This is the foundation for all authenticated features, enabling users to create accounts and access protected resources.

**Independent Test**: Can be fully tested by registering a new user, logging in, and verifying the JWT token contains correct user data. Delivers value by allowing secure access to the platform.

**Acceptance Scenarios**:

1. **Given** a new user provides valid email and password, **When** they submit registration, **Then** a user account is created with role 'owner', isVerified false, and a JWT token is returned.
2. **Given** a registered user provides correct email and password, **When** they submit login, **Then** they receive a valid JWT token with their user data.
3. **Given** a registered user provides incorrect credentials, **When** they attempt login, **Then** they receive a 401 Unauthorized error.

---

### User Story 2 - View User Profile (Priority: P2)

As an authenticated user, I want to view my profile information including email, role, and verification status.

**Why this priority**: Provides essential user self-service and visibility into account status, building on authentication.

**Independent Test**: Can be fully tested by logging in and accessing the /profile page or /api/auth/me endpoint, verifying correct user data is displayed.

**Acceptance Scenarios**:

1. **Given** an authenticated user, **When** they access their profile, **Then** they see their email, role, and verification status.
2. **Given** an unauthenticated user, **When** they try to access profile, **Then** they are redirected to login.

---

### User Story 3 - Start Verification Process (Priority: P3)

As a user, I want to initiate the verification process to become a verified user.

**Why this priority**: Prepares for future Fayda integration and trust bonuses in matching, though currently a placeholder.

**Independent Test**: Can be fully tested by accessing the verification start endpoint and receiving the placeholder response.

**Acceptance Scenarios**:

1. **Given** an authenticated user, **When** they start verification, **Then** they receive a placeholder message indicating the flow is coming soon.
2. **Given** an admin user, **When** they access verification start, **Then** they can toggle isVerified for testing purposes.

### Edge Cases

- What happens when user tries to register with an existing email? (Should return error)
- How does system handle expired JWT tokens? (401 error)
- What if user tries to access owner-scoped resource without ownership? (403 Forbidden)
- How to handle rate-limited auth attempts? (429 Too Many Requests)
- What happens if Fayda API is down during verification? (Graceful degradation to placeholder)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow users to register with email and password, creating a user with default role 'owner' and isVerified false.
- **FR-002**: System MUST allow registered users to log in with email and password, returning a JWT token on success.
- **FR-003**: System MUST provide a /api/auth/me endpoint that returns current user info for authenticated requests.
- **FR-004**: System MUST enforce RBAC, allowing owners to access their own resources and admins to access any.
- **FR-005**: System MUST provide a placeholder /api/verification/start endpoint for future Fayda integration.
- **FR-006**: System MUST protect routes/components, redirecting unauthenticated users to login.
- **FR-007**: System MUST handle logout by clearing client-side tokens, with optional POST /api/auth/logout endpoint for consistency.
- **FR-008**: System MUST validate inputs using schema validation (e.g., zod).
- **FR-009**: System MUST rate-limit authentication endpoints to prevent abuse.
- **FR-010**: System MUST store user data securely with hashed passwords.

### Key Entities *(include if feature involves data)*

- **User**: Represents a platform user with id (UUID), email (unique string), passwordHash (string), role (string: 'owner', 'moderator', 'admin'), isVerified (boolean), createdAt (datetime).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 95% of registration attempts with valid data succeed within 2 seconds.
- **SC-002**: 98% of login attempts with correct credentials succeed and return valid tokens.
- **SC-003**: 100% of unauthorized access attempts to protected endpoints result in appropriate 401/403 errors.
- **SC-004**: System maintains 99.9% uptime for authentication endpoints during normal operation.
- **SC-005**: Users can complete profile viewing in under 1 second after authentication.</content>
<parameter name="filePath">/Users/gersumasfaw/MarefiyaAI/.specify/specs/1-user-auth/spec.md