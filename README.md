# Jyotish Mitra — Prototype

A clickable, **installable** prototype of *Jyotish Mitra*, a Vedic astrology guidance app. Built as a Progressive Web App (PWA): stakeholders open a link on their phone and tap **Add to Home Screen** to get a real app icon and full-screen experience — no app store needed.

This is a **front-end prototype for demos and sponsorship pitches.** AI answers are pre-written so the demo always works instantly (no API keys, no internet dependency, no cost). Charts use sample planetary placements.

## What's inside

- **Home** — "Your day at a glance" (heading, summary, 3 Do's / 3 Don'ts) + guidance cards for Home & Family, Friends, Work & Money, Health, Love Life.
- **Planet** — Self / Love / Work / Social tabs, 8 predefined questions each, and an "Ask anything…" box. Free plan allows **3 questions**; the 4th triggers an upgrade prompt.
- **Shop** — Featured article + Silver / Gold / Platinum plans.
- **You** — *Chart* (Rasi D-1 & Navamsa D-9 charts + a general prediction) and *Settings* (profile, birth details, notification toggles).
- **Onboarding** — collects name, phone, email, birth date/time/place on first launch.

## Files

```
index.html              The whole app (HTML + CSS + JS in one file)
manifest.webmanifest    PWA metadata (name, icons, colors)
sw.js                   Service worker (offline + installability)
icons/                  App icons (192 / 512 / Apple touch)
```

## Publish it free on GitHub Pages

1. Create a new GitHub repository (e.g. `jyotish-mitra-prototype`).
2. Upload **all files in this folder** (keep the `icons/` folder).
3. In the repo: **Settings → Pages → Source: "Deploy from a branch" → Branch: `main` / root → Save.**
4. After a minute, GitHub gives you a link like
   `https://YOUR-USERNAME.github.io/jyotish-mitra-prototype/`
5. Share that link. A PWA **must be served over https** (GitHub Pages is https) for the install option to appear.

## How stakeholders "install" it

- **iPhone (Safari):** open the link → tap the **Share** icon → **Add to Home Screen**.
- **Android (Chrome):** open the link → menu (⋮) → **Install app** / **Add to Home Screen**.
- It then launches full-screen with its own icon, like a native app. Works offline after first load.

## Test locally before publishing

PWAs need a server (not `file://`). From this folder:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser. To reset the demo (re-trigger onboarding / question limit), use **You → Settings → Reset prototype data**, or clear site data.

## Notes for the real build (post-prototype)

- Replace pre-written answers with a call to GPT/Claude, primed with the user's chart data.
- Replace sample placements with a real ephemeris/astrology API to generate Rasi & Navamsa charts from birth date/time/place.
- Add accounts, payments for Silver/Gold/Platinum, and server-side question metering.
