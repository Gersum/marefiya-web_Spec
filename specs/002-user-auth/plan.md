# Implementation Plan: User Authentication System

**Branch**: `001-user-auth` | **Date**: 2026-02-08 | **Spec**: [specs/001-user-auth/spec.md](specs/001-user-auth/spec.md)
**Input**: Feature specification from `/specs/001-user-auth/spec.md`

## Summary

Implement secure user authentication with email/password, JWT tokens, RBAC (owner/moderator/admin), and Fayda verification placeholder. Use Next.js App Router, TypeScript, Prisma + MongoDB Atlas, Tailwind + shadcn/ui. Focus on production-grade security, extensibility for OIDC integration.

## Technical Context

**Language/Version**: TypeScript 5.3+ (Next.js 16+ requirement)  
**Primary Dependencies**: Next.js 16+, Prisma 5+, bcryptjs, jose, zod, tailwindcss, @shadcn/ui  
**Storage**: MongoDB Atlas (managed cloud database)  
**Testing**: Jest + React Testing Library, supertest for API  
**Target Platform**: Vercel (serverless), Node.js 18+  
**Project Type**: Web application (frontend + backend in Next.js)  
**Performance Goals**: <2s auth response, 99% uptime, <100ms token validation  
**Constraints**: Stateless JWT (no sessions), httpOnly cookies for security, rate limiting  
**Scale/Scope**: 1k+ concurrent users, 10k+ users, extensible to OIDC  

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

✅ Framework: Next.js 16+ App Router (matches constitution)  
✅ Language: TypeScript only (matches)  
✅ Styling: Tailwind + shadcn (matches)  
✅ Database: Prisma + MongoDB Atlas (matches updated constitution)  
✅ Auth: JWT with jose (constitution allows jose or next-auth)  
✅ Security: OWASP compliance, minimal data storage (matches)  
✅ Production: Hybrid rendering, caching, monitoring (matches)  
✅ Ethics: Fairness in RBAC, no bias (matches)  

No violations - all requirements align with constitution principles.

## Project Structure

### Documentation (this feature)

```text
specs/001-user-auth/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
marefiya-web/
├── app/                          # Next.js App Router
│   ├── api/auth/                 # Auth API routes
│   │   ├── login/route.ts
│   │   ├── register/route.ts
│   │   ├── me/route.ts
│   │   └── logout/route.ts
│   ├── api/verification/         # Fayda placeholder
│   │   └── start/route.ts
│   ├── profile/                  # Protected profile page
│   │   └── page.tsx
│   ├── login/                    # Login page
│   │   └── page.tsx
│   └── register/                 # Register page
│       └── page.tsx
├── components/                   # Reusable UI
│   ├── ui/                       # shadcn components
│   ├── auth/                     # Auth-specific components
│   └── providers/                # Context providers
├── lib/                          # Utilities
│   ├── auth.ts                   # Auth helpers
│   ├── db.ts                     # Prisma client
│   ├── validation.ts             # Zod schemas
│   └── middleware.ts             # Auth middleware
├── prisma/                       # Database
│   ├── schema.prisma
│   └── migrations/
└── tests/
    ├── unit/                     # Unit tests
    ├── integration/              # API tests
    └── e2e/                      # End-to-end tests
```

**Structure Decision**: Web application structure with Next.js App Router. API routes in app/api/, pages in app/, components modular. Follows constitution's modular structure.

## Complexity Tracking

No violations - feature aligns with constitution without complexity justifications.

## Phase 0: Outline & Research

### Extract unknowns from Technical Context
- JWT library choice: jose vs jsonwebtoken (constitution allows both)
- Cookie vs localStorage: httpOnly secure cookies preferred for security
- Rate limiting: Upstash Redis or next-rate-limit
- OIDC integration: NextAuth.js for future Fayda

### Generate and dispatch research agents
- Research: "Best practices for JWT in Next.js App Router with httpOnly cookies"
- Research: "OWASP authentication security for web apps"
- Research: "Fayda OIDC integration patterns with MOSIP/eSignet"

### Consolidate findings in research.md
- Decision: Use jose for JWT (smaller bundle, modern)
- Rationale: Better TypeScript support, smaller than jsonwebtoken
- Alternatives considered: jsonwebtoken (wider adoption but larger)
- Decision: httpOnly secure cookies for token storage
- Rationale: Prevents XSS attacks, CSRF protection via SameSite
- Alternatives considered: localStorage (convenient but vulnerable)
- Decision: Upstash for rate limiting (Vercel compatible)
- Rationale: Serverless Redis, easy integration
- Alternatives considered: next-rate-limit (in-memory, not scalable)

## Phase 1: Design & Contracts

### Extract entities from feature spec → data-model.md
- User: id (UUID), email (unique), passwordHash, role (enum), isVerified (boolean), createdAt, updatedAt

### Generate API contracts from functional requirements → contracts/
- POST /api/auth/register: request {email, password}, response {user, token}
- POST /api/auth/login: request {email, password}, response {user, token}
- GET /api/auth/me: response {user}
- POST /api/auth/logout: response {success}
- POST /api/verification/start: response {message} or {success, isVerified}

### Agent context update
- Run .specify/scripts/bash/update-agent-context.sh copilot
- Add new technologies: jose, Upstash, OIDC patterns

### Re-evaluate Constitution Check post-design
- Still passes - design follows all principles

## Phase 2: Implementation Planning

Ready for /speckit.tasks to generate detailed implementation tasks.
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
# [REMOVE IF UNUSED] Option 1: Single project (DEFAULT)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [REMOVE IF UNUSED] Option 2: Web application (when "frontend" + "backend" detected)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
