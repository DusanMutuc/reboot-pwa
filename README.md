# MyApp — PWA

A simple two-button app that works on both Android and iPhone.

## ✏️ Customize

Open `index.html` and find the two `<a>` tags marked with the comment:

```
<!-- ✏️ CHANGE THESE LINKS AND LABELS -->
```

For each button, change:
- `href="https://example.com/link-one"` → your actual URL
- `Button One` → your button label
- `Short description here` → a short subtitle (or delete the `<small>` tag)

You can also change the app name in:
- `index.html` → the `<title>` and `<h1>` tags
- `manifest.json` → the `"name"` and `"short_name"` fields


## 🚀 Deploy (free)

The easiest way is **Netlify**:

1. Go to [netlify.com](https://netlify.com) and sign up (free)
2. Drag and drop this entire folder onto the Netlify dashboard
3. Done — you'll get a live URL like `https://your-app.netlify.app`

Alternatives: **Vercel**, **GitHub Pages**, or **Cloudflare Pages** all work the same way.


## 📱 How users install it

**Android:** Chrome will show an "Install" or "Add to Home Screen" banner automatically.

**iPhone:** The app shows a step-by-step install guide at the bottom of the screen:
1. Tap the Share button in Safari
2. Tap "Add to Home Screen"
3. Tap "Add"

The install guide only appears once — it won't bother users after they dismiss it.


## 📁 Files

```
index.html      ← The app (edit your links here)
manifest.json   ← PWA config (app name, icons, theme)
sw.js           ← Service worker (makes it work offline)
icons/
  icon-192.png  ← App icon (home screen)
  icon-512.png  ← App icon (splash screen)
```
