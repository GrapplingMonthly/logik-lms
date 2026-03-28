# CLAUDE.md — Franchise Coach Training Platform

> This file is the primary instruction set for building this project with Claude Code.
> It defines what to build, how to build it, and the rules to follow.
> Read this file completely before writing any code.

---

## What This Is

A lightweight, purpose-built LMS for a martial arts franchise with 6 locations and ~80 coaches. Coaches complete training courses, take quizzes, and earn certificates. Admins manage content and track progress. Location managers view their gym's data.

This is an internal operational tool, not a consumer SaaS product. Build only what's needed. Resist complexity.

---

## Tech Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Framework | Next.js 14 (App Router) | Full-stack; server components by default |
| Language | TypeScript (strict mode) | Required everywhere; no `any` types |
| Styling | Tailwind CSS | No custom CSS files; utility classes only |
| UI Components | shadcn/ui | Copy-paste components; no package dependency |
| Database | PostgreSQL via Neon | Managed by Vercel Postgres integration |
| ORM | Prisma | Type-safe queries; handle all DB access through Prisma |
| Auth | Custom (bcrypt + JWT) | No NextAuth. See Auth Pattern below |
| PDF Generation | @react-pdf/renderer | Server-side only; runs in API routes |
| Video | YouTube embeds | No video hosting; client provides YouTube URLs |
| Deployment | Vercel | Auto-deploy from GitHub main branch |
| Error Monitoring | Sentry (free tier) | Optional but recommended for production |

### What we are NOT using and why

| Excluded | Reason |
|----------|--------|
| NextAuth.js | Overkill for email/password with 3 roles; adds unnecessary abstraction |
| Cloudinary | YouTube embeds handle video; PDFs served from static files or Vercel Blob |
| jsPDF / html2canvas | Client-side PDF is fragile and browser-dependent; use server-side instead |
| Stripe | No payment model in Phase 1 |
| Any CSS-in-JS library | Tailwind handles everything |
| Any state management library | React state + server components are sufficient |

---

## Project Structure

