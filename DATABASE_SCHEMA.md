# DATABASE_SCHEMA.md — Franchise Coach Training Platform

> Complete database schema definition for the LMS platform.
> This is the authoritative reference for the data model.
> The Prisma schema in `prisma/schema.prisma` should match this document exactly.

---

## Entity Relationship Diagram

```
┌──────────┐       ┌────────────┐       ┌──────────┐
│ Location │───┐   │    User    │   ┌───│  Course  │
│          │   │   │            │   │   │          │
│ id       │   └──▶│ locationId │   │   │ id       │
│ name     │       │ id         │   │   │ title    │
│ city     │       │ email      │   │   │ status   │
│ state    │       │ role       │   │   │          │
│ isActive │       │ isActive   │   │   │          │
└──────────┘       └─────┬──────┘   │   └────┬─────┘
                         │          │        │
              ┌──────────┼──────────┘        │
              │          │                   │
              ▼          ▼                   │
        ┌────────────────────┐               │
        │    Enrollment      │               │
        │                    │               │
        │ userId + courseId  │ (unique)       │
        │ enrolledAt         │               │
        │ completedAt        │               │
        └────────────────────┘               │
                                             │
                    ┌────────────────────────┘
                    │
                    ▼
              ┌──────────┐       ┌────────────────┐
              │  Lesson  │       │      Quiz      │
              │          │       │                │
              │ courseId  │       │ courseId        │ (unique — one per course)
              │ title    │       │ passThreshold  │
              │ type     │       │ maxAttempts    │
              │ content  │       │ retakeDelay    │
              │ sortOrder│       │                │
              └────┬─────┘       └───────┬────────┘
                   │                     │
                   ▼                     ▼
        ┌──────────────────┐   ┌──────────────────┐
        │ LessonCompletion │   │  QuizQuestion    │
        │                  │   │                  │
        │ lessonId + userId│   │ quizId           │
        │ completedAt      │   │ questionText     │
        └──────────────────┘   │ options (JSON)   │
                               │ sortOrder        │
                               └──────────────────┘
                                         │
              ┌──────────────────────────┘
              │
              ▼
        ┌──────────────────┐       ┌──────────────────┐
        │   QuizAttempt    │       │   Certificate    │
        │                  │       │                  │
        │ quizId + userId  │       │ userId           │
        │ score            │       │ courseId         │
        │ passed           │       │ courseName       │ (denormalized)
        │ answers (JSON)   │       │ verificationCode │ (unique)
        │ completedAt      │       │ score            │
        └──────────────────┘       │ issuedAt         │
                                   └──────────────────┘
```

---

## Complete Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_DATABASE_URL")
}

// ─────────────────────────────────────────────────────
// ENUMS
// ─────────────────────────────────────────────────────

enum UserRole {
  ADMIN
  LOCATION_MANAGER
  COACH
}

enum CourseStatus {
  DRAFT
  PUBLISHED
  ARCHIVED
}

enum LessonType {
  VIDEO       // YouTube embed URL
  PDF         // URL to hosted PDF
  TEXT        // Rich text / HTML content
}

// ─────────────────────────────────────────────────────
// USERS & AUTH
// ─────────────────────────────────────────────────────

model User {
  id             String    @id @default(cuid())
  email          String    @unique
  passwordHash   String
  firstName      String
  lastName       String
  role           UserRole  @default(COACH)
  locationId     String?
  location       Location? @relation(fields: [locationId], references: [id])
  isActive       Boolean   @default(true)
  createdAt      DateTime  @default(now())
  updatedAt      DateTime  @updatedAt

  enrollments    Enrollment[]
  quizAttempts   QuizAttempt[]
  certificates   Certificate[]

  @@index([locationId])
  @@index([role])
}

// ─────────────────────────────────────────────────────
// LOCATIONS
// ─────────────────────────────────────────────────────

model Location {
  id        String   @id @default(cuid())
  name      String   @unique
  city      String?
  state     String?
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())

  users     User[]
}

// ─────────────────────────────────────────────────────
// COURSES
// ─────────────────────────────────────────────────────

