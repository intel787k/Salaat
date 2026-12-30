# Salaat — Ready-to-Host Website (v2.6.61)

This folder is a complete static website with zero build tools required. It includes:
- `index.html` — Download landing page with interactive 4x1 widget preview, install guide, and Privacy Policy
- `app.html` — Live browser version of Salaat (for iPhone, iPad, and desktop)
- `downloads/Salaat-v2.6.61.apk` — Signed Android release APK (128 KB)

## Deploy in 60 Seconds (100% Free)

### Option A: Cloudflare Pages (Recommended — Free HTTPS & Custom Domain)
1. Go to https://dash.cloudflare.com -> **Workers & Pages** -> **Create** -> **Pages** -> **Direct Upload**.
2. Unzip `Salaat-Website.zip` and drag-and-drop the extracted folder.
3. Click **Deploy site** — you get an instant `https://<your-name>.pages.dev` URL.

### Option B: Netlify Drop (Fastest Drag & Drop)
1. Go to https://app.netlify.com/drop
2. Drag-and-drop the extracted folder. Your live HTTPS link is ready in seconds.

### Option C: GitHub Pages
1. Create a public GitHub repository (e.g. `salaat`).
2. Upload all files from the extracted folder (`index.html`, `app.html`, and `downloads/Salaat-v2.6.61.apk`).
3. Go to **Settings** -> **Pages** -> **Branch: main / (root)** -> **Save**.

## Updating to a Newer APK Later
1. Place the new APK inside `downloads/`.
2. Update the filename and version string in `index.html`.
3. Re-upload the folder (or push to GitHub).
