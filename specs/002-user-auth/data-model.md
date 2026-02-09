# Data Model: User Authentication System

## User Entity

**Purpose**: Represents authenticated users in the Marefiya platform with role-based access control and verification status.

**Fields**:
- `id`: UUID (primary key, generated)
- `email`: String (unique, indexed, max 255 chars)
- `passwordHash`: String (bcrypt hash, required)
- `role`: Enum ('owner', 'moderator', 'admin') (default 'owner')
- `isVerified`: Boolean (default false, for Fayda verification)
- `createdAt`: DateTime (auto-generated)
- `updatedAt`: DateTime (auto-updated)

**Relationships**:
- One-to-many with Properties (future: ownerId foreign key)
- One-to-many with Bookings (future: userId foreign key)

**Validation Rules**:
- Email: Valid email format, unique
- Password: Min 8 chars, hashed before storage
- Role: Must be one of enum values
- isVerified: Boolean, defaults to false

**Indexes**:
- email (unique)
- role (for RBAC queries)
- isVerified (for filtering verified users)

**Constraints**:
- No null values except optional fields
- Email uniqueness enforced at DB level
- Soft deletes not implemented (hard delete for GDPR compliance)

**Future Extensions**:
- Add refreshToken field for refresh token storage
- Add lastLoginAt for security monitoring
- Add profile fields (name, phone) when needed</content>
<parameter name="filePath">/Users/gersumasfaw/MarefiyaAI/specs/001-user-auth/data-model.md