model Course {
  id          String       @id @default(cuid())
  title       String
  description String?
  duration    Int?         // Estimated total minutes
  status      CourseStatus @default(DRAFT)
  sortOrder   Int          @default(0)
  createdAt   DateTime     @default(now())
  updatedAt   DateTime     @updatedAt

  lessons     Lesson[]
  quiz        Quiz?
  enrollments Enrollment[]
}

// ─────────────────────────────────────────────────────
// LESSONS
// ─────────────────────────────────────────────────────

model Lesson {
  id        String     @id @default(cuid())
  courseId   String
  course    Course     @relation(fields: [courseId], references: [id], onDelete: Cascade)
  title     String
  type      LessonType
  content   String     // YouTube URL, PDF URL, or HTML content
  sortOrder Int        @default(0)
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt

  completions LessonCompletion[]

  @@index([courseId])
}

model LessonCompletion {
  id          String   @id @default(cuid())
  lessonId    String
  lesson      Lesson   @relation(fields: [lessonId], references: [id], onDelete: Cascade)
  userId      String
  completedAt DateTime @default(now())

  @@unique([lessonId, userId])
  @@index([userId])
}

// ─────────────────────────────────────────────────────
// QUIZZES
// ─────────────────────────────────────────────────────

model Quiz {
  id             String   @id @default(cuid())
  courseId        String   @unique   // Enforces one quiz per course
  course         Course   @relation(fields: [courseId], references: [id], onDelete: Cascade)
  passThreshold  Int      @default(80)   // Percentage required to pass
  maxAttempts    Int      @default(3)    // 0 = unlimited attempts
  retakeDelay    Int      @default(24)   // Hours between retakes; 0 = no cooldown
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  questions      QuizQuestion[]
  attempts       QuizAttempt[]
}

model QuizQuestion {
  id            String   @id @default(cuid())
  quizId        String
  quiz          Quiz     @relation(fields: [quizId], references: [id], onDelete: Cascade)
  questionText  String
  options       Json     // Array<{ text: string, isCorrect: boolean }>
  sortOrder     Int      @default(0)
  createdAt     DateTime @default(now())

  @@index([quizId])
}

model QuizAttempt {
  id          String   @id @default(cuid())
  quizId      String
  quiz        Quiz     @relation(fields: [quizId], references: [id], onDelete: Cascade)
  userId      String
  user        User     @relation(fields: [userId], references: [id])
  score       Int      // Percentage score (0-100)
  passed      Boolean
  answers     Json     // Array<{ questionId: string, selectedOption: number, correct: boolean }>
  startedAt   DateTime @default(now())
  completedAt DateTime @default(now())

  @@index([quizId, userId])
  @@index([userId])
}

// ─────────────────────────────────────────────────────
// ENROLLMENTS
// ─────────────────────────────────────────────────────

model Enrollment {
  id          String    @id @default(cuid())
  userId      String
  user        User      @relation(fields: [userId], references: [id])
  courseId     String
  course      Course    @relation(fields: [courseId], references: [id], onDelete: Cascade)
  enrolledAt  DateTime  @default(now())
  completedAt DateTime? // Set when coach passes the course quiz

  @@unique([userId, courseId])
  @@index([courseId])
  @@index([userId])
}

// ─────────────────────────────────────────────────────
// CERTIFICATES
// ─────────────────────────────────────────────────────