```
franchise-lms/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx                    # Login form
│   │   └── layout.tsx                      # Auth layout (centered, no sidebar)
│   ├── (dashboard)/
│   │   ├── layout.tsx                      # Authenticated layout (sidebar + header)
│   │   ├── coach/
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx                # Coach home: enrolled courses, progress
│   │   │   ├── courses/
│   │   │   │   ├── page.tsx                # My courses list
│   │   │   │   └── [courseId]/
│   │   │   │       ├── page.tsx            # Course detail: lesson list, progress bar
│   │   │   │       ├── lessons/
│   │   │   │       │   └── [lessonId]/
│   │   │   │       │       └── page.tsx    # Lesson viewer (video/PDF/text)
│   │   │   │       └── quiz/
│   │   │   │           └── page.tsx        # Take quiz
│   │   │   └── certificates/
│   │   │       └── page.tsx                # My certificates list + download
│   │   ├── admin/
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx                # KPI cards, overview tables
│   │   │   ├── courses/
│   │   │   │   ├── page.tsx                # Course list (all statuses)
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx            # Create course form
│   │   │   │   └── [courseId]/
│   │   │   │       ├── page.tsx            # Edit course + manage lessons
│   │   │   │       ├── lessons/
│   │   │   │       │   ├── new/
│   │   │   │       │   │   └── page.tsx    # Add lesson form
│   │   │   │       │   └── [lessonId]/
│   │   │   │       │       └── page.tsx    # Edit lesson
│   │   │   │       └── quiz/
│   │   │   │           └── page.tsx        # Quiz builder (add/edit questions)
│   │   │   ├── users/
│   │   │   │   ├── page.tsx                # User list (filter by role, location)
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx            # Create user form
│   │   │   │   └── [userId]/
│   │   │   │       └── page.tsx            # Edit user
│   │   │   ├── enrollments/
│   │   │   │   └── page.tsx                # Manage enrollments (assign courses)
│   │   │   ├── locations/
│   │   │   │   └── page.tsx                # Manage locations
│   │   │   └── reports/
│   │   │       ├── page.tsx                # Reports hub
│   │   │       ├── completion/
│   │   │       │   └── page.tsx            # Completion by course
│   │   │       ├── locations/
│   │   │       │   └── page.tsx            # Completion by location
│   │   │       └── coaches/
│   │   │           └── page.tsx            # Coach progress detail
│   │   └── manager/
│   │       ├── dashboard/
│   │       │   └── page.tsx                # Location-filtered KPIs
│   │       └── reports/
│   │           ├── page.tsx                # Location-filtered reports
│   │           └── coaches/
│   │               └── page.tsx            # Coach progress (own location)
│   ├── verify/
│   │   └── [code]/
│   │       └── page.tsx                    # Public certificate verification
│   └── api/
│       ├── auth/
│       │   ├── login/route.ts
│       │   ├── logout/route.ts
│       │   └── me/route.ts
│       ├── courses/
│       │   ├── route.ts                    # GET (list), POST (create)
│       │   └── [courseId]/
│       │       ├── route.ts                # GET, PUT, DELETE
│       │       ├── lessons/
│       │       │   ├── route.ts            # GET (list), POST (create)
│       │       │   └── [lessonId]/
│       │       │       ├── route.ts        # GET, PUT, DELETE
│       │       │       └── complete/
│       │       │           └── route.ts    # POST (mark complete)
│       │       └── quiz/
│       │           ├── route.ts            # GET, POST (create/update quiz)
│       │           ├── submit/
│       │           │   └── route.ts        # POST (submit attempt)
│       │           └── attempts/
│       │               └── route.ts        # GET (attempt history)
│       ├── enrollments/
│       │   ├── route.ts                    # GET, POST
│       │   └── [enrollmentId]/
│       │       └── route.ts                # DELETE
│       ├── certificates/
│       │   ├── route.ts                    # GET (list)
│       │   ├── [certificateId]/
│       │   │   └── download/
│       │   │       └── route.ts            # GET (generate + return PDF)
│       │   └── verify/
│       │       └── [code]/
│       │           └── route.ts            # GET (public verification)
│       ├── users/
│       │   ├── route.ts                    # GET, POST
│       │   └── [userId]/
│       │       └── route.ts                # GET, PUT
│       ├── locations/
│       │   └── route.ts                    # GET, POST, PUT
│       └── reports/
│           ├── completion/route.ts         # GET
│           ├── locations/route.ts          # GET
│           ├── coaches/route.ts            # GET
│           ├── quiz-analytics/route.ts     # GET
│           └── export/route.ts             # GET (CSV download)
├── lib/
│   ├── db.ts                               # Prisma client singleton
│   ├── auth.ts                             # JWT sign/verify, password hash/compare, getCurrentUser()
│   ├── permissions.ts                      # Role-checking helpers
│   ├── certificates.ts                     # Certificate PDF generation logic
│   ├── utils.ts                            # Shared utilities (formatDate, generateCode, etc.)
│   └── validations.ts                      # Zod schemas for API input validation
├── components/
│   ├── ui/                                 # shadcn/ui components (Button, Card, Input, Table, etc.)
│   ├── layout/
│   │   ├── Sidebar.tsx                     # Role-based navigation sidebar
│   │   ├── Header.tsx                      # Top bar with user info + logout
│   │   └── MobileNav.tsx                   # Responsive mobile navigation
│   ├── course/
│   │   ├── CourseCard.tsx                   # Course summary card with progress bar
│   │   ├── CourseForm.tsx                   # Create/edit course form
│   │   ├── LessonList.tsx                   # Ordered lesson list with drag-reorder (admin)
│   │   ├── LessonViewer.tsx                 # Renders video/PDF/text based on type
│   │   └── ProgressBar.tsx                  # Visual progress indicator
│   ├── quiz/
│   │   ├── QuizBuilder.tsx                  # Admin: add/edit/reorder questions
│   │   ├── QuizPlayer.tsx                   # Coach: one question at a time
│   │   └── QuizResult.tsx                   # Score display + pass/fail + next steps
│   ├── certificate/
│   │   └── CertificateTemplate.tsx          # @react-pdf/renderer template
│   └── reports/
│       ├── KPICard.tsx                      # Stat card (number + label)
│       ├── DataTable.tsx                    # Sortable, filterable table
│       └── LocationFilter.tsx               # Dropdown filter for location
├── middleware.ts                            # Auth check + role-based route protection
├── prisma/
│   ├── schema.prisma                       # Database schema (source of truth)
│   └── seed.ts                             # Seed data: locations, users, sample course
├── public/
│   └── assets/
│       └── logo.png                        # Client logo (for certificates + UI)
├── .env.local                              # Environment variables (never commit)
├── .env.example                            # Template for env vars
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## Environment Variables

```bash
# .env.example — copy to .env.local and fill in values

# Database (Neon via Vercel Postgres)
DATABASE_URL="postgresql://user:pass@host/db?sslmode=require&pgbouncer=true"
DIRECT_DATABASE_URL="postgresql://user:pass@host/db?sslmode=require"

# Auth
JWT_SECRET="generate-a-random-64-character-string-here"

# App
NEXT_PUBLIC_APP_NAME="Franchise Academy"
NEXT_PUBLIC_APP_URL="https://your-domain.vercel.app"

