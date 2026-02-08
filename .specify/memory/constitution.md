<!--
Sync Impact Report
- Version change: 1.0.0 -> 1.1.0
- Modified principles: Stack Rules - Database changed from PostgreSQL to MongoDB Atlas
- Added sections: None
- Removed sections: None
- Templates requiring updates: None
- Follow-up TODOs: Update plan.md to reflect MongoDB Atlas usage
-->
# Marefiya Web Application Constitution

## Core Principles

### I. Inclusivity & Accessibility (NON-NEGOTIABLE)
- The platform MUST honor Fayda's one-person-one-identity principle and
	support all residents, including refugees, with UNHCR-compatible onboarding
	and custodian wallet flows for low-digital-literacy users.
- The user experience MUST be WCAG 2.1 compliant, mobile-first, and provide
	graceful degradation when Fayda or external services are unavailable.
- The product SHOULD provide contextual help and simple flows, with SMS/USSD
	fallback where feasible, to ensure inclusive access across Addis Ababa and
	similar urban contexts.
Rationale: Trust and access are core to the Ethiopian digital ecosystem and
must not exclude vulnerable or low-literacy users.

### II. Cultural Sensitivity in Matching (NON-NEGOTIABLE)
- Matching MUST reflect Ethiopian co-living norms using explicit weights and
	constraints, including cleanliness (0.22), sleep rhythm (0.18), fasting/diet
	compatibility (0.20), buna/social tolerance (0.15), resource resilience,
	commute realism, and payment cadence (3/6/12 months).
- The engine MUST cap any single trait influence at 0.25, and provide trait
	explanations; embeddings may be used for bios, but cultural traits must remain
	interpretable and auditable.
- The system MUST encourage communal living without enabling overcrowding and
	actively guard against debaloch-style piggy-backing.
Rationale: Cultural fit and fairness determine safety, retention, and trust in
roommate matching.

### III. Security & Privacy First (NON-NEGOTIABLE)
- The platform MUST follow OWASP, Ethiopian data laws, and GDPR-inspired
	principles: data minimization, consent logging, encryption in transit/rest,
	and privacy dashboards for users.
- KYC MUST use MFA, liveness-based biometrics (blink/head movement), risk-based
	tiers, and fraud detection signals (behavioral analytics) while storing only
	ephemeral media and a verification status or reference ID.
- Fayda API requests MUST be signed with HMAC and nonce-based replay protection
	with audit trails and bias/feature-drift checks on verification models.
Rationale: Verified trust is the core product differentiator and must be
privacy-preserving and resilient to fraud.

### IV. Production-Grade Excellence
- The system MUST achieve 99% uptime, <2s page loads, and scale for 1,000+
	concurrent sessions using hybrid rendering (SSG/ISR, SSR with caching, CSR
	for authenticated interactivity).
- Server Components/Actions MUST be preferred to reduce client bundle size;
	caching layers (Next.js, CDN, Redis, DB) are required for hot paths.
- Observability MUST include Sentry/LogRocket and uptime monitoring; testing
	MUST reach 80%+ coverage with Jest/RTL and API/integration suites.
Rationale: Reliability and performance are mandatory for trust and adoption.

### V. Sustainability & Ethics
- Matching MUST enforce fairness constraints (monotonicity on key traits such
	as cleanliness and fasting) and include bias audits and mitigation plans.
- Engineering MUST prioritize efficient compute, reduce polling, and prefer
	cache reuse to minimize environmental and cost impact.
Rationale: Ethical matching and sustainable operations are critical for long-
term trust and responsible growth.

## Vision & Mandate

- Build a secure, inclusive Ethiopian rental and roommate platform tailored to
	urban contexts like Addis Ababa, respecting local culture and resource
	constraints such as water/power outages.
- Raise trust through verified users and listings, targeting >70% verified
	users and >50% match success while supporting Digital Ethiopia 2025 goals.
- Provide advanced search and map discovery with reliable performance at scale
	and meaningful safeguards for safety and fraud prevention.

## Stack Rules & Metrics

### Stack Rules
- Framework: Next.js 16+ App Router; Server Components by default.
- Language: TypeScript everywhere; strict mode enabled.
- Styling/UI: Tailwind CSS with Shadcn/Radix primitives; no inline styles.
- Maps: React-Leaflet with public tiles (OSM/Esri/Stamen).
- Database: Prisma ORM + MongoDB Atlas (managed cloud database).
- Auth: Next-Auth or Lucia with JWT; include role and isVerified in token; RBAC
	enforced (owner: CRUD own assets; moderator: flag/deactivate; admin: full).
- Verification: Multi-step wizard (OCR, liveness, Fayda check); dev uses mocks;
	prod uses thresholds (face cosine >= 0.7, doc score >= 0.8).
- Matching: Weighted Euclidean + cosine similarity over traits/embeddings
	(MiniLM); trust bonus +8% for verified; weights optimized via LTR/Bayesian
	optimization; evaluate with NDCG and CTR.
- APIs: Route handlers only; public endpoints expose verified data; mutations
	use POST and require auth + rate limiting.
- Deployment: Vercel for hosting, Docker for local parity, CI/CD via GitHub
	Actions; Git Flow with main/develop/feature branches; conventional commits.

### Metrics & Evaluation
- Trust: Verification rate >70%, match success >50%, fraud incidents per 10k.
- Matching: NDCG@10, CTR, message starts, and monotonic gain on key traits.
- Performance: 99% uptime, <2s average page load, cache hit ratio, 1k+ users.
- Operations: Deployment lead time, incident response time, audit completion.
- Optimization: Monthly weight refinement; rollback if A/B tests regress.

## Governance

- This constitution supersedes conflicting guidance in specs, plans, or tasks.
- Amendments require a written proposal, rationale, and impact summary; changes
	MUST be reviewed in a PR and recorded with semantic versioning.
- Versioning policy: MAJOR for removals or incompatible principle changes,
	MINOR for new principles or material additions, PATCH for clarifications.
- Compliance review: Every plan/spec MUST include a constitution check; PRs
	MUST confirm adherence to principles, security requirements, and metrics.
- Exception process: Any deviation requires a documented rationale and a
	time-bounded remediation plan approved by the project owner.

**Version**: 1.1.0 | **Ratified**: 2026-02-08 | **Last Amended**: 2026-02-08
