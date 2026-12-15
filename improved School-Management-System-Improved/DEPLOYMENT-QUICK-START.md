# School Management System — Complete Combined Release

This folder contains the complete current project, combining the original application, Super Admin governance (Phase 2), and the public Website Builder (Phase 3). No earlier ZIPs need to be merged.

## GitHub / Vercel deployment
1. Extract this ZIP.
2. Open the `secondary-school-ms` folder and upload its contents to the root of a new GitHub repository (so `package.json`, `src/`, and `supabase/` are at repository root).
3. Create a Supabase project for this school.
4. Disable public user sign-ups in Supabase Authentication settings.
5. In Supabase SQL Editor, run `supabase/migrations/00001_initial_schema.sql` through `00009_security_hardening.sql`, in numeric order, once each.
6. Create the first user from Supabase Dashboard → Authentication → Users → Add user. The database trigger assigns the first profile the Super Admin role.
7. Deploy `supabase/functions/create-user-account/` using `supabase functions deploy create-user-account`. Keep the service-role key in Edge Function secrets only.
8. In Vercel, import the GitHub repository and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
9. Deploy using `npm run build`; Vite output is `dist`.

For full instructions and important security/testing notes, read `README.md` inside `secondary-school-ms`.

Important: `supabase/complete_supabase_setup.sql` is a retired legacy entry point and intentionally raises an error if executed. Use the numbered migrations only. Do not enable public sign-ups: first-account registration is a privileged bootstrap operation.