# Error Monitoring (optional)
SENTRY_DSN=""
```

**Notes:**
- `DATABASE_URL` uses the pooled connection string (`?pgbouncer=true`). Used by the app at runtime.
- `DIRECT_DATABASE_URL` uses the direct connection string. Used only by Prisma for migrations (`npx prisma migrate`).
- `JWT_SECRET` must be at least 32 characters. Generate with: `openssl rand -base64 48`
- Never commit `.env.local`. The `.env.example` file documents required variables.

---

## Database Schema

The complete Prisma schema is in `prisma/schema.prisma`. Key design decisions:

### Entity Relationship Summary

```
User ──── belongs to ──── Location (many-to-one)
User ──── enrolled in ──── Course (many-to-many via Enrollment)
Course ── has many ──── Lesson (one-to-many, ordered by sortOrder)
Course ── has one ──── Quiz (one-to-one)
Quiz ──── has many ──── QuizQuestion (one-to-many, ordered)
User ──── attempts ──── Quiz (many-to-many via QuizAttempt)
User ──── earns ──── Certificate (one per passed course)
User ──── completes ──── Lesson (many-to-many via LessonCompletion)
```

### Schema Rules

- All IDs use `cuid()` (not UUID, not auto-increment). Shorter, URL-safe, sortable.
- All timestamps are UTC. Use `@default(now())` for created dates.
- Soft deletes via `isActive: Boolean` on User and Location. Courses use `status: ARCHIVED`.
- `Certificate.courseName` is intentionally denormalized — certificates are historical records that must not change if the course title is later edited.
- `QuizQuestion.options` is `Json` type storing `Array<{ text: string, isCorrect: boolean }>`. This avoids a separate options table for a simple multiple-choice model.
- `QuizAttempt.answers` is `Json` type storing `Array<{ questionId: string, selectedOption: number, correct: boolean }>`. Full attempt history in one read.
- Enforce `@@unique([userId, courseId])` on Enrollment to prevent double-enrollment.
- Enforce `@@unique([lessonId, userId])` on LessonCompletion to prevent duplicate completions.
- Enforce `@unique` on `Quiz.courseId` for one-quiz-per-course rule.

### Indexes

Every foreign key used in WHERE clauses has an explicit `@@index`. This matters for:
- `User.locationId` — filtering coaches by location
- `Lesson.courseId` — loading lessons for a course
- `QuizQuestion.quizId` — loading questions for a quiz
- `QuizAttempt.quizId` + `QuizAttempt.userId` — checking attempt history
- `Enrollment.courseId` + `Enrollment.userId` — checking enrollment status
- `Certificate.userId` — loading a coach's certificates
- `Certificate.verificationCode` — public verification lookup

---

## Auth Pattern

**No NextAuth. Custom JWT auth only.**

### How it works

1. **Login:** Coach submits email + password to `POST /api/auth/login`
2. **Verify:** Server checks email exists, compares password hash with `bcrypt.compare()`
3. **Issue token:** Server creates a JWT containing `{ userId, role, locationId }` signed with `JWT_SECRET`
4. **Set cookie:** Server sets the JWT as an `httpOnly`, `secure`, `sameSite: lax` cookie named `token`
5. **Middleware:** `middleware.ts` runs on every request, reads the cookie, verifies the JWT, and:
   - Redirects unauthenticated users to `/login`
   - Blocks access to role-inappropriate routes (see Route Protection below)
6. **API routes:** Each handler calls `getCurrentUser(request)` to get the authenticated user
7. **Logout:** `POST /api/auth/logout` clears the cookie

### Implementation files

**`lib/auth.ts`** — Core auth utilities:
```typescript
// Functions to implement:
hashPassword(password: string): Promise<string>        // bcrypt.hash with 12 rounds
comparePassword(password: string, hash: string): Promise<boolean>  // bcrypt.compare
signToken(payload: TokenPayload): string                // jose or jsonwebtoken
verifyToken(token: string): TokenPayload | null         // Verify + decode
getCurrentUser(request: Request): Promise<User | null>  // Read cookie → verify → fetch user from DB

// TokenPayload type:
type TokenPayload = {
  userId: string
  role: UserRole
  locationId: string | null
}
```

**`middleware.ts`** — Route protection:
```typescript
// Public routes (no auth required):
//   /login
//   /verify/[code] (certificate verification)
//   /api/auth/login
//   /api/certificates/verify/[code]

