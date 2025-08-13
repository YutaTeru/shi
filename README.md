# English Audio Study App (Next.js + Vercel)

This is a **deploy-ready** Next.js app. It renders a single index route (`/`) that plays
MP3 files from your Supabase Storage bucket **English Audio** and lets you upload/preview
study materials under `materials/`.

## Quick Deploy (Vercel)
1. Push this folder to GitHub.
2. Import the repo in Vercel.
3. (Optional but recommended) Set Environment Variables in Vercel Project → Settings → Environment Variables:
   - `NEXT_PUBLIC_SUPABASE_URL` = https://efczjgmtjchthxelhndm.supabase.co
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` = eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImVmY3pqZ210amNodGh4ZWxobmRtIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTUwOTg4OTksImV4cCI6MjA3MDY3NDg5OX0.26lUYC5cn2lHqdOzj-WdFuZViFkOYxw3skTADxYCem0
   (They are also hard-coded fallbacks so it works without envs.)
4. Deploy.

If you previously saw a **404 NOT_FOUND** on Vercel, that was because the earlier ZIP
contained only a component (no Next.js app with a route). This project fixes that by adding
`/app/page.tsx` (the index route).

## Local Dev
```bash
npm i
npm run dev
# open http://localhost:3000
```

## Notes
- Ensure the Supabase bucket **English Audio** is public or has a policy that allows read access.
- Uploads go to `materials/` within the same bucket.
