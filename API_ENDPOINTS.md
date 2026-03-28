# API_ENDPOINTS.md — Franchise Coach Training Platform

> Complete API contract for all backend routes.
> Every API route follows the conventions defined here.
> Implement routes in the order they appear in the Build Order section of CLAUDE.md.

---

## Conventions

### Base URL
```
https://{domain}/api
```

### Response Format

All endpoints return JSON with a consistent shape:

```typescript
// Single resource
{ success: true, data: T }

// List of resources
{ success: true, data: T[], meta: { total: number, page: number, limit: number } }

// Error
{ success: false, error: "Human-readable error message" }
```

### Authentication

All routes require authentication via JWT cookie unless marked **[PUBLIC]**.

The JWT is set as an `httpOnly` cookie named `token` by the login endpoint. Every API handler reads this cookie and calls `getCurrentUser(request)` to get the authenticated user.

### Authorization Labels

Each endpoint is labeled with the roles that can access it:

- **[ADMIN]** — Admin only
- **[ADMIN, MANAGER]** — Admin or location manager (manager data is auto-scoped to their location)
- **[COACH]** — The authenticated coach (accessing their own data)
- **[ANY]** — Any authenticated user
- **[PUBLIC]** — No authentication required

### Input Validation

All request bodies and query parameters are validated with Zod schemas before any database access. Invalid input returns `400` with the validation error message.

### Pagination

List endpoints accept optional pagination parameters:
```
?page=1&limit=20
```
- `page` — 1-indexed page number (default: 1)
- `limit` — items per page (default: 20, max: 100)

### Filtering

List endpoints accept optional filter parameters as query strings. Filters are documented per-endpoint.

### Status Codes

| Code | Meaning | When |
|------|---------|------|
| 200 | Success | GET, PUT |
| 201 | Created | POST (new resource created) |
| 204 | No Content | DELETE |
| 400 | Bad Request | Validation failure |
| 401 | Unauthorized | No valid token / expired token |
| 403 | Forbidden | Valid token but insufficient role |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate (e.g., double-enrollment, existing email) |
| 429 | Too Many Requests | Quiz retake cooldown not expired |
| 500 | Server Error | Unexpected error (logged to Sentry) |

---

## Auth Endpoints

### POST /api/auth/login — [PUBLIC]

Authenticate a user and set a JWT cookie.

**Request body:**
```json
{
  "email": "coach@franchise.com",
  "password": "securepassword"
}
```

**Success response (200):**
```json
{
  "success": true,
  "data": {
    "id": "clx1abc...",
    "email": "coach@franchise.com",
    "firstName": "John",
    "lastName": "Smith",
    "role": "COACH",
    "locationId": "clx2def...",
    "locationName": "Downtown LA"
  }
}
```
Also sets `token` cookie (httpOnly, secure, sameSite: lax, maxAge: 7 days).

**Error responses:**
- `400` — Missing email or password
- `401` — Invalid email or password (use the same message for both to avoid email enumeration)
- `403` — Account is deactivated (`isActive: false`)

**Implementation notes:**
- Lookup user by email (case-insensitive: `email.toLowerCase()`)
- Compare password with `bcrypt.compare()`
- If `user.isActive === false`, reject with 403
- Sign JWT with `{ userId, role, locationId }`
- Never return `passwordHash` in the response

---

### POST /api/auth/logout — [ANY]

Clear the authentication cookie.

**Request body:** None

**Success response (200):**
```json
{
  "success": true,
  "data": { "message": "Logged out" }
}
```

Clears the `token` cookie by setting it with `maxAge: 0`.

---

### GET /api/auth/me — [ANY]

Return the currently authenticated user's profile.

**Success response (200):**
```json
{
  "success": true,
  "data": {
    "id": "clx1abc...",
    "email": "coach@franchise.com",
    "firstName": "John",
    "lastName": "Smith",
    "role": "COACH",
    "locationId": "clx2def...",
    "locationName": "Downtown LA"
  }
}
```

**Error responses:**
- `401` — No valid token

---

## Course Endpoints

### GET /api/courses — [ANY]

List courses. Results vary by role.

