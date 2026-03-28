# tech-stack.md — Technology Decisions & Rationale

> This document explains every technology choice in the stack, why it was selected,
> what it replaces, and what the tradeoffs are. Written for a technical audience
> (the developer building this) and for future reference if the stack needs to change.

---

## Decision Context

This platform serves ~100 users (80 coaches, 6 managers, 2-3 admins) across 6 locations. It is an internal operational tool, not a public SaaS product. The technology choices optimize for:

1. **Speed of development** — solo developer, 5-week timeline
2. **Low operational cost** — target $50/month or less
3. **Maintainability** — another developer (or Claude Code) should be able to pick this up
4. **Reliability** — this is a production tool for a paying client
5. **Simplicity** — no technology should be added unless it earns its place

---

## Stack Summary

| Layer | Choice | Alternative Considered | Why This Wins |
|-------|--------|----------------------|---------------|
| Framework | Next.js 14 (App Router) | Remix, SvelteKit, plain Express + React | Full-stack in one project; best Vercel integration; largest ecosystem |
| Language | TypeScript | JavaScript | Type safety prevents bugs; essential without a code reviewer |
| Styling | Tailwind CSS | CSS Modules, styled-components | Fastest for utility-based UI; no context switching; great with shadcn/ui |
| UI Components | shadcn/ui | Radix UI (raw), Material UI, Chakra | Copy-paste (no dependency lock-in); accessible; customizable |
| Database | PostgreSQL (Neon) | SQLite, MySQL, MongoDB, Supabase | Relational data; managed hosting; Vercel-native; proven at any scale |
| ORM | Prisma | Drizzle, Kysely, raw SQL | Best DX for schema-first development; auto-generated types; migration system |
| Auth | Custom (bcrypt + JWT) | NextAuth.js, Clerk, Auth0 | Simplest for email/password; full control; no abstraction overhead |
| PDF Generation | @react-pdf/renderer | jsPDF + html2canvas, Puppeteer, PDFKit | Server-side; React-like API; consistent output; runs in serverless |
| Video | YouTube embeds | Cloudinary, Mux, self-hosted MP4 | Zero cost; zero hosting; client likely already has YouTube content |
| File Hosting | Vercel Blob / static | Cloudinary, AWS S3, Uploadthing | Simplest integration; sufficient for PDFs at this scale |
| Deployment | Vercel | Railway, Fly.io, AWS, DigitalOcean | One-click deploy; preview environments; edge functions; free tier |
| Error Monitoring | Sentry | LogRocket, Datadog, BugSnag | Free tier covers this scale; best JS/React integration; minimal setup |

---

## Detailed Decisions

### 1. Next.js 14 with App Router

**What it is:** A React-based full-stack framework that handles both frontend rendering and backend API routes in a single project.

**Why chosen:**
- Server components reduce client-side JavaScript and simplify data fetching
- API routes eliminate the need for a separate backend project
- File-based routing reduces boilerplate
- Built-in image optimization, middleware, and streaming
- Native Vercel deployment (zero-config)
- Largest React ecosystem — easy to find solutions to problems

**Why App Router (not Pages Router):**
- Server Components are a significant performance and DX improvement
- Layout nesting fits this app's structure perfectly (auth layout vs. dashboard layout)
- Route groups `(auth)`, `(dashboard)` organize code by access pattern
- The App Router is the current recommended approach; Pages Router is legacy

**Tradeoffs:**
- App Router has a steeper learning curve than Pages Router
- Server/client component boundary can cause confusion (hydration errors)
- Some third-party libraries don't fully support server components yet

**Mitigation:** Clear convention — pages are server components by default; interactive elements use `"use client"` explicitly.

---

### 2. TypeScript (Strict Mode)

**Why chosen:**
- Catches entire categories of bugs at compile time (null access, wrong types, missing fields)
- Essential when working solo — no code reviewer to catch mistakes
- Prisma generates types from the database schema, so the entire data flow is typed
- IDE autocompletion dramatically speeds up development

**Tradeoffs:**
- Slightly more verbose than JavaScript
- Some type gymnastics for complex patterns (Prisma nested includes, for example)
- Strict mode catches more issues but requires more explicit typing