// Role-based route gating:
//   /admin/*     → ADMIN only
//   /manager/*   → ADMIN or LOCATION_MANAGER
//   /coach/*     → ADMIN, LOCATION_MANAGER, or COACH (any authenticated user)
//   /api/*       → authenticated (specific role checks happen in each route handler)
```

### Auth rules

- Passwords hashed with bcrypt, 12 salt rounds minimum
- JWT expires in 7 days (configurable)
- Cookie flags: `httpOnly: true`, `secure: true` (production), `sameSite: 'lax'`, `path: '/'`
- Never store passwords or tokens in localStorage
- Never expose password hashes in API responses
- Never include sensitive data in JWTs beyond userId, role, locationId
- Admin accounts are created via seed script or by another admin — no self-registration

---

## Roles & Permissions

Three fixed roles. No dynamic permissions. No RBAC library needed.

### Admin (full access)
- Create, edit, archive courses
- Create, edit, reorder lessons within courses
- Create and edit quizzes (questions, pass threshold, attempt limits)
- Create and edit user accounts (assign role + location)
- Enroll and unenroll coaches in courses
- View all dashboards and reports (all locations)
- Export reports to CSV
- Re-issue certificates
- Manage locations

### Location Manager (read-only, scoped to their location)
- View coaches assigned to their location
- View completion and progress reports for their location only
- Export reports for their location
- Cannot create or edit courses, quizzes, users, or enrollments

### Coach (consumer role)
- View courses they are enrolled in (published status only)
- View and complete lessons within enrolled courses
- Take quizzes for enrolled courses (subject to attempt limits)
- View their own quiz results and attempt history
- Download their own certificates
- Cannot see other coaches' data, draft courses, or any admin functionality

### Permission enforcement

**In middleware.ts:** Block route-level access by role prefix.

**In API route handlers:** Use a helper function:
```typescript
// lib/permissions.ts
function requireRole(user: User, allowed: UserRole[]): void
function requireSameLocation(user: User, targetLocationId: string): void
function canAccessCourse(user: User, courseId: string): Promise<boolean>
```

**In data queries:** Location managers always get a `WHERE locationId = user.locationId` filter appended automatically. Coaches always get a `WHERE userId = user.id` filter or enrollment check.

---

## Business Rules

These rules define system behavior. Enforce them in code, not just in the UI.

### Course lifecycle
- Courses have three statuses: `DRAFT`, `PUBLISHED`, `ARCHIVED`
- Only `PUBLISHED` courses are visible to coaches
- A course cannot be published without at least one lesson
- A course can be archived at any time (enrolled coaches keep access but no new enrollments)
- Archiving does not delete data; it hides the course from new enrollment and coach browsing

### Lesson completion
- A lesson is marked complete when the coach explicitly clicks "Mark Complete" or "Next Lesson"
- Course progress % = (completed lessons / total lessons) × 100
- Lesson completion is idempotent — completing an already-completed lesson has no effect
- Lessons must be completed in order (sequential access only; next lesson unlocks when previous is marked complete)

### Quiz rules
- Each course has at most one quiz, attached at the end
- The quiz becomes available only after all lessons in the course are marked complete
- Quiz pass threshold is configurable per quiz (default: 80%)
- Maximum attempts are configurable per quiz (default: 3; 0 = unlimited)
- Retake delay is configurable per quiz (default: 24 hours between attempts; 0 = no delay)
- When checking if a coach can retake: count previous attempts and check time since last attempt
- Quiz questions are presented one at a time to the coach
- After submission, coach sees their score and pass/fail status immediately
- Coaches cannot see correct answers for questions they got wrong (prevents sharing answers)

### Certificate issuance
- A certificate is automatically created when a coach passes a quiz
- Only one certificate per user per course (if they pass, retaking doesn't issue a new one)
- Certificate includes: coach full name, course title (at time of issue), date, score, verification code
- Verification code format: `CERT-` followed by 8 uppercase alphanumeric characters (e.g., `CERT-A1B2C3D4`)
- Certificates are downloadable as PDF from the coach dashboard
- Admins can re-issue (regenerate PDF) but this does not create a new certificate record
- The `/verify/[code]` page is public (no login required) — anyone with the code can verify

### Enrollment
- Admins enroll coaches in courses (coaches cannot self-enroll)
- A coach can only be enrolled in a course once (unique constraint)
- Enrolling a coach creates an Enrollment record with `completedAt: null`
- When a coach passes the quiz, set `Enrollment.completedAt` to the current timestamp
- Unenrolling a coach removes the enrollment but does NOT delete lesson completions, quiz attempts, or certificates (historical data is preserved)

---

## API Design Conventions

All API routes follow these patterns:

### Request/Response format
```typescript
// Success response
{ success: true, data: T }

// Error response
{ success: false, error: "Human-readable error message" }