**Query parameters:**
| Param | Type | Notes |
|-------|------|-------|
| status | string | Filter by status: DRAFT, PUBLISHED, ARCHIVED. Admin only. |
| search | string | Search course title (case-insensitive partial match) |
| page | number | Page number (default: 1) |
| limit | number | Items per page (default: 20) |

**Role-based behavior:**
- **Admin:** Returns all courses (all statuses). Can filter by status.
- **Manager:** Returns all PUBLISHED courses.
- **Coach:** Returns only courses the coach is enrolled in with status PUBLISHED.

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "clx3ghi...",
      "title": "White Belt Fundamentals",
      "description": "Core techniques for new coaches",
      "duration": 90,
      "status": "PUBLISHED",
      "lessonCount": 5,
      "enrollmentCount": 80,
      "completionRate": 85
    }
  ],
  "meta": { "total": 12, "page": 1, "limit": 20 }
}
```

For coaches, each course also includes:
```json
{
  "progress": 60,
  "completedLessons": 3,
  "totalLessons": 5,
  "quizStatus": "NOT_STARTED",
  "hasCertificate": false
}
```

---

### POST /api/courses — [ADMIN]

Create a new course.

**Request body:**
```json
{
  "title": "Guard Passing Mastery",
  "description": "Advanced guard passing techniques and drills",
  "duration": 120
}
```

**Success response (201):**
```json
{
  "success": true,
  "data": {
    "id": "clx4jkl...",
    "title": "Guard Passing Mastery",
    "description": "Advanced guard passing techniques and drills",
    "duration": 120,
    "status": "DRAFT",
    "createdAt": "2026-03-26T10:00:00.000Z"
  }
}
```

**Validation:**
- `title` — required, 1-200 characters
- `description` — optional, max 2000 characters
- `duration` — optional, positive integer (minutes)

New courses always start as DRAFT.

---

### GET /api/courses/[courseId] — [ANY]

Get course detail with lessons and quiz info.

**Role-based behavior:**
- **Admin:** Full detail including draft status, all lessons, quiz config
- **Manager:** Published courses only, lessons listed
- **Coach:** Only if enrolled and course is PUBLISHED; includes personal progress data

**Success response (200):**
```json
{
  "success": true,
  "data": {
    "id": "clx3ghi...",
    "title": "White Belt Fundamentals",
    "description": "Core techniques for new coaches",
    "duration": 90,
    "status": "PUBLISHED",
    "lessons": [
      {
        "id": "clx5mno...",
        "title": "Welcome to BJJ",
        "type": "VIDEO",
        "sortOrder": 1,
        "isCompleted": true,
        "isUnlocked": true
      },
      {
        "id": "clx6pqr...",
        "title": "Safety First",
        "type": "PDF",
        "sortOrder": 2,
        "isCompleted": false,
        "isUnlocked": true
      },
      {
        "id": "clx7stu...",
        "title": "Basic Guard",
        "type": "VIDEO",
        "sortOrder": 3,
        "isCompleted": false,
        "isUnlocked": false
      }
    ],
    "quiz": {
      "id": "clx8vwx...",
      "questionCount": 10,
      "passThreshold": 80,
      "isAvailable": false,
      "attemptsMade": 0,
      "maxAttempts": 3,
      "bestScore": null,
      "passed": false
    },
    "progress": 40,
    "hasCertificate": false
  }
}
```

**Notes:**
- `isCompleted` and `isUnlocked` are only included for coach requests
- `quiz.isAvailable` is true only when all lessons are completed AND attempt/cooldown rules allow
- Lesson `content` is NOT included in this response (loaded separately via lesson detail endpoint)

**Error responses:**
- `404` — Course not found
- `403` — Coach not enrolled in this course

---

### PUT /api/courses/[courseId] — [ADMIN]

Update a course.

**Request body (partial update):**
```json
{
  "title": "White Belt Fundamentals (Updated)",
  "description": "Updated description",
  "duration": 95,
  "status": "PUBLISHED"
}
```

**Validation rules for status transitions:**
- DRAFT → PUBLISHED: requires at least one lesson
- PUBLISHED → ARCHIVED: allowed anytime
- ARCHIVED → PUBLISHED: allowed (re-publish)
- Any → DRAFT: allowed (unpublish)

**Success response (200):** Returns updated course object.

**Error responses:**
- `400` — Cannot publish without lessons
- `404` — Course not found

---

### DELETE /api/courses/[courseId] — [ADMIN]

Archive a course (soft delete). Sets status to ARCHIVED.

**Success response (204):** No content.

**Notes:** Does not permanently delete. Use this instead of hard delete. Existing enrollments, completions, and certificates are preserved.

---

## Lesson Endpoints

### GET /api/courses/[courseId]/lessons — [ANY]

List all lessons for a course, ordered by sortOrder.

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "clx5mno...",
      "title": "Welcome to BJJ",
      "type": "VIDEO",
      "sortOrder": 1
    }
  ]
}
```