model Certificate {
  id               String   @id @default(cuid())
  userId           String
  user             User     @relation(fields: [userId], references: [id])
  courseId          String
  courseName       String   // Denormalized: frozen at time of issuance
  verificationCode String   @unique
  score            Int      // Quiz score at time of pass
  issuedAt         DateTime @default(now())

  @@index([userId])
  @@index([verificationCode])
}
```

---

## Model Details

### User

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| id | String | PK, cuid() | Auto-generated |
| email | String | Unique | Used for login; lowercase enforced in app layer |
| passwordHash | String | Required | bcrypt hash, 12 salt rounds. **Never return in API responses** |
| firstName | String | Required | |
| lastName | String | Required | |
| role | UserRole | Default: COACH | ADMIN, LOCATION_MANAGER, or COACH |
| locationId | String? | FK → Location | Null for admins (they see all locations) |
| isActive | Boolean | Default: true | Soft delete; inactive users cannot login |
| createdAt | DateTime | Auto | |
| updatedAt | DateTime | Auto | |

**Business rules:**
- Each coach and location manager belongs to exactly one location
- Admins have `locationId = null` and are not scoped to any location
- Deactivating a user (`isActive = false`) preserves all their data but blocks login
- Email must be unique across the entire system regardless of role

### Location

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| id | String | PK, cuid() | |
| name | String | Unique | Display name (e.g., "Downtown LA") |
| city | String? | Optional | For display/filtering |
| state | String? | Optional | For display/filtering |
| isActive | Boolean | Default: true | Inactive locations hidden from dropdowns |
| createdAt | DateTime | Auto | |

**Business rules:**
- 6 locations at launch; can add more
- Deactivating a location does not deactivate its users (handle separately)
- Location name is the primary display identifier

### Course

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| id | String | PK, cuid() | |
| title | String | Required | Displayed to coaches and in certificates |
| description | String? | Optional | Course overview shown on course card |
| duration | Int? | Optional | Estimated minutes; display only, not enforced |
| status | CourseStatus | Default: DRAFT | DRAFT → PUBLISHED → ARCHIVED |
| sortOrder | Int | Default: 0 | Controls display order in course lists |
| createdAt | DateTime | Auto | |
| updatedAt | DateTime | Auto | |

**Business rules:**
- Only PUBLISHED courses are visible to coaches
- Cannot publish without at least one lesson
- ARCHIVED courses are hidden from new enrollment but remain accessible to already-enrolled coaches
- Deleting a course cascades to lessons, quiz, and enrollments

### Lesson

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| id | String | PK, cuid() | |
| courseId | String | FK → Course | Cascading delete |
| title | String | Required | Lesson title |
| type | LessonType | Required | VIDEO, PDF, or TEXT |
| content | String | Required | Varies by type (see below) |
| sortOrder | Int | Default: 0 | Determines lesson sequence |
| createdAt | DateTime | Auto | |
| updatedAt | DateTime | Auto | |

**Content field by type:**
- `VIDEO`: Full YouTube URL (e.g., `https://www.youtube.com/watch?v=abc123`). App extracts embed URL.
- `PDF`: Full URL to a hosted PDF file. Rendered in an iframe or with a download link.
- `TEXT`: HTML string. Rendered directly in the lesson viewer. Supports headings, paragraphs, images, lists.

**Business rules:**
- Lessons are accessed sequentially (lesson N+1 unlocks when lesson N is completed)
- sortOrder determines the sequence; gaps are fine (10, 20, 30)
- Deleting a lesson cascades to its LessonCompletion records

### LessonCompletion

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| id | String | PK, cuid() | |
| lessonId | String | FK → Lesson | Cascading delete |
| userId | String | Required | The coach who completed |
| completedAt | DateTime | Auto | When the lesson was marked complete |

**Constraints:**
- `@@unique([lessonId, userId])` — a coach can only complete a lesson once
- Completion is idempotent: re-completing an already-completed lesson is a no-op

### Quiz

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| id | String | PK, cuid() | |
| courseId | String | FK → Course, Unique | **One quiz per course** |
| passThreshold | Int | Default: 80 | Percentage required to pass (0-100) |
| maxAttempts | Int | Default: 3 | Maximum allowed attempts; 0 = unlimited |
| retakeDelay | Int | Default: 24 | Hours required between attempts; 0 = immediate |
| createdAt | DateTime | Auto | |
| updatedAt | DateTime | Auto | |

**Business rules:**
- The quiz is only available after all lessons in the course are completed
- Pass threshold applies to the percentage of correct answers (e.g., 8/10 = 80%)
- maxAttempts of 0 means unlimited retakes
- retakeDelay of 0 means the coach can retake immediately after failing

### QuizQuestion

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| id | String | PK, cuid() | |
| quizId | String | FK → Quiz | Cascading delete |
| questionText | String | Required | The question displayed to coaches |
| options | Json | Required | `Array<{ text: string, isCorrect: boolean }>` |
| sortOrder | Int | Default: 0 | Question display order |
| createdAt | DateTime | Auto | |

**Options JSON structure:**
```json
[
  { "text": "To defend yourself", "isCorrect": false },
  { "text": "To control your opponent", "isCorrect": true },
  { "text": "To escape", "isCorrect": false },
  { "text": "To rest", "isCorrect": false }
]
```

