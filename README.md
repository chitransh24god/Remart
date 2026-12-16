# ReMart – More Value, Less Spending

A student-exclusive marketplace where verified college students across India can **buy, sell, rent and exchange** pre-owned products.

> ⚠️ **Demo build.** Everything runs in the browser (localStorage). Student-ID verification, secure authentication, payments and messaging are *simulated* and must be connected to a secure backend before real launch.

## Features
- Buy / Rent / Exchange listings with A/B/C condition grading
- Search and filters by category, price, state, city, college and hostel/PG; "Near me" sorting
- Registration with college ID upload, verified-student badge, admin approval
- Seller dashboard (listings, requests, earnings), buyer orders and tracking
- Wishlist and alerts, in-app chat (demo), notifications, reviews
- Campus handover or delivery to hostel/PG
- Referral rewards, semester bundles, Seniors' Legacy listings, sustainability counters
- Admin dashboard: ID verification, listing moderation, complaints

## Demo accounts (password `demo123`)
`aarav@demo.edu`, `meera@demo.edu` (Ahmedabad), `priya@demo.edu` (Pune), `karthik@demo.edu` (Bengaluru), `ananya@demo.edu` (Delhi), `rohan@demo.edu` (pending verification).
Admin: `admin@remart.demo` / `admin123`.

## Run locally
Open `index.html` in any browser. No build step or dependencies.

## Deploy on GitHub Pages
1. Create a new GitHub repository (e.g. `remart`).
2. Upload all files in this folder (keep the `.github` folder), or:
   ```bash
   git init
   git add .
   git commit -m "Initial ReMart demo"
   git branch -M main
   git remote add origin https://github.com/<your-username>/remart.git
   git push -u origin main
   ```
3. In the repo go to **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Push to `main`. The workflow in `.github/workflows/pages.yml` publishes the site at `https://<your-username>.github.io/remart/`.

## Production roadmap
- Backend (e.g. Supabase or Firebase): auth, database, file storage, realtime chat
- Row-level security so users edit only their own data; admin role for ID verification
- Payments / escrow, delivery partners, college email-domain verification
- Move images out of localStorage into object storage

## License
Add a license of your choice before making the repository public.