Content is not included in list responses. Use the detail endpoint to get content.

---

### POST /api/courses/[courseId]/lessons — [ADMIN]

Add a lesson to a course.

**Request body:**
```json
{
  "title": "Basic Guard Position",
  "type": "VIDEO",
  "content": "https://www.youtube.com/watch?v=abc123",
  "sortOrder": 3
}
```

**Validation:**
- `title` — required, 1-200 characters
- `type` — required, one of: VIDEO, PDF, TEXT
- `content` — required. For VIDEO: must be a valid YouTube URL. For PDF: must be a valid URL. For TEXT: HTML string.
- `sortOrder` — optional, integer (auto-calculated if omitted: max existing sortOrder + 10)

**Success response (201):** Returns created lesson.

---

### GET /api/courses/[courseId]/lessons/[lessonId] — [ANY]

Get full lesson detail including content.

**Role-based behavior:**
- **Admin:** Always returns content
- **Coach:** Only if enrolled AND lesson is unlocked (previous lesson completed or this is lesson 1)

**Success response (200):**
```json
{
  "success": true,
  "data": {
    "id": "clx5mno...",
    "title": "Welcome to BJJ",
    "type": "VIDEO",
    "content": "https://www.youtube.com/watch?v=abc123",
    "sortOrder": 1,
    "isCompleted": true,
    "nextLessonId": "clx6pqr...",
    "prevLessonId": null
  }
}
```

- `nextLessonId` / `prevLessonId` — for navigation between lessons (null if first/last)

**Error responses:**
- `403` — Lesson is locked (previous lesson not completed)
- `404` — Lesson not found or coach not enrolled

---

### PUT /api/courses/[courseId]/lessons/[lessonId] — [ADMIN]

Update a lesson.

**Request body (partial update):**
```json
{
  "title": "Updated Title",
  "content": "https://www.youtube.com/watch?v=newvideo",
  "sortOrder": 2
}
```

**Success response (200):** Returns updated lesson.

---

### DELETE /api/courses/[courseId]/lessons/[lessonId] — [ADMIN]

Delete a lesson. Cascades to LessonCompletion records.

**Success response (204):** No content.

**Note:** Deleting a lesson may affect progress calculations for enrolled coaches. The app recalculates progress on the fly.

---

### POST /api/courses/[courseId]/lessons/[lessonId]/complete — [COACH]

Mark a lesson as completed for the current user.

**Request body:** None

**Success response (200):**
```json
{
  "success": true,
  "data": {
    "lessonId": "clx5mno...",
    "completedAt": "2026-03-26T10:30:00.000Z",
    "courseProgress": 60,
    "nextLessonId": "clx6pqr...",
    "allLessonsComplete": false
  }
}
```

**Business logic:**
1. Verify coach is enrolled in this course
2. Verify lesson is unlocked (previous lesson completed or this is lesson 1)
3. Create LessonCompletion record (idempotent — upsert or skip if exists)
4. Calculate updated course progress percentage
5. Return progress and next lesson info

**Error responses:**
- `403` — Not enrolled or lesson is locked
- `404` — Lesson not found

---

## Quiz Endpoints

### GET /api/courses/[courseId]/quiz — [ANY]

Get quiz info and questions.

**Role-based behavior:**
- **Admin:** Returns full quiz config + all questions with correct answers marked
- **Coach:** Returns quiz config + questions WITHOUT correct answers. Only if enrolled.