**Configuration:**
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true
  }
}
```

---

### 3. Tailwind CSS

**Why chosen:**
- Utility-first approach is faster for rapid UI development
- No CSS file management, no naming conventions, no specificity wars
- Responsive design built into the class system (`md:`, `lg:` prefixes)
- Pairs perfectly with shadcn/ui (which uses Tailwind internally)
- Consistent spacing, colors, and typography via the config file

**Why not CSS Modules:**
- More files to manage; slower development velocity
- Context-switching between component and styles file

**Why not styled-components / Emotion:**
- Runtime CSS-in-JS adds bundle size and performance overhead
- Server components don't support them well
- Tailwind achieves the same result with zero runtime cost

---

### 4. shadcn/ui

**What it is:** A collection of copy-paste React components built on Radix UI primitives, styled with Tailwind CSS. Not a traditional npm package — components are copied into your project.

**Why chosen:**
- Accessible out of the box (keyboard navigation, screen readers, ARIA attributes)
- No dependency lock-in — you own the component code
- Looks professional without custom design work
- Components we need: Button, Card, Input, Table, Select, Badge, Dialog, Progress, Toast, Tabs
- Customizable via Tailwind — match any brand colors

**Why not Material UI:**
- Heavier; imports React MUI's entire styling system
- Harder to customize away from the Material Design look
- Overkill for an internal tool

**Why not building from scratch:**
- Accessibility is hard to get right; shadcn/ui handles it
- Would take 2-3 extra days to build equivalent components

---

### 5. PostgreSQL via Neon (Vercel Postgres)

**Why chosen:**
- The data model is inherently relational (users → locations, courses → lessons, enrollments as join tables)
- PostgreSQL is the most capable open-source relational database
- Neon provides serverless Postgres with auto-scaling and connection pooling
- Vercel Postgres integration means zero configuration — database URL is auto-injected
- Free tier handles this scale easily (0.5 GiB storage, 100 hours compute/month)

**Why not SQLite:**
- SQLite doesn't work well with serverless (Vercel) — each function invocation would need the file
- No concurrent writes — problematic if two coaches submit quizzes simultaneously
- No managed hosting (would need Turso or LiteFS, adding complexity)

**Why not MongoDB:**
- The data is relational. Courses have lessons. Users have enrollments. Quizzes have attempts.
- MongoDB would require manual join logic for every report query
- No enforced schema means data integrity issues are likely

**Why not Supabase:**
- Supabase adds an entire BaaS layer (auth, realtime, storage) we don't need
- Extra abstraction between Prisma and the database
- Neon is simpler — just a Postgres connection string

**Cost at scale:**
- Neon free tier: 0.5 GiB storage, 100 compute hours/month
- Neon Pro ($19/month): 10 GiB storage, unlimited compute
- This platform will use <100 MB of storage. Free tier is fine for years.

**Connection pooling:**
- Serverless functions open a new database connection per invocation
- Neon provides PgBouncer-based pooling out of the box
- Use the pooled connection string (`?pgbouncer=true`) for runtime, direct string for migrations

---

### 6. Prisma ORM

**Why chosen:**
- Schema-first: define the schema in `schema.prisma`, and Prisma generates TypeScript types, migration SQL, and the client library
- Type-safe queries: `prisma.user.findMany({ where: { role: 'COACH' } })` catches typos at compile time
- Migration system: `prisma migrate dev` generates and applies SQL migrations, tracks state
- Prisma Studio: visual database browser for debugging (free, built-in)
- Excellent documentation and community

**Why not Drizzle:**
- Drizzle is lighter and closer to SQL, but Prisma's schema-first workflow is faster for initial development
- Drizzle's type inference is more complex to set up
- Prisma's migration system is more mature

**Why not raw SQL:**
- Manual type definitions for every query
- No migration tracking
- SQL injection risk without careful parameterization
- Slower development velocity

**Known Prisma limitations at this scale:**
- Prisma Client adds ~2MB to the serverless function bundle (acceptable)
- Connection pooling requires the `?pgbouncer=true` parameter
- Complex aggregation queries sometimes need `$queryRaw` (reports may use this)

---

### 7. Custom Auth (bcrypt + JWT)

**Why chosen over NextAuth.js:**

NextAuth.js is designed for multi-provider OAuth flows (Google, GitHub, etc.). For simple email/password auth with 3 fixed roles:
- NextAuth adds configuration complexity (adapter, providers, callbacks, session strategy)
- Custom auth is ~200 lines of code total (hash, compare, sign, verify, middleware)
- Full control over the token payload (userId, role, locationId)
- No debugging third-party session behavior
- No adapter compatibility issues with Prisma/Neon

**Why not Clerk or Auth0:**
- External auth services cost $25-50/month at this scale
- Add latency (external API call on every request)
- Overkill for 100 users with email/password only
- Create vendor dependency for a core feature

**Implementation:**
- `bcryptjs` for password hashing (12 salt rounds)
- `jose` library for JWT creation/verification (works in edge runtime, unlike `jsonwebtoken`)
- JWT stored in httpOnly cookie (not localStorage — prevents XSS)
- Token payload: `{ userId, role, locationId, exp }` — minimal, non-sensitive
- Next.js middleware reads cookie on every request for route protection

**When to reconsider:**
- If the client wants social login (Google/Apple) → NextAuth becomes justified
- If the client wants magic links / passwordless → NextAuth or Clerk
- If the client wants SSO → Auth0 or Clerk
- None of these are Phase 1 requirements

---

### 8. @react-pdf/renderer (Server-Side PDF)

**Why chosen over jsPDF + html2canvas (client-side):**

| Factor | jsPDF + html2canvas | @react-pdf/renderer |
|--------|--------------------|--------------------|
| Where it runs | In the browser | On the server (API route) |
| Output consistency | Varies by browser, OS, screen size | Identical every time |
| Font rendering | Depends on system fonts | Bundled fonts, consistent |
| Image handling | Screenshots DOM elements | Direct image embedding |
| Debugging | Hard (browser rendering quirks) | Easy (React component, server logs) |
| Works in serverless | N/A (client-side) | Yes (runs in Node.js) |

**How it works:**
1. Admin/coach requests certificate download → hits API route
2. API route loads certificate data from database
3. Renders a `@react-pdf/renderer` Document (React-like JSX syntax)
4. Returns the PDF buffer as a file download

**Template syntax example:**
```tsx
import { Document, Page, Text, View, Image } from '@react-pdf/renderer';