**Rules:**
- Exactly one option should have `isCorrect: true` (enforced in application layer, not DB)
- Typically 4 options per question, but not hardcoded
- Questions are presented one at a time to coaches in sortOrder sequence

### QuizAttempt

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| id | String | PK, cuid() | |
| quizId | String | FK → Quiz | Cascading delete |
| userId | String | FK → User | The coach who attempted |
| score | Int | Required | Percentage score (0-100) |
| passed | Boolean | Required | True if score >= passThreshold |
| answers | Json | Required | `Array<{ questionId: string, selectedOption: number, correct: boolean }>` |
| startedAt | DateTime | Auto | When the attempt began |
| completedAt | DateTime | Auto | When the attempt was submitted |

**Answers JSON structure:**
```json
[
  { "questionId": "clx1abc...", "selectedOption": 1, "correct": false },
  { "questionId": "clx2def...", "selectedOption": 2, "correct": true },
  { "questionId": "clx3ghi...", "selectedOption": 0, "correct": true }
]
```

**Business rules:**
- `selectedOption` is the zero-based index into the question's options array
- The server calculates `correct` and `score` — never trust client-submitted scores
- A passing attempt triggers: (1) certificate creation, (2) enrollment.completedAt update
- Coaches cannot see which specific answers were correct/incorrect (prevents answer sharing)

### Enrollment

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| id | String | PK, cuid() | |
| userId | String | FK → User | |
| courseId | String | FK → Course | Cascading delete |
| enrolledAt | DateTime | Auto | |
| completedAt | DateTime? | Null until passed | Set when coach passes the quiz |

**Constraints:**
- `@@unique([userId, courseId])` — cannot double-enroll
- Unenrolling deletes this record but preserves LessonCompletions, QuizAttempts, and Certificates

### Certificate

| Field | Type | Constraints | Notes |
|-------|------|-------------|-------|
| id | String | PK, cuid() | |
| userId | String | FK → User | The coach who earned it |
| courseId | String | Required | Reference to the course (not FK — preserved if course deleted) |
| courseName | String | Required | **Denormalized** — course title frozen at issuance |
| verificationCode | String | Unique | Format: `CERT-` + 8 uppercase alphanumeric chars |
| score | Int | Required | Quiz score at time of pass |
| issuedAt | DateTime | Auto | |

**Why courseName is denormalized:** A certificate is a permanent record. If the admin renames a course from "White Belt Fundamentals" to "Beginner Fundamentals" next year, certificates already issued should still say "White Belt Fundamentals". This is the same reason a diploma shows the university's name at the time of graduation.

**Business rules:**
- One certificate per user per course (check before creating)
- Verification code is globally unique
- The `/verify/[code]` endpoint is public — no auth required
- Admins can re-issue (regenerate the PDF) but this does not create a new certificate record

---

## Design Decisions & Rationale

### Why cuid() instead of UUID or auto-increment?
- Shorter than UUIDs (25 chars vs 36), more URL-friendly
- Sortable by creation time (unlike UUID v4)
- No sequential guessing (unlike auto-increment)
- Native Prisma support

### Why JSON columns for quiz options and answers?
- Options and answers are always read/written as a complete unit
- They don't need individual row-level queries or joins
- A normalized `QuizOption` table would require 4 extra rows per question × N questions × join overhead
- At 80 users with 10-question quizzes, storage is negligible
- If advanced question analytics are needed later (e.g., "which option is most commonly selected"), the JSON can be queried with Postgres JSON operators or extracted into a separate table at that point

### Why no foreign key from Certificate to Course?
- `courseId` on Certificate is stored as a plain String, not a Prisma relation
- This means deleting a course does not cascade-delete certificates
- Certificates are permanent records that survive course deletion or archiving
- The `courseName` denormalization further insulates certificates from course changes

### Why soft deletes for users and locations but status-based for courses?
- Users and locations are binary: active or inactive. A boolean is the simplest model.
- Courses have a lifecycle: DRAFT → PUBLISHED → ARCHIVED. A status enum captures this naturally.
- Soft-deleted users keep their historical data intact (quiz attempts, certificates) while being blocked from login.