**Coach success response (200):**
```json
{
  "success": true,
  "data": {
    "id": "clx8vwx...",
    "courseId": "clx3ghi...",
    "passThreshold": 80,
    "maxAttempts": 3,
    "retakeDelay": 24,
    "isAvailable": true,
    "attemptsMade": 1,
    "lastAttemptAt": "2026-03-25T10:00:00.000Z",
    "canRetakeAt": "2026-03-26T10:00:00.000Z",
    "bestScore": 70,
    "passed": false,
    "questions": [
      {
        "id": "clx9yza...",
        "questionText": "What is the primary purpose of the guard?",
        "options": [
          { "text": "To defend yourself" },
          { "text": "To control your opponent" },
          { "text": "To escape" },
          { "text": "To rest" }
        ],
        "sortOrder": 1
      }
    ]
  }
}
```

**Critical:** For coach requests, strip `isCorrect` from all option objects. The coach should never see correct answers before or after taking the quiz.

**Admin response** includes `isCorrect` on each option.

**`isAvailable` logic:**
1. All lessons in the course must be completed
2. If already passed → false (no need to retake)
3. If `maxAttempts > 0` and `attemptsMade >= maxAttempts` → false
4. If `retakeDelay > 0` and last attempt was less than `retakeDelay` hours ago → false
5. Otherwise → true

**Error responses:**
- `404` — No quiz exists for this course

---

### POST /api/courses/[courseId]/quiz — [ADMIN]

Create or update the quiz for a course. If a quiz already exists, this updates it.

**Request body:**
```json
{
  "passThreshold": 80,
  "maxAttempts": 3,
  "retakeDelay": 24,
  "questions": [
    {
      "questionText": "What is the primary purpose of the guard?",
      "options": [
        { "text": "To defend yourself", "isCorrect": false },
        { "text": "To control your opponent", "isCorrect": true },
        { "text": "To escape", "isCorrect": false },
        { "text": "To rest", "isCorrect": false }
      ],
      "sortOrder": 1
    }
  ]
}
```

**Validation:**
- `passThreshold` — required, integer 1-100
- `maxAttempts` — required, integer >= 0
- `retakeDelay` — required, integer >= 0
- `questions` — required, array with at least 1 question
- Each question must have `questionText` (non-empty) and `options` (at least 2, exactly 1 `isCorrect: true`)

**Implementation:** Use a Prisma transaction to:
1. Upsert the Quiz record
2. Delete all existing QuizQuestions for this quiz
3. Create new QuizQuestions from the request body

This is a full replacement strategy — simpler than tracking individual question edits.

**Success response (201 or 200):** Returns quiz with questions.

---

### POST /api/courses/[courseId]/quiz/submit — [COACH]

Submit a quiz attempt.

**Request body:**
```json
{
  "answers": [
    { "questionId": "clx9yza...", "selectedOption": 1 },
    { "questionId": "clx9yzb...", "selectedOption": 0 },
    { "questionId": "clx9yzc...", "selectedOption": 2 }
  ]
}
```

**Server-side processing:**
1. Verify coach is enrolled
2. Verify all lessons are completed
3. Verify quiz is available (attempt limits + cooldown)
4. For each answer: look up the question, check if `selectedOption` matches the `isCorrect` option
5. Calculate score: `(correctCount / totalQuestions) * 100`, rounded to nearest integer
6. Determine passed: `score >= quiz.passThreshold`
7. Create QuizAttempt record with full answer details
8. If passed AND no existing certificate for this user+course:
   a. Create Certificate record with generated verification code
   b. Set `Enrollment.completedAt` to now
9. Return result

**Success response (200):**
```json
{
  "success": true,
  "data": {
    "attemptId": "clx10abc...",
    "score": 85,
    "passed": true,
    "totalQuestions": 10,
    "correctAnswers": 8,
    "certificateId": "clx11def...",
    "verificationCode": "CERT-A1B2C3D4"
  }
}
```

If failed:
```json
{
  "success": true,
  "data": {
    "attemptId": "clx10abc...",
    "score": 60,
    "passed": false,
    "totalQuestions": 10,
    "correctAnswers": 6,
    "attemptsRemaining": 2,
    "canRetakeAt": "2026-03-27T10:00:00.000Z"
  }
}
```

**Error responses:**
- `403` — Not enrolled, lessons not complete
- `429` — Cooldown not expired or max attempts reached

**Critical:** The server calculates scores, not the client. Never trust `correct` values from the client.

---

### GET /api/courses/[courseId]/quiz/attempts — [ANY]

Get quiz attempt history.

**Role-based behavior:**
- **Coach:** Returns only their own attempts
- **Admin:** Returns all attempts for this quiz (with user info)

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "clx10abc...",
      "score": 85,
      "passed": true,
      "completedAt": "2026-03-26T10:30:00.000Z"
    },
    {
      "id": "clx10def...",
      "score": 60,
      "passed": false,
      "completedAt": "2026-03-25T10:30:00.000Z"
    }
  ]
}
```

Admin response adds `user: { id, firstName, lastName, locationName }` to each attempt.

---

## Enrollment Endpoints

### GET /api/enrollments — [ADMIN, MANAGER]

List enrollments with filters.

**Query parameters:**
| Param | Type | Notes |
|-------|------|-------|
| courseId | string | Filter by course |
| locationId | string | Filter by location (admin only; manager auto-scoped) |
| status | string | `completed` or `in_progress` |
| page | number | |
| limit | number | |

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "clx12ghi...",
      "user": {
        "id": "clx1abc...",
        "firstName": "John",
        "lastName": "Smith",
        "email": "john@franchise.com",
        "locationName": "Downtown LA"
      },
      "course": {
        "id": "clx3ghi...",
        "title": "White Belt Fundamentals"
      },
      "enrolledAt": "2026-01-15T00:00:00.000Z",
      "completedAt": "2026-02-20T00:00:00.000Z",
      "progress": 100
    }
  ],
  "meta": { "total": 80, "page": 1, "limit": 20 }
}
```

---

### POST /api/enrollments — [ADMIN]

Enroll one or more coaches in a course.

**Request body:**
```json
{
  "courseId": "clx3ghi...",
  "userIds": ["clx1abc...", "clx1def...", "clx1ghi..."]
}
```

**Validation:**
- `courseId` — required, must reference an existing PUBLISHED or DRAFT course
- `userIds` — required, array of 1+ user IDs; each must reference an existing COACH user

**Implementation:** Use `createMany` with `skipDuplicates: true` to handle cases where some coaches are already enrolled.

**Success response (201):**
```json
{
  "success": true,
  "data": {
    "enrolled": 3,
    "skipped": 1,
    "message": "3 coaches enrolled. 1 already enrolled (skipped)."
  }
}
```

**Error responses:**
- `400` — Invalid course or user IDs
- `404` — Course not found

---

### DELETE /api/enrollments/[enrollmentId] — [ADMIN]

Remove an enrollment.

**Success response (204):** No content.

**Note:** This deletes the Enrollment record only. LessonCompletions, QuizAttempts, and Certificates are preserved as historical data.

---

## Certificate Endpoints

### GET /api/certificates — [ANY]

List certificates.

**Role-based behavior:**
- **Coach:** Returns only their own certificates
- **Manager:** Returns certificates for coaches at their location
- **Admin:** Returns all certificates

