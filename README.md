# Dino Dig: install as a free app (no app store)

Dino Dig is an installable web app. You put these files on a free web host once. Then you open the link on each phone or tablet and add it to the home screen. It gets its own icon, opens full screen, and works with no internet after that.

## What's in this folder
| File | What it is |
|---|---|
| index.html | The whole game (art, sounds, font and voice clips are built in) |
| manifest.webmanifest | App name, icon and full-screen setting |
| sw.js | Offline support: saves the game on the device |
| icon-192.png, icon-512.png, apple-touch-icon.png | Home-screen icons |

## 1. Put it online once (free, GitHub Pages)
1. Make a free account at github.com.
2. Click **New repository**, name it `dino-dig`, set it to **Public**, and create it.
3. Click **uploading an existing file**, drag in all the files from this folder (not the folder itself), and click **Commit changes**.
4. Go to **Settings, then Pages**. Under "Branch" pick **main** and **/(root)**, then click **Save**.
5. After a minute your link appears: `https://YOUR-USERNAME.github.io/dino-dig/`

Any free static host works the same way (Netlify, Cloudflare Pages). It must be **https**, or offline mode won't turn on.

## 2. Install on each device
- **iPhone / iPad:** open the link in **Safari**, tap **Share**, then **Add to Home Screen**.
- **Android:** open the link in **Chrome**, tap the **three dots** menu, then **Install app** (or **Add to Home screen**).

Open it once while online. After that it works in airplane mode.

## Updating the game later
Upload the new files to the same repository, replacing the old ones. Each new version of this package already has a new `VERSION` in `sw.js` (this one is `dino-dig-v7`). Devices pick up the update the next time the app opens while online. If you change a file yourself, bump `VERSION` by hand.

## Good to know
- The game saves progress on the device after every swipe. If it gets closed by accident, it reopens right where your child left off.
- The phone's back swipe or back button returns to the menu instead of closing the game.

## Privacy
- The game collects **no data**. No analytics, ads, accounts, tracking, cloud saves or crash reports.
- A security setting in the page blocks it from making any internet connection.
- The only thing stored is the grown-up settings (reveal %, finger size, sound on/off), on the device itself. Deleting the app removes them.
- The web host only serves the files when a device downloads them. Like any website, the host may keep standard server logs of that download. The game itself sends nothing, and once installed it doesn't need the host at all.

## Grown-up settings
Press and hold the gear icon (top right) to change the reveal %, finger size, sounds, voice and progress bar.
