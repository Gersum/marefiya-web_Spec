# Tasks: User Authentication System

**Input**: Design documents from `/specs/001-user-auth/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: The examples below include test tasks. Tests are OPTIONAL - only include them if explicitly requested in the feature specification.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Web app**: `marefiya-web/` at repository root
- Paths shown below assume web app structure - adjust based on plan.md structure

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [X] T001 Create project structure per implementation plan
- [X] T002 Initialize Next.js 16 project with TypeScript dependencies
- [X] T003 [P] Configure linting and formatting tools

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

Examples of foundational tasks (adjust based on your project):

- [X] T004 Setup Prisma schema and migrations framework
- [X] T005 [P] Implement authentication/authorization framework with jose
- [X] T006 [P] Setup API routing and middleware structure in app/api/
- [X] T007 Create base User model/entities that all stories depend on
- [X] T008 Configure error handling and logging infrastructure
- [X] T009 Setup environment configuration management

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - User Registration and Login (Priority: P1) 🎯 MVP

**Goal**: Allow users to register an account with email and password, then log in securely.

**Independent Test**: Can be fully tested by registering a new user, logging in, and verifying the JWT token contains correct user data.

### Tests for User Story 1 (OPTIONAL - only if tests requested) ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T010 [P] [US1] Contract test for POST /api/auth/register in tests/contract/test_register.py
- [ ] T011 [P] [US1] Contract test for POST /api/auth/login in tests/contract/test_login.py
- [ ] T012 [P] [US1] Integration test for user registration and login journey in tests/integration/test_auth_flow.py

### Implementation for User Story 1

- [X] T013 [P] [US1] Create User model in prisma/schema.prisma
- [X] T014 [US1] Implement auth utilities (hash password, generate JWT) in lib/auth.ts
- [X] T015 [US1] Implement POST /api/auth/register in app/api/auth/register/route.ts
- [X] T016 [US1] Implement POST /api/auth/login in app/api/auth/login/route.ts
- [X] T017 [US1] Add validation and error handling for auth endpoints
- [X] T018 [US1] Add logging for user registration and login operations

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - View User Profile (Priority: P2)

**Goal**: Provide a simple /profile page showing user info (email, role, verification status) and a button/link to start verification.

**Independent Test**: Can be fully tested by logging in and accessing the /profile page or /api/auth/me endpoint, verifying correct user data is displayed.

### Tests for User Story 2 (OPTIONAL - only if tests requested) ⚠️

- [ ] T019 [P] [US2] Contract test for GET /api/auth/me in tests/contract/test_me.py
- [ ] T020 [P] [US2] Integration test for profile page access in tests/integration/test_profile.py

### Implementation for User Story 2

- [X] T021 [US2] Implement GET /api/auth/me in app/api/auth/me/route.ts
- [X] T022 [US2] Create /profile page in app/profile/page.tsx
- [X] T023 [US2] Create AuthContext provider in components/providers/AuthProvider.tsx
- [X] T024 [US2] Implement auth middleware for protected routes in lib/middleware.ts
- [X] T025 [US2] Add profile UI components using shadcn/ui in components/auth/Profile.tsx

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - Start Verification Process (Priority: P3)

**Goal**: Add a /api/verification/start endpoint (stub) that returns "Verification flow coming soon" or mock success for testing isVerified toggle.

**Independent Test**: Can be fully tested by accessing the verification start endpoint and receiving the placeholder response.

### Tests for User Story 3 (OPTIONAL - only if tests requested) ⚠️

- [ ] T026 [P] [US3] Contract test for POST /api/verification/start in tests/contract/test_verification_start.py
- [ ] T027 [P] [US3] Integration test for verification start flow in tests/integration/test_verification.py

### Implementation for User Story 3

- [X] T028 [US3] Implement POST /api/verification/start in app/api/verification/start/route.ts
- [X] T029 [US3] Add verification button/link to profile page
- [ ] T030 [US3] Implement admin toggle for isVerified (for testing)

**Checkpoint**: All user stories should now be independently functional

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T031 [P] Documentation updates in docs/
- [ ] T032 Code cleanup and refactoring
- [ ] T033 Performance optimization across all stories
- [ ] T034 [P] Additional unit tests (if requested) in tests/unit/
- [ ] T035 Security hardening (rate limiting, input validation)
- [X] T036 Run quickstart.md validation

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable

### Within Each User Story

- Tests (if included) MUST be written and FAIL before implementation
- Models before services
- Services before endpoints
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence