# CLIENT_DECISIONS.md — Franchise Coach Training Platform

> Questions the client must answer before development begins.
> Each decision directly affects how the platform is built.
> Items marked 🔴 are blockers — we cannot start coding the affected feature without an answer.
> Items marked 🟡 have a sensible default — we'll use the default if no answer is provided.
> Items marked 🟢 are nice-to-have — can be decided later without affecting development.

---

## Section 1: Quiz Configuration

### 1.1 🔴 Quiz Retake Policy

When a coach fails a quiz, what happens?

| Option | Description |
|--------|-------------|
| **A** | Unlimited retakes, no waiting period |
| **B** | Max 3 retakes, must wait 24 hours between attempts |
| **C** | One attempt only — no retakes |
| **D** | Custom (specify max attempts and waiting period) |

**Default if not answered:** Option B (3 attempts, 24-hour cooldown)

**Your answer:** _______________

**Notes:** _______________

---

### 1.2 🟡 Pass Threshold

What percentage of quiz questions must a coach answer correctly to pass?

| Option | Description |
|--------|-------------|
| **A** | 70% |
| **B** | 80% |
| **C** | 90% |
| **D** | Different per course (admin sets when creating quiz) |

**Default if not answered:** Option D (configurable per course, defaulting to 80%)

**Your answer:** _______________

---

### 1.3 🟡 Can Coaches See Correct Answers?

After completing a quiz, should coaches see which answers were correct and which were wrong?

| Option | Description |
|--------|-------------|
| **A** | No — coaches only see their score and pass/fail (prevents answer sharing) |
| **B** | Yes — coaches see which questions they got right and wrong, but not the correct answer for wrong ones |
| **C** | Yes — coaches see full correct answers after passing |

**Default if not answered:** Option A (score only, no correct answers shown)

**Your answer:** _______________

---

### 1.4 🟡 Must All Lessons Be Complete Before Quiz?

Should coaches be required to complete every lesson before they can take the quiz?

| Option | Description |
|--------|-------------|
| **A** | Yes — all lessons must be marked complete before the quiz unlocks |
| **B** | No — the quiz is available anytime after enrollment |

**Default if not answered:** Option A (all lessons required first)

**Your answer:** _______________

---

## Section 2: Course Structure

### 2.1 🟡 Lesson Access Order

Should coaches be required to complete lessons in sequence, or can they skip around?

| Option | Description |
|--------|-------------|
| **A** | Sequential — each lesson unlocks only after the previous one is completed |
| **B** | Open — coaches can access any lesson in any order |

**Default if not answered:** Option A (sequential)

**Your answer:** _______________

---

### 2.2 🟢 How Many Courses at Launch?

How many courses do you plan to have ready for the initial launch?

| Range | Impact |
|-------|--------|
| 1-2 courses | We'll build and test with these. More can be added anytime. |
| 3-5 courses | Good starting library. We'll help structure all of them. |
| 6+ courses | May need more time for content setup and testing. |

**Your answer:** _______________

**Course titles (if known):** _______________

---

### 2.3 🔴 Video Content Source

Where are your training videos hosted?

| Option | Description | Impact |
|--------|-------------|--------|
| **A** | Already on YouTube (unlisted or public) | Simplest. We embed directly. Zero hosting cost. |
| **B** | We have MP4 files that need hosting | We'll need to upload them somewhere (adds $5-20/month) |
| **C** | Videos don't exist yet | Not a blocker for platform build, but courses can't launch without content |
| **D** | Mix of YouTube and MP4 files | We'll support both |

**Default if not answered:** Option A (YouTube embeds)

**Your answer:** _______________

---

### 2.4 🟢 PDF / Written Content

Do you have written training materials (PDFs, documents, technique guides)?

| Option | Description |
|--------|-------------|
| **A** | Yes — PDFs are ready to upload |
| **B** | Yes — but they're in Word/Google Docs format (we'll convert) |
| **C** | Not yet — will create them after the platform is built |
| **D** | No written content planned — video only |

**Your answer:** _______________

---

## Section 3: Certificates

### 3.1 🔴 Franchise Name for Certificates

What name should appear on the certificate header?

Example: "FRANCHISE ACADEMY" or "GRACIE BARRA TRAINING" or your actual franchise name.

**Your answer:** _______________

---

### 3.2 🔴 Logo File

Do you have a logo file (PNG or SVG) that should appear on certificates and the login page?

| Option | Description |
|--------|-------------|
| **A** | Yes — I'll provide the file |
| **B** | No — use text-only branding for now |

**Your answer:** _______________

If yes, please provide the file. Preferred format: PNG with transparent background, at least 500px wide.

---

### 3.3 🟡 Certificate Content

What information should appear on the certificate?

**Included by default:**
- ✅ Coach full name
- ✅ Course title
- ✅ Date of completion
- ✅ Quiz score
- ✅ Unique verification code
- ✅ Franchise name/logo

**Optional additions:**
- [ ] Signature image (provide a scan of the franchise director's signature)
- [ ] Location name (which gym the coach is at)
- [ ] Expiration date (if certificates should expire — see 3.4)
- [ ] Other: _______________

**Your answer:** _______________

---

### 3.4 🟢 Certificate Expiration

Should certificates expire and require recertification?

| Option | Description |
|--------|-------------|
| **A** | No — certificates are permanent |
| **B** | Yes — certificates expire after 12 months |
| **C** | Yes — custom expiration period: ___ months |

**Default if not answered:** Option A (no expiration). Expiration logic can be added later.

**Your answer:** _______________

---

## Section 4: Users & Locations

### 4.1 🔴 Location Names

Please list all gym locations with their names as they should appear in the platform.

| # | Location Name | City | Manager Name (if known) |
|---|--------------|------|------------------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |

---

### 4.2 🔴 Admin Account

Who will be the primary admin (HQ staff managing the platform)?

- **Name:** _______________
- **Email:** _______________

This person will have full access to create courses, manage users, and view all reports.

Additional admin accounts needed?
- **Name:** _______________ **Email:** _______________
- **Name:** _______________ **Email:** _______________

---

### 4.3 🟡 Coach ↔ Location Relationship

Can a coach belong to multiple locations, or just one?

| Option | Description |
|--------|-------------|
| **A** | One location per coach (simpler) |
| **B** | Multiple locations per coach (more complex) |

**Default if not answered:** Option A (one location per coach)

**Your answer:** _______________

If Option B: How common is this? (e.g., "2-3 coaches float between gyms" vs "most coaches work at multiple locations")

---

### 4.4 🟡 Account Creation

How should new coach accounts be created?

| Option | Description |
|--------|-------------|
| **A** | Admin creates all accounts and provides login credentials |
| **B** | Admin sends invite email, coach sets own password |
| **C** | Coaches self-register using a shared invite code |

**Default if not answered:** Option A (admin creates accounts). Option B adds email integration. Option C adds self-registration flow.

**Your answer:** _______________

---

### 4.5 🟡 Location Manager Role — Confirm Needed

Does each gym have a manager who needs their own view of coach progress?

| Option | Description |
|--------|-------------|
| **A** | Yes — each gym has a manager who should see reports for their location |
| **B** | No — only HQ admin needs reports; gym managers don't need platform access |

**Default if not answered:** Option A (location manager role included)

**Your answer:** _______________

If Option B, we can simplify the platform to just Admin + Coach roles.

---

## Section 5: Enrollment & Training Flow

### 5.1 🟡 Enrollment Model

How should coaches be assigned to courses?

| Option | Description |
|--------|-------------|
| **A** | Admin manually enrolls coaches (most control) |
| **B** | All coaches at a location are auto-enrolled in all courses |
| **C** | Admin enrolls, but coaches can also browse and self-enroll in published courses |

**Default if not answered:** Option A (admin enrolls manually)

**Your answer:** _______________

---

### 5.2 🟢 Are All Courses Required?

Are all courses mandatory for all coaches, or are some optional/elective?

| Option | Description |
|--------|-------------|
| **A** | All courses are required for all coaches |
| **B** | Some are required, some are optional |
| **C** | Varies by location |

**Your answer:** _______________

This doesn't change the build — enrollment controls this — but it helps us design the coach dashboard messaging.

---

## Section 6: Branding & Experience

### 6.1 🟡 Platform Name

What should the platform be called? This appears on the login page, browser tab, and header.

Examples: "Franchise Academy", "Coach Training Portal", "[Your Brand] University"

**Your answer:** _______________

**Default if not answered:** "Training Academy"

---

### 6.2 🟢 Color Scheme

Do you have brand colors you'd like used in the platform?

| Item | Color (hex code or description) |
|------|---------------------------------|
| Primary color | _______________ |
| Secondary color | _______________ |

**Default if not answered:** Clean professional blue/gray. Can be changed easily after launch.

---

### 6.3 🟢 Custom Domain

Do you want a custom domain (e.g., `training.yourfranchise.com`) or is a Vercel URL acceptable?

| Option | Description | Cost |
|--------|-------------|------|
| **A** | Vercel URL (e.g., `franchise-lms.vercel.app`) | Free |
| **B** | Custom domain (you provide domain, we configure DNS) | Domain cost only ($10-15/year) |

**Your answer:** _______________

---

## Section 7: Timeline & Launch

### 7.1 🔴 Target Launch Date

When do you need the platform live and usable?

**Your answer:** _______________

Is this a hard deadline (e.g., tied to a training event) or flexible?

**Your answer:** _______________

---

### 7.2 🟡 Rollout Strategy

How do you want to launch?

| Option | Description |
|--------|-------------|
| **A** | Soft launch — start with 1-2 locations, expand after feedback |
| **B** | Full launch — all 6 locations go live at once |
| **C** | Pilot — 3-5 test coaches first, then full launch |

**Default if not answered:** Option C (pilot with 3-5 coaches for 1 week, then full launch)

**Your answer:** _______________

---

### 7.3 🟡 Who Tests Before Launch?

We need 3-5 coaches to test the platform before going live. Can you identify them?

| # | Coach Name | Location | Email |
|---|-----------|----------|-------|
| 1 | | | |
| 2 | | | |
| 3 | | | |

---

## Section 8: Future Considerations (Not for Phase 1)

These questions help us plan the architecture. They do NOT affect Phase 1 development, but your answers help us avoid rework later.

### 8.1 🟢 Email Notifications

Would you eventually want coaches to receive email notifications (e.g., "You've been enrolled in a new course" or "Reminder: complete your training")?

**Your answer:** _______________

---

### 8.2 🟢 Payment / Monetization

Is there any scenario where coaches (or other franchises) would pay for access to courses?

**Your answer:** _______________

---

### 8.3 🟢 Additional Locations

Do you plan to add more gym locations in the next 12 months?

**Your answer:** _______________

How many? _______________

---

### 8.4 🟢 Integration Needs

Are there other tools you use that should eventually connect to this platform?

Examples: Google Workspace, Slack, scheduling software, membership management, etc.

**Your answer:** _______________

---

## Summary: Minimum Required Before Coding

We need these answers before we start writing code:

| # | Question | Section |
|---|----------|---------|
| 1 | Quiz retake policy | 1.1 |
| 2 | Video content source | 2.3 |
| 3 | Franchise name for certificates | 3.1 |
| 4 | Logo file | 3.2 |
| 5 | Location names | 4.1 |
| 6 | Admin account (name + email) | 4.2 |
| 7 | Target launch date | 7.1 |

Everything else has a sensible default. If you're unsure about other questions, we'll go with the default and adjust later. The platform is designed to be flexible.