const CertificateTemplate = ({ name, course, date, score, code }) => (
  <Document>
    <Page size="A4" orientation="landscape">
      <View style={styles.container}>
        <Image src="/assets/logo.png" style={styles.logo} />
        <Text style={styles.title}>CERTIFICATE OF COMPLETION</Text>
        <Text style={styles.name}>{name}</Text>
        <Text style={styles.course}>{course}</Text>
        <Text style={styles.details}>Score: {score}% | Date: {date}</Text>
        <Text style={styles.code}>Verification: {code}</Text>
      </View>
    </Page>
  </Document>
);
```

**Tradeoff:** Server-side PDF generation adds ~1-2 seconds per certificate. Acceptable because certificates are generated infrequently (only on quiz pass) and downloaded on-demand.

---

### 9. YouTube Embeds for Video

**Why chosen over Cloudinary / Mux / self-hosted:**
- Zero hosting cost for video
- Zero integration work (embed with an iframe)
- YouTube handles transcoding, adaptive bitrate, and player UI
- Client likely already has training videos on YouTube (or can upload them)
- No file upload flow needed in the admin UI for Phase 1

**Embed approach:**
```html
<iframe
  src="https://www.youtube.com/embed/{videoId}"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope"
  allowFullScreen
/>
```

**Limitations:**
- Requires internet access (not available offline)
- YouTube branding/ads may appear (use unlisted videos to minimize)
- No tracking of watch progress within the video (lesson is marked complete manually)

**When to reconsider:**
- If the client needs offline access → self-hosted MP4 on Vercel Blob
- If the client needs DRM / content protection → Mux or Cloudinary
- If the client needs video analytics (watch time, drop-off) → Mux

---

### 10. Vercel for Deployment

**Why chosen:**
- GitHub integration: push to `main` → auto-deploy in ~60 seconds
- Preview deployments: every PR gets a unique URL for testing
- Edge network: static assets served from CDN globally
- Serverless functions: API routes scale automatically
- Environment variable management: built into the dashboard
- Free tier is sufficient for this project

**Cost breakdown:**
- Vercel Hobby (free): 100GB bandwidth, serverless functions, 1 concurrent build
- Vercel Pro ($20/month): more bandwidth, team features, analytics
- At ~100 users, Hobby tier is likely sufficient. Pro adds headroom.

**Why not Railway / Fly.io:**
- Both are good, but require more configuration for a Next.js app
- No native preview deployments
- No native Postgres integration (would need separate DB hosting)

**Why not AWS / DigitalOcean:**
- Dramatically more configuration and maintenance
- Overkill for ~100 users
- Higher operational burden for a solo developer

---

### 11. Sentry for Error Monitoring

**Why chosen:**
- Free tier: 5,000 errors/month, 10,000 transactions/month (more than enough)
- One npm install + one environment variable to set up
- Automatic source map upload with Vercel integration
- Shows: error stack traces, affected users, browser/OS info, breadcrumbs
- Alerts via email when new errors occur

**Why not skip monitoring entirely:**
- This is a production tool for a paying client
- Without monitoring, you won't know if things are broken until someone complains
- Sentry setup takes 15 minutes and costs $0

---

## What's NOT in the Stack (and Why)

| Technology | Why excluded |
|-----------|-------------|
| **NextAuth.js** | Overkill for email/password only. Adds adapter config, callback complexity, session strategy decisions. Custom JWT is simpler. |
| **Cloudinary** | Adds a third-party dependency for video hosting that YouTube handles for free. Not needed when embedding YouTube. |
| **jsPDF / html2canvas** | Client-side PDF generation is unreliable across browsers. Server-side (@react-pdf/renderer) is consistent. |
| **Redux / Zustand / Jotai** | React state + server components handle all state needs. No global state management is required. |
| **tRPC** | Adds type-safe API layer, but for this project size, Zod validation + manual types in API routes is sufficient and simpler. |
| **Stripe** | No payment model in Phase 1. Can be added later without architectural changes. |
| **Docker** | Vercel handles deployment. Docker adds complexity with no benefit for this deployment model. |
| **Kubernetes** | See above, multiplied by 10. |
| **GraphQL** | REST is simpler and sufficient. GraphQL's benefits (query flexibility, avoiding over-fetching) are not needed for a fixed-UI internal tool. |
| **WebSockets / Pusher** | No real-time features needed. Dashboard data refreshes on page load. |
| **Redis** | No caching layer needed at 100 users. Database queries are fast enough. |
| **Elasticsearch** | No full-text search needed. Postgres LIKE queries cover the search requirements. |
| **CI/CD pipeline (GitHub Actions)** | Vercel auto-deploys from GitHub. No custom CI needed for Phase 1. Add linting/testing pipeline in Phase 2 if desired. |

---

## Monthly Cost Estimate

| Service | Tier | Monthly Cost |
|---------|------|-------------|
| Vercel | Hobby (free) or Pro ($20) | $0 - $20 |
| Neon Postgres | Free tier | $0 |
| Sentry | Free tier | $0 |
| YouTube (video hosting) | Free | $0 |
| Domain (optional) | Annual ($12/year) | ~$1 |
| **Total** | | **$0 - $21/month** |

The original scope document estimates $50/month. With the revised stack (YouTube instead of Cloudinary, Neon free tier instead of paid Postgres), costs are significantly lower. The $50/month estimate provides comfortable headroom for growth or upgrading to Vercel Pro.

---

## Future Stack Additions (Phase 2+)

These technologies would be added only if the corresponding feature is built:

| Feature | Technology | When |
|---------|-----------|------|
| Email delivery | Resend ($0 for <100/day) | When certificate email is needed |
| File uploads | Vercel Blob or Uploadthing | When admin needs to upload MP4/PDF files |
| Automated reminders | Vercel Cron + Resend | When scheduled emails are needed |
| Background jobs | Vercel Cron or Inngest | When async processing is needed |
| Testing | Vitest + Playwright | When the codebase is stable enough to invest in tests |
| CI/CD | GitHub Actions | When automated linting/testing before deploy is needed |
| Analytics | PostHog or Vercel Analytics | When usage tracking is needed |
| Mobile app | Capacitor or PWA | When native mobile is required |