### Why no separate `QuizAnswer` join table?
- Each QuizAttempt stores its full answer set as a JSON array
- This makes displaying attempt history a single read (no joins)
- At this scale, the denormalization cost is zero
- If per-question analytics become important, answers can be extracted into a normalized table in Phase 2

---

## Indexes Explained

| Index | On | Purpose |
|-------|----|---------|
| `User.email` | Unique index | Login lookup |
| `User.locationId` | Standard | Filter coaches by location (manager/admin views) |
| `User.role` | Standard | Filter users by role in admin panel |
| `Lesson.courseId` | Standard | Load all lessons for a course |
| `LessonCompletion.userId` | Standard | Load all completions for a coach |
| `LessonCompletion.[lessonId, userId]` | Unique | Prevent duplicate completions |
| `QuizQuestion.quizId` | Standard | Load all questions for a quiz |
| `QuizAttempt.[quizId, userId]` | Composite | Check attempt count and last attempt time for a coach on a quiz |
| `QuizAttempt.userId` | Standard | Load all attempts for a coach |
| `Enrollment.[userId, courseId]` | Unique | Prevent double-enrollment |
| `Enrollment.courseId` | Standard | Count enrollments per course (reports) |
| `Enrollment.userId` | Standard | Load all enrollments for a coach |
| `Certificate.userId` | Standard | Load certificates for a coach |
| `Certificate.verificationCode` | Unique | Public verification lookup |

---

## Migration Commands

```bash
# Create initial migration (development)
npx prisma migrate dev --name init

# Apply migrations to production
npx prisma migrate deploy

# Reset database (development only — destroys all data)
npx prisma migrate reset

# Generate Prisma client after schema changes
npx prisma generate

# Open Prisma Studio (visual database browser)
npx prisma studio

# Seed database
npx prisma db seed
```

---

## Common Queries Reference

These are the most frequent database operations, provided as a reference for implementation.

### Get coach's enrolled courses with progress
```typescript
const enrollments = await prisma.enrollment.findMany({
  where: { userId: coachId },
  include: {
    course: {
      include: {
        lessons: { select: { id: true }, orderBy: { sortOrder: 'asc' } },
        quiz: { select: { id: true } },
      },
    },
  },
});

// For each enrollment, count completed lessons:
const completions = await prisma.lessonCompletion.findMany({
  where: { userId: coachId },
  select: { lessonId: true },
});
```

### Check if coach can take quiz
```typescript
// 1. All lessons completed?
const totalLessons = await prisma.lesson.count({ where: { courseId } });
const completedLessons = await prisma.lessonCompletion.count({
  where: { userId: coachId, lesson: { courseId } },
});
const allLessonsComplete = completedLessons >= totalLessons;

// 2. Attempt limits
const quiz = await prisma.quiz.findUnique({ where: { courseId } });
const attempts = await prisma.quizAttempt.findMany({
  where: { quizId: quiz.id, userId: coachId },
  orderBy: { completedAt: 'desc' },
});

const attemptsUsed = attempts.length;
const canRetake = quiz.maxAttempts === 0 || attemptsUsed < quiz.maxAttempts;

// 3. Cooldown check
const lastAttempt = attempts[0];
const cooldownExpired = !lastAttempt ||
  (Date.now() - lastAttempt.completedAt.getTime()) > quiz.retakeDelay * 3600 * 1000;

// 4. Already passed?
const alreadyPassed = attempts.some(a => a.passed);
```

### Admin completion report by course
```typescript
const courses = await prisma.course.findMany({
  where: { status: 'PUBLISHED' },
  include: {
    enrollments: {
      select: {
        completedAt: true,
        user: { select: { locationId: true } },
      },
    },
    _count: { select: { enrollments: true } },
  },
});

// Compute completion % per course:
// enrolled = course._count.enrollments
// completed = course.enrollments.filter(e => e.completedAt !== null).length
// rate = (completed / enrolled) * 100
```

### Location manager scoped query
```typescript
// Always filter by the manager's locationId
const coaches = await prisma.user.findMany({
  where: {
    role: 'COACH',
    locationId: currentUser.locationId, // Enforced server-side
    isActive: true,
  },
  include: {
    enrollments: { include: { course: true } },
    certificates: true,
  },
});
```
