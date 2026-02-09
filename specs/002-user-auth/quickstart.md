# Quickstart: User Authentication System

## Prerequisites
- Node.js 18+
- MongoDB Atlas account (free tier available)
- Git

## Setup

1. **Clone and branch**
   ```bash
   git checkout 001-user-auth
   ```

2. **Install dependencies**
   ```bash
   cd marefiya-web
   npm install
   ```

3. **Environment setup**
   Create `.env.local`:
   ```env
   DATABASE_URL="mongodb+srv://username:password@cluster.mongodb.net/marefiya?retryWrites=true&w=majority"
   JWT_SECRET="your-super-secure-jwt-secret-here"
   NEXTAUTH_SECRET="same-as-jwt-or-different"
   NEXTAUTH_URL="http://localhost:3000"
   UPSTASH_REDIS_REST_URL="your-upstash-url"
   UPSTASH_REDIS_REST_TOKEN="your-upstash-token"
   ```

4. **Database setup**
   ```bash
   npx prisma generate
   npx prisma db push
   # Note: MongoDB doesn't support seeding via Prisma CLI
   # Create test users manually via API or MongoDB Compass
   ```

5. **Run development server**
   ```bash
   npm run dev
   ```

## Test the Feature

1. **Register a user**
   ```bash
   curl -X POST http://localhost:3000/api/auth/register \
     -H "Content-Type: application/json" \
     -d '{"email":"test@example.com","password":"password123"}'
   ```

2. **Login**
   ```bash
   curl -X POST http://localhost:3000/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"test@example.com","password":"password123"}'
   ```

3. **Access protected endpoint**
   ```bash
   curl http://localhost:3000/api/auth/me \
     -H "Authorization: Bearer YOUR_JWT_TOKEN"
   ```

## Key Files

- `app/api/auth/` - API routes
- `lib/auth.ts` - Auth utilities
- `components/auth/` - UI components
- `prisma/schema.prisma` - Database schema

## Troubleshooting

- **Database connection**: Check DATABASE_URL
- **JWT errors**: Verify JWT_SECRET is set
- **Rate limiting**: Check Upstash credentials
- **Build errors**: Run `npm run build` for type checking

## Next Steps

After testing, run `/speckit.tasks` to generate implementation tasks.</content>
<parameter name="filePath">/Users/gersumasfaw/MarefiyaAI/specs/001-user-auth/quickstart.md