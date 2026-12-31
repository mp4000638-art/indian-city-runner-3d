# Indian City Runner 3D 🏃‍♂️🇮🇳

Play a colorful 3D endless runner directly in **Android Chrome** — **no laptop, no computer, no npm, and no build step required!**

Sprint through vibrant Indian bazaars, railway stations, and metro boulevards while dodging **auto rickshaws**, **cars/taxis**, **city buses**, **road barriers**, **overhead signs**, **construction blocks**, and roaring **express trains** — while outrunning an **Indian police officer** in khaki uniform!

---

## Standalone Files Ready for GitHub Pages

The project root is ready to upload straight to **GitHub Pages** (free HTTPS hosting):

- `index.html` — Complete standalone game (HTML + CSS + all game logic + multi-CDN Three.js `0.170.0` loader with automatic fallback: jsDelivr → unpkg → cdnjs).
- `manifest.json` — Android fullscreen PWA manifest.
- `sw.js` — Offline-capable Service Worker (caches local files + Three.js after first load).
- `.nojekyll` — Ensures GitHub Pages serves everything cleanly as static files.
- `icons/` — App icons (`icon-192.png`, `icon-512.png`, `maskable-512.png`, `apple-touch-icon.png`).

*(The modular Vite source code in `src/` and `package.json` is also preserved if you ever want to develop locally on a computer.)*

---

## How to Host & Play Using ONLY Your Android Phone (Free HTTPS)

1. Open **Google Chrome** on your Android phone and go to **https://github.com** (sign in or create a free account).
2. Tap the **`+`** icon (top-right) → **New repository**.
3. Name it `indian-city-runner-3d`, choose **Public**, check **Add a README file**, and tap **Create repository**.
4. Inside your new repo, tap **Add file → Upload files** (turn on Chrome's **Desktop site** from `⋮` if the upload button isn't visible).
5. Upload these root items from this project:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `.nojekyll`
   - the `icons` folder (with the 4 PNG icons inside)
6. Tap **Commit changes**.
7. Go to **Settings → Pages** (switch to **Desktop site** if easier).
8. Under **Build and deployment → Source**, pick **Deploy from a branch**.
9. Under **Branch**, select **`main`** and **`/ (root)`**, then tap **Save**.
10. Wait 1–2 minutes, then open your live game URL in Android Chrome:
    ```text
    https://<YOUR-GITHUB-USERNAME>.github.io/indian-city-runner-3d/
    ```
11. *(Optional)* Tap the green **Install App (Android)** button on the main menu (or Chrome menu `⋮` → **Install app / Add to Home screen**) to play fullscreen like a real Android app!

---

## Controls

| Action | Touch / Swipe | On-Screen Button |
| --- | --- | --- |
| Move Left | Swipe Left | `◀` |
| Move Right | Swipe Right | `▶` |
| Jump | Swipe Up | `▲ JUMP` |
| Slide / Fast-fall | Swipe Down | `▼ SLIDE` |
| Pause / Resume | — | `❚❚` (top-right) |

---

## Smooth FPS Tips for Budget Android Phones

- Open **Settings → Graphics Quality → Low (Best for Budget Android)**.
- Choose **Day / Golden Sunset / Festival Night** atmosphere themes.
- Toggle **Background Music (Tabla)** and **Sound Effects & Siren** anytime.
