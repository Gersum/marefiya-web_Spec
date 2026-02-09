# Tasks: Authentication UI Pages

**Input**: Design documents from `/specs/001-auth-ui-pages/`
**Prerequisites**: plan.md (required), spec.md (required for user stories)

**Tests**: Tests are OPTIONAL and were not requested in the feature specification.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Web app**: `marefiya-web/` at repository root

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [x] T001 Confirm AuthProvider is wired in marefiya-web/app/layout.tsx
- [x] T002 [P] Define global UI theme tokens and shared styles in marefiya-web/app/globals.css

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core UI foundations required before user stories

- [x] T003 Update profile page to use shared component in marefiya-web/app/profile/page.tsx
- [x] T004 Disable header-based profile middleware in marefiya-web/middleware.ts

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Sign In Via Login Page (Priority: P1) 🎯 MVP

**Goal**: Provide a dedicated login page with validation, loading state, and successful profile access.

**Independent Test**: Visit /login, submit valid credentials, and reach /profile with user details visible.

### Implementation for User Story 1

- [x] T005 [US1] Build login form UI with email/password inputs in marefiya-web/app/login/page.tsx
- [x] T006 [US1] Add login submission handling, error messaging, and loading state in marefiya-web/app/login/page.tsx
- [x] T007 [US1] Add login/register cross-link and redirect to /profile on success in marefiya-web/app/login/page.tsx

**Checkpoint**: User Story 1 functional and independently testable

---

## Phase 4: User Story 2 - Create Account Via Register Page (Priority: P2)

**Goal**: Provide a registration page with validation, loading state, and successful sign-in flow.

**Independent Test**: Visit /register, submit a new email/password, and reach /profile with user details visible.

### Implementation for User Story 2

- [x] T008 [US2] Build registration form UI with email/password inputs in marefiya-web/app/register/page.tsx
- [x] T009 [US2] Add register submission handling, error messaging, and loading state in marefiya-web/app/register/page.tsx
- [x] T010 [US2] Add register/login cross-link and redirect to /profile on success in marefiya-web/app/register/page.tsx

**Checkpoint**: User Stories 1 and 2 functional and independently testable

---

## Phase 5: User Story 3 - Navigate From Home Page (Priority: P3)

**Goal**: Provide home page navigation to login and registration.

**Independent Test**: Load the home page and use navigation links to reach /login and /register.

### Implementation for User Story 3

- [x] T011 [US3] Add navigation links and hero copy on marefiya-web/app/page.tsx

**Checkpoint**: All user stories functional and independently testable

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [x] T012 [P] Refine profile UI layout and action buttons in marefiya-web/components/auth/Profile.tsx
- [x] T013 [P] Adjust form field sizing and responsive layout in marefiya-web/app/globals.css

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: Depend on Foundational phase completion
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational - Independent from US1 once auth flow is in place
- **User Story 3 (P3)**: Can start after Foundational - Independent from US1/US2

### Parallel Opportunities

- T002, T012, and T013 can run in parallel with other work if files do not conflict
- User stories can be developed in parallel after foundational tasks complete

---

## Parallel Example: User Story 1

```text
Task: T005 Build login form UI with email/password inputs in marefiya-web/app/login/page.tsx
Task: T006 Add login submission handling, error messaging, and loading state in marefiya-web/app/login/page.tsx
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently

### Incremental Delivery

1. Add User Story 1 → Test independently → Demo
2. Add User Story 2 → Test independently → Demo
3. Add User Story 3 → Test independently → Demo

---

## Notes

- [P] tasks = different files, no dependencies
- Each user story is independently completable and testable
- Avoid cross-story dependencies that break independence