**Query parameters:**
| Param | Type | Notes |
|-------|------|-------|
| locationId | string | Filter by location (admin only) |
| courseId | string | Filter by course |
| page | number | |
| limit | number | |

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "clx11def...",
      "courseName": "White Belt Fundamentals",
      "verificationCode": "CERT-A1B2C3D4",
      "score": 85,
      "issuedAt": "2026-02-20T10:30:00.000Z",
      "user": {
        "firstName": "John",
        "lastName": "Smith",
        "locationName": "Downtown LA"
      }
    }
  ],
  "meta": { "total": 68, "page": 1, "limit": 20 }
}
```

For coach requests, the `user` field is omitted (they only see their own).

---

### GET /api/certificates/[certificateId]/download — [COACH, ADMIN]

Generate and download a certificate PDF.

**Authorization:**
- Coach: can only download their own certificates
- Admin: can download any certificate

**Response:** Binary PDF file with headers:
```
Content-Type: application/pdf
Content-Disposition: attachment; filename="certificate-CERT-A1B2C3D4.pdf"
```

**Implementation:**
1. Load certificate record with user data
2. Render PDF using `@react-pdf/renderer`
3. Return the PDF buffer as the response body

**Error responses:**
- `403` — Coach trying to download another coach's certificate
- `404` — Certificate not found

---

### GET /api/certificates/verify/[code] — [PUBLIC]

Verify a certificate by its verification code. No authentication required.

**Success response (200):**
```json
{
  "success": true,
  "data": {
    "valid": true,
    "coachName": "John Smith",
    "courseName": "White Belt Fundamentals",
    "score": 85,
    "issuedAt": "2026-02-20T10:30:00.000Z",
    "verificationCode": "CERT-A1B2C3D4"
  }
}
```

**Not found response (404):**
```json
{
  "success": true,
  "data": {
    "valid": false,
    "message": "No certificate found with this verification code."
  }
}
```

---

## User Endpoints

### GET /api/users — [ADMIN, MANAGER]

List users with filters.

**Query parameters:**
| Param | Type | Notes |
|-------|------|-------|
| role | string | ADMIN, LOCATION_MANAGER, or COACH |
| locationId | string | Filter by location (admin only; manager auto-scoped) |
| isActive | boolean | Default: true (show active only) |
| search | string | Search by name or email |
| page | number | |
| limit | number | |

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "clx1abc...",
      "email": "john@franchise.com",
      "firstName": "John",
      "lastName": "Smith",
      "role": "COACH",
      "locationId": "clx2def...",
      "locationName": "Downtown LA",
      "isActive": true,
      "coursesCompleted": 3,
      "coursesInProgress": 1,
      "createdAt": "2026-01-01T00:00:00.000Z"
    }
  ],
  "meta": { "total": 80, "page": 1, "limit": 20 }
}
```

**Critical:** Never include `passwordHash` in any user response.

---

### POST /api/users — [ADMIN]

Create a new user.

**Request body:**
```json
{
  "email": "newcoach@franchise.com",
  "password": "initialPassword123",
  "firstName": "Jane",
  "lastName": "Doe",
  "role": "COACH",
  "locationId": "clx2def..."
}
```

**Validation:**
- `email` — required, valid email format, unique
- `password` — required, minimum 8 characters
- `firstName` — required, 1-100 characters
- `lastName` — required, 1-100 characters
- `role` — required, one of ADMIN, LOCATION_MANAGER, COACH
- `locationId` — required for COACH and LOCATION_MANAGER; null/omitted for ADMIN

**Implementation:**
1. Lowercase the email
2. Check for existing user with same email → 409 if exists
3. Hash password with bcrypt (12 rounds)
4. Create user record

**Success response (201):** Returns user (without passwordHash).

**Error responses:**
- `409` — Email already in use

---

### GET /api/users/[userId] — [ADMIN]

Get a single user with detail.

**Success response (200):**
```json
{
  "success": true,
  "data": {
    "id": "clx1abc...",
    "email": "john@franchise.com",
    "firstName": "John",
    "lastName": "Smith",
    "role": "COACH",
    "locationId": "clx2def...",
    "locationName": "Downtown LA",
    "isActive": true,
    "createdAt": "2026-01-01T00:00:00.000Z",
    "enrollments": [
      {
        "courseId": "clx3ghi...",
        "courseTitle": "White Belt Fundamentals",
        "progress": 100,
        "completedAt": "2026-02-20T00:00:00.000Z"
      }
    ],
    "certificates": [
      {
        "id": "clx11def...",
        "courseName": "White Belt Fundamentals",
        "verificationCode": "CERT-A1B2C3D4",
        "issuedAt": "2026-02-20T10:30:00.000Z"
      }
    ]
  }
}
```

---

### PUT /api/users/[userId] — [ADMIN]

Update a user.

**Request body (partial update):**
```json
{
  "firstName": "Jonathan",
  "role": "LOCATION_MANAGER",
  "locationId": "clx2ghi...",
  "isActive": false
}
```

