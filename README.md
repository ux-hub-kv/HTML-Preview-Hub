# HTML Preview Hub

Upload an HTML file and get a link anyone can open to see it rendered (in a sandboxed iframe).
Files can be grouped into nested folders; deleted files stay in the trash for 30 days.

## Run Locally

**Prerequisites:** Node.js and a Supabase project (see [SUPABASE_SETUP.md](SUPABASE_SETUP.md)).

1. Install dependencies: `npm install`
2. Copy `.env.example` to `.env.local` and fill in `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`
3. Run the app: `npm run dev`