// List response
{ success: true, data: T[], meta: { total: number, page?: number, limit?: number } }
```

### Input validation
- Use Zod schemas for all request body and query param validation
- Define schemas in `lib/validations.ts`
- Validate at the top of every API handler before any database calls
- Return 400 with a clear error message on validation failure

### HTTP status codes
- `200` — Success (GET, PUT)
- `201` — Created (POST)
- `204` — No content (DELETE)
- `400` — Bad request (validation failure)
- `401` — Unauthorized (no valid token)
- `403` — Forbidden (valid token but wrong role)
- `404` — Not found
- `409` — Conflict (duplicate enrollment, etc.)
- `429` — Too many requests (quiz retake cooldown not expired)
- `500` — Server error (catch-all; log to Sentry)

### Query parameters for list endpoints
- `?location=<locationId>` — filter by location
- `?status=<courseStatus>` — filter courses by status
- `?role=<userRole>` — filter users by role
- `?courseId=<courseId>` — filter enrollments/reports by course
- `?page=1&limit=20` — pagination (default: page 1, limit 20)
- `?search=<term>` — text search on name/title fields

### Location scoping
- Admin: no automatic filter (sees all locations)
- Location manager: API automatically filters by `user.locationId` — no client-side bypass possible
- Coach: API filters by `user.id` for personal data

---

## UI & UX Guidelines

### General principles
- This is for non-technical users. Every screen must be immediately understandable.
- Mobile-responsive is required. Coaches will likely use phones.
- Maximum 3 clicks to reach any destination from the dashboard.
- Use clear, action-oriented button labels ("Start Lesson", "Take Quiz", not "Submit" or "Proceed").
- Show loading states for all async operations.
- Show empty states with helpful messages ("No courses assigned yet. Contact your admin.").
- Show error states with plain-language explanations.

### Coach-facing UX
- Dashboard is the home screen. Show enrolled courses prominently with progress bars.
- Course view is a vertical lesson list. Current lesson is highlighted. Completed lessons have checkmarks.
- Lesson viewer is a single, focused content area. No distracting navigation. Clear "Complete & Next" button.
- Quiz is one question at a time with a progress indicator ("Question 3 of 10").
- Quiz result screen: large pass/fail indicator, score, and clear next action (download certificate or retake info).
- Certificates page: simple list with download buttons.

### Admin-facing UX
- Dashboard shows 3-4 KPI cards at top, then a course table and coach table below.
- Course creation is a single-page form (not a multi-step wizard). Add lessons inline.
- Quiz builder: add questions one at a time, reorder with drag or up/down buttons.
- User creation: single form with role dropdown and location dropdown.
- Enrollment: select a course, then check coaches to enroll (bulk-select by location).
- Reports: simple tables with location filter dropdown and CSV export button.

### Component patterns
- Use shadcn/ui `Card` for course cards, KPI cards
- Use shadcn/ui `Table` for data tables (courses, users, reports)
- Use shadcn/ui `Dialog` for confirmation modals (delete, unenroll)
- Use shadcn/ui `Select` for dropdowns (role, location, course status)
- Use shadcn/ui `Badge` for status indicators (DRAFT, PUBLISHED, PASSED, FAILED)
- Use shadcn/ui `Progress` for course progress bars
- Use `react-hook-form` + Zod for all forms (client-side validation matches server-side)
- Use `sonner` or shadcn/ui `Toast` for success/error notifications

---

## Certificate PDF Generation

### Approach
Server-side PDF generation using `@react-pdf/renderer` in an API route.

### Endpoint
`GET /api/certificates/[certificateId]/download`

### Flow
1. Coach clicks "Download Certificate" on their dashboard
2. Client requests the download endpoint
3. API verifies the certificate belongs to the requesting user (or user is admin)
4. API renders the certificate template with data using `@react-pdf/renderer`
5. API returns the PDF as a file download (`Content-Type: application/pdf`)

### Certificate template content
```
┌─────────────────────────────────────────┐
│           [FRANCHISE LOGO]              │
│                                         │
│     CERTIFICATE OF COMPLETION           │
│                                         │
│  This certifies that                    │
│                                         │
│       [COACH FULL NAME]                 │
│                                         │
│  has successfully completed              │
│                                         │
│       [COURSE TITLE]                    │
│                                         │
│  Date: [ISSUED DATE]                    │
│  Score: [SCORE]%                        │
│                                         │
│  Verification: [CERT-XXXXXXXX]          │
│                                         │
│  [FRANCHISE NAME]                       │
└─────────────────────────────────────────┘
```

### Implementation notes
- Template lives in `lib/certificates.ts` or `components/certificate/CertificateTemplate.tsx`
- Use `@react-pdf/renderer`'s `Document`, `Page`, `View`, `Text`, `Image` components
- Client logo loaded from `public/assets/logo.png`
- Set response headers: `Content-Disposition: attachment; filename="certificate-CERT-XXXXXXXX.pdf"`
- Cache the generated PDF buffer if performance is an issue (unlikely at this scale)

---

## Seed Data

The seed script (`prisma/seed.ts`) creates baseline data for development and client demos.

### What to seed

```
Locations (6):
  - Downtown LA
  - Santa Monica
  - Pasadena
  - Long Beach
  - Burbank
  - Irvine

Users:
  - 1 admin (admin@franchise.com / password: admin123)
  - 6 location managers (manager-downtown@franchise.com, etc.)
  - 12 coaches (2 per location, coach1-downtown@franchise.com, etc.)

Sample Course: "White Belt Fundamentals"
  - Lesson 1: "Welcome to BJJ" (VIDEO - placeholder YouTube URL)
  - Lesson 2: "Safety First" (TEXT - sample HTML content)
  - Lesson 3: "Basic Guard Position" (VIDEO - placeholder YouTube URL)
  - Lesson 4: "Essential Movements" (TEXT - sample HTML content)
  - Quiz: 5 sample multiple-choice questions, 80% pass threshold, 3 max attempts

Enrollments:
  - All 12 coaches enrolled in "White Belt Fundamentals"
  - 4 coaches with some lessons completed (varying progress)
  - 2 coaches with passed quiz + certificate issued
