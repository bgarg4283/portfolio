# 🚀 Deploy to Vercel — Step by Step

## Files you have
```
index.html   ← your portfolio
vercel.json  ← Vercel config (already set up)
```

---

## Method 1 — Drag & Drop (Easiest, no Git needed)

1. Go to **https://vercel.com** and sign up / log in (free).
2. From your dashboard, click **"Add New → Project"**.
3. Click **"Browse"** or drag your folder (containing `index.html` + `vercel.json`) into the upload zone.
4. Vercel auto-detects it as a static site — click **Deploy**.
5. In ~30 seconds you'll get a live URL like `bhavesh-portfolio.vercel.app` 🎉

---

## Method 2 — GitHub + Vercel (Recommended for updates)

### Step 1 — Push to GitHub
```bash
# In your portfolio folder
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main

# Create a new repo on github.com, then:
git remote add origin https://github.com/bgarg4283/portfolio.git
git push -u origin main
```

### Step 2 — Connect to Vercel
1. Go to **https://vercel.com** → **Add New → Project**.
2. Click **"Import Git Repository"** and pick your `portfolio` repo.
3. Leave all settings as default → click **Deploy**.
4. Done! Your portfolio is live.

### Step 3 — Auto-deploy on every push
Every time you `git push`, Vercel will **automatically rebuild** your site. No manual steps needed.

---

## Custom Domain (Optional)
1. In your Vercel project → **Settings → Domains**.
2. Add your domain (e.g. `bhaveshgarg.dev`).
3. Follow the DNS instructions Vercel gives you.

---

## Update your portfolio later
```bash
# Edit index.html, then:
git add .
git commit -m "Update projects section"
git push
# Vercel redeploys automatically in ~20 seconds
```

---

> **Tip:** Your live URL will look like `your-project-name.vercel.app`. You can rename it in Vercel → Settings → Domains.
