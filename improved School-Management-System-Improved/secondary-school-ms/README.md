# School Management System

React 18 + Vite + Supabase school management application. Each school is deployed as an independent installation with its own Supabase project and Vercel project.

## Requirements

- Node.js 18 or newer
- npm
- One Supabase project for this school
- GitHub and Vercel accounts for deployment

## Local setup

1. Install dependencies: `npm install`.
2. Copy `.env.example` to `.env.local`.
3. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` to this school's Supabase Project URL and publishable/anon key.
4. Disable public user sign-ups in Supabase Authentication settings. Apply all nine SQL migrations in `supabase/migrations/` in ascending numeric order (`00001` through `00009`).
5. Start the app with `npm run dev`.

## First account and authority model

- Keep public user sign-ups disabled. The first account must be created by the project owner from Supabase Dashboard → Authentication → Users → Add user, after all migrations have been applied. For an existing installation, follow the one-time upgrade procedure below instead of creating a second account.
- The auth trigger assigns the first profile the `super_admin` role. A transaction-scoped advisory lock serializes simultaneous first-account creation.
- Do not expose a public registration flow. Later accounts are provisioned by the authenticated `create-user-account` Edge Function, which checks the caller's active database role and restricts which account roles may be created.
- The Super Admin appoints an existing active staff account as Principal from the Super Admin dashboard.
- The Principal continues to manage day-to-day school operations and staff assignments. The Super Admin controls employment status and Principal succession.
- Employment status changes and Principal appointments are performed through protected database functions and recorded in `audit_logs`.
- Staff whose employment status is not `active` are denied application access. The browser rechecks status every 30 seconds while a session is active; database RLS policies also use the profile's active flag where configured.

## Important migration note

`00007_super_admin_governance.sql` extends the existing schema. `00008_school_website_builder.sql` adds the public website builder. `00009_security_hardening.sql` hardens account provisioning, role assignment, profile access, student roster visibility, payroll acknowledgement, score-edit requests, audit attribution, and public branding exposure. Apply migrations `00001` through `00009` exactly once, in numeric order. For an existing production database, take a backup first and test all pending migrations on a copy before applying them. For an existing installation with a legacy Principal but no Super Admin, review and run `supabase/manual/upgrade_existing_principal_to_super_admin.sql` once after taking a backup and applying migration 00009. Replace the placeholder email first. The script closes any current Principal appointment before promoting that account, so the new Super Admin can appoint a Principal safely.

## Environment variables

For local development, copy `.env.example` to `.env.local`. For Vercel, configure these variables under Project Settings → Environment Variables:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

The `VITE_` prefix means these values are delivered to the browser. Use only the Supabase publishable/anon key. Never place a `service_role` key, database password, or other server secret in a Vite variable or frontend file.

## Deploy to Vercel

1. Push this project to GitHub.
2. Import the repository into Vercel as a Vite application.
3. Add the two environment variables above for the relevant deployment environments.
4. Deploy with `npm run build`; the output directory is `dist`.
5. Apply the Supabase migrations to the Supabase project connected to that Vercel deployment.

For another school, create a separate Supabase project and separate Vercel project, then use that school's credentials. Do not share databases between independent school installations.

## Account provisioning Edge Function

Deploy `supabase/functions/create-user-account/` with `supabase functions deploy create-user-account`. Keep the function's `SUPABASE_SERVICE_ROLE_KEY` secret server-side; never add it to Vite environment variables or browser code. The function validates the caller's JWT and active profile role before creating an account. It allows the Principal to create staff and student accounts, the Super Admin to create staff accounts, and Student Admins to create student accounts. Public Auth sign-ups should remain disabled.

## Build verification

Run `npm install` followed by `npm run build` before deployment. A production build and live Supabase integration test are still required after the migration is applied to the target school's Supabase project.

## Super Admin governance phase

This package adds the first implementation of the proprietor-level Super Admin portal, staff employment controls, and Principal succession. The Principal's staff screen remains for staff account creation, directory review, and academic assignments; it no longer offers employment suspension/reactivation or Principal appointment controls.


## Phase 3 — Public Website Builder

Apply `supabase/migrations/00008_school_website_builder.sql` after migrations 00001–00007. The Super Admin can edit the home page sections, reorder or hide sections, add text/feature/hero sections, change the global colours and font, save drafts, and publish the website. The public home page reads only published content. Draft content is not exposed through the public-facing database views.

This is the first usable content-builder release, not yet a full freeform page designer. Drag-and-drop positioning, multi-page navigation, media library, revision history/restore, HTML/CSS/JS editing, and advanced responsive layout controls are planned for later increments. Do not insert untrusted custom scripts into the public website.


## Combined release contents

This ZIP combines the original school management application, the Super Admin governance phase, and the Phase 3 public website builder. It is the complete current source package; you do not need to merge earlier phase ZIPs.

### Supabase setup warning

Use the individual files in `supabase/migrations/` in numeric order (`00001` to `00009`). `supabase/complete_supabase_setup.sql` is a retired legacy entry point and intentionally raises an error if executed. Apply only the numbered migrations `00001` through `00009`.

### Before going live

This source package still requires a successful production build and live Supabase migration/integration test. Run `npm install` and `npm run build`, then apply migrations 00001–00009 to a fresh test Supabase project. Disable public sign-ups before creating the first Super Admin from the Supabase Dashboard. Deploy the account-provisioning Edge Function and verify account creation for each permitted role, role-escalation rejection, RLS isolation, payroll acknowledgement, score-edit approvals, staff status changes, Principal appointment, and website publishing before using real school data.