```

### Running the seed
```bash
npx prisma db seed
```

Configure in `package.json`:
```json
{
  "prisma": {
    "seed": "npx tsx prisma/seed.ts"
  }
}
```

---

## Build Order

Build in this exact sequence. Each step should be fully working before moving to the next. Do not skip ahead.

### Phase 1A — Foundation (first)
```
Step 1:  Project scaffolding
         - npx create-next-app@latest franchise-lms --typescript --tailwind --app --src=false
         - Install dependencies: prisma, @prisma/client, bcryptjs, jose, zod, @react-pdf/renderer
         - Install dev dependencies: @types/bcryptjs, tsx
         - Initialize shadcn/ui: npx shadcn-ui@latest init
         - Add commonly needed shadcn components: button, card, input, label, table,
           select, badge, dialog, dropdown-menu, toast, progress, tabs, separator

Step 2:  Prisma schema + initial migration
         - Create prisma/schema.prisma with full schema
         - Run: npx prisma migrate dev --name init
         - Verify tables created

Step 3:  Seed script
         - Create prisma/seed.ts with locations, users, sample course, enrollments
         - Run: npx prisma db seed
         - Verify data in database

Step 4:  Auth system
         - lib/db.ts (Prisma singleton)
         - lib/auth.ts (hash, compare, sign, verify, getCurrentUser)
         - lib/permissions.ts (requireRole, requireSameLocation)
         - POST /api/auth/login
         - POST /api/auth/logout
         - GET /api/auth/me
         - middleware.ts (route protection)
         - Verify: can login with seeded admin, cookie is set, middleware blocks unauthenticated access

Step 5:  Layout shell
         - (auth)/layout.tsx — centered layout for login
         - (dashboard)/layout.tsx — sidebar + header for authenticated pages
         - Sidebar.tsx — role-based navigation links
         - Header.tsx — user name, role badge, logout button
         - Login page with form
         - Verify: can login, see correct sidebar for role, logout works
```

### Phase 1B — Admin CRUD
```
Step 6:  Locations management
         - GET /api/locations
         - POST /api/locations (admin only)
         - PUT /api/locations (admin only)
         - Admin locations page: list + inline create/edit
         - Verify: admin can view, create, edit locations

Step 7:  User management
         - GET /api/users (admin: all; manager: own location)
         - POST /api/users (admin only)
         - PUT /api/users/[id] (admin only)
         - Admin users page: list with role/location filter
         - Admin create user page
         - Admin edit user page
         - Verify: admin can create a coach, assign to location, set role

Step 8:  Course management
         - GET /api/courses (admin: all; coach: enrolled published only)
         - POST /api/courses (admin only)
         - PUT /api/courses/[id] (admin only)
         - Admin courses page: list with status filter
         - Admin create course page
         - Admin edit course page (title, description, status)
         - Verify: admin can create course, change status to published

Step 9:  Lesson management
         - GET /api/courses/[id]/lessons
         - POST /api/courses/[id]/lessons (admin only)
         - PUT /api/courses/[id]/lessons/[lid] (admin only)
         - DELETE /api/courses/[id]/lessons/[lid] (admin only)
         - Lesson CRUD within the course edit page
         - Support lesson types: VIDEO (YouTube URL), PDF (URL), TEXT (rich text / HTML)
         - Sortable lesson order
         - Verify: admin can add lessons of each type, reorder, edit, delete

Step 10: Quiz builder
         - GET /api/courses/[id]/quiz
         - POST /api/courses/[id]/quiz (create or update quiz + questions)
         - Quiz builder UI on course edit page
         - Add questions with text + 4 options + mark correct answer
         - Set pass threshold, max attempts, retake delay
         - Reorder questions
         - Verify: admin can build a quiz with 5+ questions, configure settings
```

### Phase 1C — Coach Experience
```
Step 11: Coach dashboard
         - Coach dashboard page: KPI summary (completed / in progress / total)
         - List of enrolled courses with progress bars
         - Status badges (Not Started, In Progress, Completed)
         - Verify: seeded coach sees enrolled courses with correct progress

Step 12: Course viewer
         - Coach course detail page: ordered lesson list
         - Each lesson shows: title, type icon, completion status
         - Completed lessons have checkmark; current lesson is highlighted
         - Locked lessons (not yet unlocked) are visually grayed out
         - Verify: coach sees lessons in order with correct states

Step 13: Lesson viewer
         - Lesson page renders content by type:
           - VIDEO: YouTube iframe embed (responsive)
           - PDF: embedded PDF viewer (iframe or object tag) or download link
           - TEXT: rendered HTML content
         - "Mark Complete & Continue" button at bottom
         - POST /api/courses/[id]/lessons/[lid]/complete
         - After completion, redirect to next lesson (or back to course if last lesson)
         - Verify: coach can view each lesson type and mark complete

Step 14: Quiz taking
         - Quiz page: one question at a time
         - Progress indicator ("Question 3 of 10")
         - Select one answer, click "Next" (or "Submit" on last question)
         - POST /api/courses/[id]/quiz/submit — sends all answers
         - Server calculates score, determines pass/fail
         - Retake logic: check attempt count vs maxAttempts, check time since last attempt vs retakeDelay
         - Verify: coach can take quiz, see result, retake restrictions work