**Allowed fields:**
- `firstName`, `lastName` — update name
- `email` — update email (must be unique)
- `password` — set new password (hashed before storage)
- `role` — change role
- `locationId` — change location
- `isActive` — activate/deactivate

**Success response (200):** Returns updated user.

**Error responses:**
- `404` — User not found
- `409` — New email already in use

---

## Location Endpoints

### GET /api/locations — [ADMIN, MANAGER]

List all locations.

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "clx2def...",
      "name": "Downtown LA",
      "city": "Los Angeles",
      "state": "CA",
      "isActive": true,
      "coachCount": 14,
      "managerCount": 1
    }
  ]
}
```

---

### POST /api/locations — [ADMIN]

Create a new location.

**Request body:**
```json
{
  "name": "San Diego",
  "city": "San Diego",
  "state": "CA"
}
```

**Validation:**
- `name` — required, unique, 1-100 characters
- `city` — optional
- `state` — optional

**Success response (201):** Returns created location.

**Error responses:**
- `409` — Location name already exists

---

### PUT /api/locations/[locationId] — [ADMIN]

Update a location.

**Request body (partial update):**
```json
{
  "name": "Downtown Los Angeles",
  "isActive": false
}
```

**Success response (200):** Returns updated location.

---

## Report Endpoints

All report endpoints are **[ADMIN, MANAGER]**. Location managers automatically receive data scoped to their location.

### GET /api/reports/completion

Course completion report.

**Query parameters:**
| Param | Type | Notes |
|-------|------|-------|
| locationId | string | Filter by location (admin only) |

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "courseId": "clx3ghi...",
      "courseTitle": "White Belt Fundamentals",
      "enrolled": 80,
      "completed": 68,
      "completionRate": 85,
      "avgQuizScore": 82
    },
    {
      "courseId": "clx3jkl...",
      "courseTitle": "Guard Passing Mastery",
      "enrolled": 45,
      "completed": 28,
      "completionRate": 62,
      "avgQuizScore": 75
    }
  ]
}
```

---

### GET /api/reports/locations

Completion by location report. **[ADMIN only]** (managers see their own location on the dashboard; this cross-location view is admin-only).

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "locationId": "clx2def...",
      "locationName": "Downtown LA",
      "totalCoaches": 14,
      "avgCompletionRate": 78,
      "coursesWithEnrollments": 8
    }
  ]
}
```

---

### GET /api/reports/coaches

Coach progress report.

**Query parameters:**
| Param | Type | Notes |
|-------|------|-------|
| locationId | string | Filter by location (admin only; manager auto-scoped) |
| courseId | string | Filter by course |

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "userId": "clx1abc...",
      "firstName": "John",
      "lastName": "Smith",
      "locationName": "Downtown LA",
      "coursesEnrolled": 5,
      "coursesCompleted": 3,
      "coursesInProgress": 2,
      "lastActivityAt": "2026-03-25T14:00:00.000Z"
    }
  ]
}
```

---

### GET /api/reports/quiz-analytics — [ADMIN]

Quiz performance analytics.

**Query parameters:**
| Param | Type | Notes |
|-------|------|-------|
| courseId | string | Filter by specific course quiz |

**Success response (200):**
```json
{
  "success": true,
  "data": [
    {
      "courseId": "clx3ghi...",
      "courseTitle": "White Belt Fundamentals",
      "totalAttempts": 95,
      "passRate": 72,
      "avgScore": 78,
      "avgAttemptsToPass": 1.4
    }
  ]
}
```

---

### GET /api/reports/export — [ADMIN, MANAGER]

Export report data as CSV.

**Query parameters:**
| Param | Type | Notes |
|-------|------|-------|
| type | string | Required. One of: `completion`, `locations`, `coaches` |
| locationId | string | Optional filter (admin only; manager auto-scoped) |
| courseId | string | Optional filter |

**Response:** CSV file download.
```
Content-Type: text/csv
Content-Disposition: attachment; filename="completion-report-2026-03-26.csv"
```

**CSV format (completion type):**
```csv
Course,Enrolled,Completed,Completion Rate,Avg Score
White Belt Fundamentals,80,68,85%,82%
Guard Passing Mastery,45,28,62%,75%
```
