# CORTEX — Personal Neural Operating System

A living, visual map of your mind. Dark, minimal, neurons firing.

---

## Deploy to GitHub Pages (Free, 2 minutes)

### Step 1: Create a GitHub repo
1. Go to [github.com/new](https://github.com/new)
2. Name it `cortex` (or whatever you want)
3. Set it to **Public**
4. Click **Create repository**

### Step 2: Push the files
Open a terminal in this `cortex-app` folder and run:

```bash
git init
git add .
git commit -m "CORTEX v1"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/cortex.git
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Under "Source", select **Deploy from a branch**
3. Set branch to `main` and folder to `/ (root)`
4. Click **Save**
5. Wait ~60 seconds, then your app is live at:
   `https://YOUR_USERNAME.github.io/cortex/`

---

## Install on iPhone

1. Open `https://YOUR_USERNAME.github.io/cortex/` in **Safari**
2. Tap the **Share** button (square with arrow pointing up)
3. Scroll down and tap **"Add to Home Screen"**
4. Name it "CORTEX" and tap **Add**
5. Open it from your home screen — it runs full-screen, no browser chrome

---

## Alternative: Deploy to Netlify (drag & drop)

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `cortex-app` folder onto the page
3. Done — you'll get a URL instantly
4. Open that URL in Safari on your iPhone and add to home screen

---

## Controls

| Action | Desktop | Mobile |
|--------|---------|--------|
| Select node | Click | Tap |
| Move node | Drag | Drag |
| Zoom | Scroll wheel | Pinch |
| Pan | Drag empty space | Drag empty space |
| Focus node | Double-click | Double-tap |
| Add node | `N` key or + Node button | + Node button |
| Search | `/` key or Search button | Search button |
| Reset view | `R` key | — |
| Close panels | `Esc` | Tap empty space |

---

## File Structure

```
cortex-app/
├── index.html          ← The app (everything in one file)
├── manifest.json       ← PWA manifest
├── sw.js               ← Service worker (offline support)
├── icon-192.png        ← App icon (192x192)
├── icon-512.png        ← App icon (512x512)
├── apple-touch-icon.png← iOS home screen icon
└── README.md           ← This file
```