Step 15: Quiz result display
         - Show score (e.g., "You scored 85%")
         - Show pass/fail with appropriate styling
         - If passed: "Congratulations! Download your certificate below."
         - If failed with retakes remaining: "You can retake in 24 hours. Attempts remaining: 2"
         - If failed with no retakes: "Maximum attempts reached. Contact your admin."
         - Verify: all three states display correctly
```

### Phase 1D — Certificates & Enrollment
```
Step 16: Certificate generation
         - lib/certificates.ts — @react-pdf/renderer template
         - Auto-create Certificate record when quiz is passed (in quiz submit handler)
         - Generate verification code: CERT- + 8 random uppercase alphanumeric chars
         - GET /api/certificates/[id]/download — render PDF, return as download
         - Verify: passing quiz creates certificate; PDF downloads correctly

Step 17: Certificate UI
         - Coach certificates page: list of earned certificates
         - Each shows: course name, date, score, verification code, download button
         - Verify: coach can see and download their certificates

Step 18: Public verification
         - /verify/[code] page (no auth required)
         - GET /api/certificates/verify/[code]
         - Shows: coach name, course title, date, score (or "invalid code" if not found)
         - Verify: visiting /verify/CERT-XXXXXXXX shows certificate info

Step 19: Enrollment management
         - POST /api/enrollments (admin only — accepts userId + courseId, or array for bulk)
         - DELETE /api/enrollments/[id] (admin only)
         - GET /api/enrollments (admin: all; manager: own location)
         - Admin enrollments page:
           - Select a course from dropdown
           - See list of all coaches with checkbox
           - Filter coaches by location
           - "Enroll Selected" button
           - Show already-enrolled coaches (checked, disabled)
         - Verify: admin can enroll coaches in bulk, unenroll individual coaches
```

### Phase 1E — Dashboards & Reports
```
Step 20: Admin dashboard
         - KPI cards: total coaches, total courses (published), overall completion rate, completions this month
         - Courses table: title, enrolled count, completion %, status
         - Coaches table: name, location, courses completed, courses in progress
         - Location filter dropdown (filters both tables)
         - Verify: dashboard shows correct aggregated data

Step 21: Location manager dashboard
         - Same structure as admin dashboard
         - Automatically filtered to manager's location (no filter dropdown)
         - Verify: manager sees only their location's data

Step 22: Reports — completion by course
         - Table: course title, enrolled count, completed count, completion %, avg quiz score
         - Location filter
         - Verify: numbers match actual data

Step 23: Reports — completion by location
         - Table: location name, total coaches, courses assigned, avg completion %
         - Verify: location-level aggregation is correct

Step 24: Reports — coach progress
         - Table: coach name, location, courses enrolled, courses completed, last activity date
         - Filter by location, filter by course
         - Click coach name to see detail (which courses, which quizzes, scores)
         - Verify: individual coach data is accurate

Step 25: CSV export
         - GET /api/reports/export?type=completion|locations|coaches&location=xxx
         - Returns CSV file download
         - Verify: CSV opens in Excel with correct data
```

### Phase 1F — Polish & Launch
```
Step 26: Error handling
         - Error boundaries on all pages
         - Loading skeletons on data-fetching pages
         - Toast notifications for success/error on all mutations
         - 404 page
         - Unauthorized redirect with flash message

Step 27: Mobile responsive pass
         - Test all coach pages on mobile viewport (375px width)
         - Sidebar collapses to hamburger menu
         - Tables scroll horizontally on small screens
         - Quiz question layout stacks vertically
         - Lesson viewer is full-width

Step 28: Production prep
         - Add Sentry (if using)
         - Review all environment variables
         - Run prisma migrate deploy (not dev) for production
         - Test with production database connection
         - Verify Vercel deployment works

Step 29: Client testing
         - Create real admin account for client
         - Walk client through course creation flow
         - Have 3-5 real coaches test the experience
         - Collect and fix bugs

Step 30: Handoff
         - Client has admin access
         - GitHub repo shared
         - Environment variables documented
         - Backup: export seed script that can recreate base data
