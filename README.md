# Lingo Call — installable mobile app, deployed on Vercel

A translated voice/video call app. Each person speaks their own language and
hears/reads the other in theirs. This version is a **PWA** (installs to a phone
home screen and runs full-screen like a native app) and is a **pure static site**,
so it deploys to Vercel with no server to manage.

```
lingo-call-pwa/
├─ index.html              ← the app (uses PeerJS for connections)
├─ manifest.webmanifest    ← makes it installable
├─ sw.js                   ← service worker (app shell, offline launch)
├─ vercel.json             ← static hosting + PWA headers
└─ icons/                  ← app icons
```

## Why this changed from the previous version
- **No more Node signaling server.** Vercel is serverless and can't run a always-on
  WebSocket server, so connection setup now goes through the **PeerJS** broker
  (a free cloud service). Nothing for you to host.
- **Now installable.** Added a manifest, icons, and a service worker so phones can
  "Add to Home Screen" and launch it like an app.

## Deploy to Vercel (2 minutes)

**Option A — drag & drop (no GitHub):**
1. Go to vercel.com → log in → **Add New… → Project**.
2. Choose **Deploy** and drag this whole `lingo-call-pwa` folder into the uploader
   (or use the Vercel CLI: `npm i -g vercel`, then run `vercel` inside the folder).
3. Vercel detects a static site automatically — no build step. You get a URL like
   `https://lingo-call.vercel.app`.

**Option B — GitHub:**
1. Push this folder to a GitHub repo.
2. vercel.com → **Add New… → Project** → import the repo → **Deploy**.
   Framework preset: **Other**. No build command needed.

That's it — it's live and works on any phone over HTTPS.

## Install it on a phone
- **Android (Chrome):** open the Vercel URL → menu (⋮) → **Install app** /
  **Add to Home screen**. (An "Install Lingo Call" button also appears in-app.)
- **iPhone (Safari):** open the URL → Share button → **Add to Home Screen**.

It then has its own icon and opens full-screen, no browser bars.

## How a call works
1. Open the app, pick video/voice + your two languages, allow camera & mic.
2. Tap **Create call link**, **Copy** the link, and send it to one person.
3. They open the link → it loads as "Join the call" → they allow camera/mic →
   **Join call**. You're connected. Audio, video, and captions go directly
   device-to-device; only the initial handshake uses the broker.

## Important production notes
- **Protect your API key.** Translation currently calls the Anthropic API straight
  from the browser, which would expose your key on a public site. Move it behind a
  Vercel **Serverless Function** (`/api/translate`) that holds the key in an env var
  and forwards the request. (Serverless functions are fine on Vercel — only
  *persistent* socket servers aren't. I can write this function for you.)
- **Connection reliability.** Uses the free public PeerJS broker + public STUN, no
  TURN relay. Connects on most networks; very restrictive carrier/corporate NATs
  may fail. For production, self-host a PeerServer (e.g. on Render) and add a TURN
  server, then set them in `PEER_OPTS` / the `Peer(...)` options in `index.html`.
- **Speech-to-text languages.** The browser only *listens* in major world languages,
  so a Twi/Ewe/Ga speaker should set "I speak English / hear in <local language>".
  Outgoing translation + captions + spoken output all work; local-language voice
  *input* awaits browser support.

## Toward a true App Store / Play Store app
A PWA covers most of the "feels native" experience. For an actual store listing and
ringing-when-closed, wrap this same code with **Capacitor**:
`npm i @capacitor/core @capacitor/cli`, point it at this folder, then
`npx cap add ios` / `npx cap add android`, and add push notifications. That produces
Xcode/Android Studio projects you publish to the stores — that part can't live on
Vercel, but the web app it wraps still can.
