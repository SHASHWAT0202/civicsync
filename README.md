# CivicSync

A civic issue-reporting platform that connects residents with the people who fix things.
Citizens report local problems such as potholes, broken roads, sewer, water-supply, electricity
and garbage issues with photos and a map location; the community upvotes and discusses them;
administrators triage, update status and close them out, and every status change is emailed back
to the reporter.

**Live demo:** https://civicsync.vercel.app

## Features

- **Report an issue** — title, description, category, up to 5 photos (uploaded to Cloudinary) and
  a location captured from the browser's geolocation.
- **Map view** — every visible complaint plotted on Google Maps, plus a map preview on the home page.
- **Browse and filter** — public complaint feed filtered by category and status, with a detail page per complaint.
- **Community signals** — one upvote per user per complaint and comments with replies on each report.
- **Status lifecycle** — `pending → in-progress → completed / rejected`, with an email to the reporter
  on submission and on every status change (Nodemailer over SMTP).
- **Escalation** — a live timer on each open complaint; anything unresolved for 7+ days is flagged and
  can be reported to the super admin by email.
- **Admin dashboard** — complaint queue, status updates, flagging reports as fake, and hiding reports from the public feed.
- **Super-admin portal** — complaint overview, resolution time and rejection-rate statistics,
  long-pending list, and adding or removing admins.
- **Gamification** — points, levels and unlockable badges (first report, first resolution,
  5 complaints, 10 resolved, 50 votes received, and more) on the user's profile.
- **Auth and user sync** — Clerk sign-in; a Svix-verified Clerk webhook mirrors users into MongoDB
  and sends a welcome email.
- Light/dark theme.

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js 15 (App Router, route handlers), React 19, TypeScript |
| Styling / UI | Tailwind CSS 4, Radix UI primitives, Headless UI, Framer Motion |
| Auth | Clerk (`clerkMiddleware`, webhooks verified with Svix) |
| Database | MongoDB (native driver + Mongoose models) |
| Media | Cloudinary |
| Maps | Google Maps JavaScript API |
| Email | Nodemailer (SMTP) |
| Hosting | Vercel |

## Project structure

```
app/            pages (home, complaints, map, dashboard, admin, super-admin) and API route handlers
app/api/        complaints, votes, comments, uploads, users/rewards, admin and Clerk webhook endpoints
components/     shared UI (navbar, map preview, complaint timer, comment section, ui/ primitives)
lib/            MongoDB connection, email templates, auth helpers
models/         Mongoose schemas: Complaint, User, Vote, Feedback
types/          shared TypeScript types
```

## Running locally

Requires Node.js 20+, a MongoDB database, and Clerk, Cloudinary and Google Maps credentials.

```bash
git clone https://github.com/SHASHWAT0202/civicsync.git
cd civicsync
npm install
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3000
```

### Environment variables

| Name | Purpose |
| --- | --- |
| `MONGODB_URI`, `MONGODB_DB` | MongoDB connection and database name |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Clerk authentication |
| `CLERK_WEBHOOK_SECRET` | Verifies the Clerk user webhook (`/api/webhooks/clerk`) |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Image uploads |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | Map view and map preview |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_SECURE`, `EMAIL_USER`, `EMAIL_PASSWORD`, `EMAIL_FROM` | Outgoing notification email |
| `NEXT_PUBLIC_SUPER_ADMIN_EMAIL`, `SUPER_ADMIN_EMAIL` | Account that gets the super-admin portal and escalation emails |
| `NEXT_PUBLIC_APP_URL` | Base URL used in email links |

### Scripts

- `npm run dev` — development server (Turbopack)
- `npm run build` / `npm start` — production build and server
- `npm run lint` — ESLint