```

---

## Code Conventions

### TypeScript
- Strict mode enabled in tsconfig.json (`"strict": true`)
- No `any` types. Use `unknown` and narrow with type guards if needed.
- Define types/interfaces in the file where they're used, or in a shared `types/` directory if used across 3+ files.
- Use Zod schemas for runtime validation; infer TypeScript types from Zod schemas where possible.

### File naming
- Pages and layouts: `page.tsx`, `layout.tsx` (Next.js convention)
- Components: PascalCase (`CourseCard.tsx`)
- Utilities and libs: camelCase (`auth.ts`, `permissions.ts`)
- API routes: `route.ts` (Next.js convention)

### Components
- Server components by default. Only add `"use client"` when the component needs browser APIs, event handlers, or React hooks.
- Keep components small. If a component exceeds ~150 lines, break it into sub-components.
- Co-locate sub-components in the same directory when they're only used by one parent.

### API routes
- Every handler starts with: get current user → check permissions → validate input → execute logic → return response
- Wrap handler body in try/catch. Catch block returns 500 with generic message + logs the actual error.
- Use Prisma transactions for operations that touch multiple tables (e.g., quiz submit → create certificate → update enrollment).

### Prisma
- Import `prisma` from `lib/db.ts` (singleton pattern to avoid connection exhaustion in dev).
- Always select only the fields you need (use `select` or `include` explicitly, avoid returning full models with password hashes).
- Never expose `passwordHash` in any API response.

### Error handling
- API: return structured `{ success: false, error: "message" }` — never throw unhandled
- UI: use React error boundaries for unexpected crashes
- Forms: show inline validation errors below fields (from Zod schema validation)
- Network errors: toast notification with "Something went wrong. Please try again."

---

## Testing Checklist (Manual)

Before declaring Phase 1 complete, verify all of these:

### Auth
- [ ] Admin can login with correct credentials
- [ ] Coach can login with correct credentials
- [ ] Wrong password shows error message
- [ ] Unauthenticated user is redirected to /login
- [ ] Coach cannot access /admin/* routes
- [ ] Location manager cannot access /admin/* routes (except their dashboard)
- [ ] Logout clears session and redirects to /login

### Course management (admin)
- [ ] Admin can create a new course
- [ ] Admin can add VIDEO lesson (YouTube URL)
- [ ] Admin can add TEXT lesson (HTML content)
- [ ] Admin can add PDF lesson (URL)
- [ ] Admin can reorder lessons
- [ ] Admin can edit lesson content
- [ ] Admin can delete a lesson
- [ ] Admin can publish a course
- [ ] Draft courses are not visible to coaches

### Quiz (admin)
- [ ] Admin can create a quiz for a course
- [ ] Admin can add multiple-choice questions
- [ ] Admin can set pass threshold
- [ ] Admin can set max attempts
- [ ] Admin can set retake delay

### Coach experience
- [ ] Coach sees only enrolled courses on dashboard
- [ ] Progress bar reflects actual lesson completion
- [ ] Coach can view YouTube video lesson
- [ ] Coach can view text/HTML lesson
- [ ] Coach can view PDF lesson
- [ ] Coach can mark lesson complete
- [ ] Lessons unlock sequentially
- [ ] Quiz is unavailable until all lessons are complete
- [ ] Quiz presents one question at a time
- [ ] Quiz shows score after submission
- [ ] Passing quiz shows certificate download
- [ ] Failing quiz shows retake information
- [ ] Retake cooldown is enforced
- [ ] Max attempts are enforced
- [ ] Certificate PDF downloads with correct data

### Enrollment
- [ ] Admin can enroll a coach in a course
- [ ] Admin can bulk-enroll by location
- [ ] Admin can unenroll a coach
- [ ] Double-enrollment is prevented

### Reports
- [ ] Admin dashboard shows correct KPIs
- [ ] Course completion report has accurate numbers
- [ ] Location report shows correct per-location data
- [ ] Coach progress report shows individual status
- [ ] Location manager sees only their location's data
- [ ] CSV export downloads with correct data

### Certificate verification
- [ ] /verify/CERT-XXXXXXXX shows valid certificate details
- [ ] /verify/INVALID-CODE shows "not found" message
- [ ] Verification page works without login

### Responsive
- [ ] Coach dashboard works on mobile (375px)
- [ ] Lesson viewer works on mobile
- [ ] Quiz works on mobile
- [ ] Admin tables scroll horizontally on mobile

---

## Known Constraints

Accepted limitations for Phase 1. These are not bugs — they are intentional scope boundaries.

- Single quiz per course (cannot attach multiple quizzes)
- Multiple choice only (no fill-in-blank, matching, or essay questions)
- No email delivery (certificates are download-only)
- No automated reminders or notifications
- No prerequisite course enforcement (enforce via communication)
- No course versioning (edit in place)
- No bulk CSV user import (admin creates users individually)
- No real-time features (no WebSockets, no live updates)
- No file upload for lesson content (YouTube URLs, PDF URLs, or inline text only)
- No dark mode
- No i18n (English only)
- No audit log
- Sequential lesson access only (no skipping ahead)
- Quiz questions are text-only (no images in questions)

---

## Phase 2 Candidates (Do Not Build Yet)

These are documented for future reference. None of these should be built in Phase 1.

- Email delivery of certificates (Resend integration)
- Automated reminder emails for incomplete courses
- Bulk CSV user import
- Prerequisite course enforcement
- Recertification / certificate expiry
- Advanced quiz question types (images, matching, fill-in-blank)
- Course duplication for admins
- Audit logging (who changed what, when)
- File upload for lesson content (MP4, PDF upload to Vercel Blob)
- Discussion/comment features
- Gamification (badges, leaderboards)
- Mobile app wrapper (Capacitor or PWA)
- Integration with external tools (Stripe, Zapier, etc.)
- White-label / multi-tenant support
- Scheduled/drip lesson release
- Admin bulk actions (archive multiple courses, etc.)
