# Master planning tracker

Your Dec 14, 2026 – Jan 31, 2027 plan as an installable web app that syncs between your phone and computer.
Everything is saved on the device first; signing in with your email syncs it through your own free Supabase project.

## One-time setup (about 15 minutes)

### 1. Supabase (the sync)
1. Create a free account at https://supabase.com and click **New project** (any name, e.g. `planner`; pick the Europe region; save the database password somewhere).
2. When the project is ready, open **SQL Editor → New query**, paste everything from `supabase-setup.sql`, and click **Run**. This creates a private table only your account can read.
3. Open **Authentication → Sign In / Providers → Email** and turn **off** "Confirm email", then **Save**. (Sign-in uses email + password, so Supabase never needs to send you an email.)
4. Open **Authentication → URL Configuration** and set **Site URL** to your GitHub Pages address (step 2 below), e.g. `https://yourname.github.io/planner/`.
5. Open **Project Settings → API**. Copy the **Project URL** and the **anon public** key into `config.js`.

### 2. GitHub Pages (the website)
1. Put these files in a public GitHub repository (e.g. `planner`).
2. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch **main**, folder **/ (root)**, **Save**.
3. After about a minute your app is live at `https://yourname.github.io/planner/`.

### 3. Install it
- **iPhone:** open the address in **Safari** → Share → **Add to Home Screen**. Open it from the new icon.
- **Computer:** open the address in Chrome or Edge → click the **Install** icon in the address bar (or just bookmark it).
- On each device, tap the status line under the title. On the first device choose **Create account** (email + password); on the others choose **Sign in** with the same email and password.

### 4. Bring over earlier progress (optional)
In the old tracker, click **Export JSON** → **Copy**. In the new app, click **Paste backup**, paste, and **Import**. Do this before ticking anything new.

## Good to know
- Works offline; changes sync when you're back online, and whenever you reopen the app.
- If the same thing is changed on two devices while both are offline, the most recent save wins.
- Free Supabase projects pause after a week without any use; open the Supabase dashboard and click **Restore** if sync stops after a long break.
