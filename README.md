# 📱 Life OS — Deploy as Android App (PWA)

## What You'll Get
A fully installed app on your Android home screen that:
- Works offline
- Looks and feels like a native app (no browser bar)
- Has an app icon
- Gets home screen shortcuts
- Supports your phone's safe area (notch, navigation bar)

---

## Option A — Deploy with Vercel (Recommended, Free, 5 mins)

### Step 1: Set up your project on GitHub
1. Go to https://github.com and create a free account if you don't have one
2. Click **New Repository** → name it `life-os` → click **Create**
3. Upload all the files from this folder to the repo
   - Drag and drop the files into GitHub's web interface, OR
   - Use GitHub Desktop app (easiest for beginners)

### Step 2: Deploy on Vercel
1. Go to https://vercel.com and sign up with your GitHub account
2. Click **Add New Project**
3. Select your `life-os` repository
4. Click **Deploy** — Vercel auto-detects React
5. In ~2 minutes you'll get a live URL like: `https://life-os-abc123.vercel.app`

### Step 3: Add your Anthropic API key
1. In Vercel dashboard → your project → **Settings** → **Environment Variables**
2. Add: `REACT_APP_ANTHROPIC_KEY` = your API key from https://console.anthropic.com
3. Redeploy (Vercel dashboard → **Deployments** → **Redeploy**)

---

## Option B — Deploy with Netlify (Also Free)

1. Go to https://netlify.com → sign up
2. Drag and drop your entire project folder onto the Netlify dashboard
3. It deploys instantly — you get a URL like `https://life-os-abc.netlify.app`

---

## Install on Your Android Phone

Once your app is live at a URL:

### Method 1 — Chrome (most common)
1. Open Chrome on your Android phone
2. Go to your app URL (e.g. `https://life-os-abc.vercel.app`)
3. Wait for the page to load fully
4. Tap the **3-dot menu** (top right) → **"Add to Home screen"**
5. Tap **Add** → it appears on your home screen like a real app!

### Method 2 — Install Banner
Chrome may automatically show an **"Install app"** banner at the bottom.
Just tap it and confirm.

### What it looks like after install
- App icon on home screen
- Opens without browser chrome (looks native)
- Works offline (cached)
- Shortcuts available (long-press the icon)

---

## File Structure

```
life-os/
├── public/
│   ├── index.html        ← PWA meta tags, safe area support
│   ├── manifest.json     ← App name, icons, theme color
│   └── sw.js             ← Service worker (offline support)
├── src/
│   ├── index.js          ← Entry point + SW registration
│   └── App.jsx           ← Complete Life OS application
├── package.json
├── vercel.json           ← Vercel deployment config
└── netlify.toml          ← Netlify deployment config
```

---

## Adding a Custom Icon

Replace these two files in `/public/` with your own PNG images:
- `icon-192.png` — 192×192 pixels
- `icon-512.png` — 512×512 pixels

Use https://realfavicongenerator.net to generate all sizes at once.

---

## Troubleshooting

**"Add to Home Screen" option missing?**
→ Make sure you're using Chrome (not Samsung Browser or Firefox)
→ The site must be served over HTTPS (Vercel/Netlify both do this automatically)

**App doesn't update after changes?**
→ Long-press app icon → App Info → Clear Cache, then reopen

**AI Coach not responding?**
→ Check your Anthropic API key is set in environment variables

---

## Next Steps (Optional Upgrades)

| Feature | Tool | Effort |
|---|---|---|
| Push notifications | Firebase Cloud Messaging | Medium |
| Native feel on Android | Capacitor | Medium |
| Publish to Play Store | TWA (Trusted Web Activity) | High |
| Custom domain | Vercel → Domains | Easy |

For Play Store publishing via TWA:
https://developers.google.com/codelabs/pwa-in-play
