# Keerthi Manju Manasvi — Portfolio

A **zero-dependency static portfolio** — one HTML file, deployable anywhere in seconds.

## 🚀 Deploy in 3 steps (GitHub Pages)

```bash
# 1. Create a new repo on GitHub named: keerthi-manasvi.github.io
# 2. Push this folder
git init
git add .
git commit -m "init portfolio"
git remote add origin https://github.com/keerthi-manasvi/keerthi-manasvi.github.io.git
git push -u origin main

# 3. Go to repo Settings → Pages → Branch: main → Save
# Live at: https://keerthi-manasvi.github.io
```

## ⚡ Other deploy options

| Platform | Command / Steps |
|---|---|
| **Netlify** | Drag & drop the folder at app.netlify.com/drop |
| **Vercel** | `npx vercel` in this folder |
| **Cloudflare Pages** | Connect repo → build: none, root: `/` |

## ✏️ How to edit content

Everything is in **`index.html`** — open it in any text editor and search for:

### Personal info
Search `keerthimanasvi@example.com` → replace with your real email (appears 3 times)  
Search `keerthi-manasvi` → replace with your real GitHub/LinkedIn handles

### Projects
Search `<!-- Card 1 -->` through `<!-- Card 5 -->` — edit title, description, tags, and add real links in the `<a href="">` anchors.

To add a new project, copy any `<div class="proj-card">` block and paste it inside `<div class="proj-grid">`. Set `data-feat="true"` to include in the Featured filter.

### Certifications
Use the **"+ Add Certification"** button on the live site — no code needed.  
Or add a `.cert-card` HTML block inside `<div class="cert-grid">` directly.

### Colors
At the top of `index.html` inside `:root { }`:
```css
--bg:  #FFFFFF;   /* page background */
--ink: #0D0D0D;   /* primary text */
--tan: #C4A882;   /* accent color — all highlights, hovers, bars */
```

### Fonts
Change the Google Fonts `<link>` in `<head>` and update `--f-display`, `--f-body`, `--f-mono` variables.

## 📁 File structure

```
keerthi-static/
└── index.html      ← entire site (HTML + CSS + JS, ~700 lines)
```

No build step. No npm. No node_modules. Just push and go.
