# СНЕЖИНКА

A personal, mobile-first nutrition journal with porcelain white, ice blue (#A9CCE8), cobalt and a thin cherry-red ring. No dependencies, account, analytics, or backend.

## Publish for free with GitHub Pages

1. Unzip the downloaded project. Sign in to https://github.com and create a new **public** repository called `snezhinka` (or another name). Public repositories can use GitHub Pages for free. Do not upload your personal diary backups or photos to this repository.
2. Open the repository. Select **Add file → Upload files** (on an empty repository, choose **uploading an existing file**). Upload the contents of this project, not an extra enclosing folder. `index.html`, `styles.css`, `app.js`, `sw.js`, `manifest.webmanifest`, and the `icons/` directory must be at the repository root. The `README.md` and `.nojekyll` files can also be included. Use a desktop browser if the mobile upload interface does not preserve folders; alternatively use Git or GitHub Desktop.
3. Commit the files. Go to **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, branch **main**, folder **/(root)**, then **Save**. Wait for the Pages deployment to finish. The published URL is typically `https://YOUR-USERNAME.github.io/snezhinka/` (use the actual URL displayed in Pages settings).
4. Open that URL in Safari on your iPhone. Tap **Share → Add to Home Screen** (you may need to scroll). If shown, enable **Open as Web App**, then tap **Add**. Open the new Снежинка icon. Visit once while online so the offline cache can finish installing.
5. Use **Studio** to customise the accent colour, theme, wallpaper, fonts, in-app badge, navigation and dashboard widgets. Your home-screen icon uses the bundled cobalt logo. Native iOS widgets and changing the installed icon from inside the web app are not supported.

## Local preview on a computer

From the project folder, run `python3 -m http.server 8000` and open `http://localhost:8000/`. No build or package installation is needed. Opening `index.html` directly may work, but local-file browser storage and service workers vary; use a local server or GitHub Pages for reliable use.

## What works

- Date-based manual food entries, editable/deletable, with calorie and macro totals and optional notes and photos.
- Water tracking in millilitres, with a quick 250 ml button and editable total.
- Custom wallpaper from the camera roll; custom accent; light and winter-dusk themes; font presets or uploaded TTF/OTF/WOFF/WOFF2; in-app badge and navigation options.
- Reorder or hide dashboard widgets; optional calorie visibility and personal reference values. No default calorie target.
- Natasha (Наташа), an original illustrated matryoshka companion, with 20 rotating bilingual Russian/English pep talks and four illustrated outfits. Her encouragement is independent of calorie intake, goals and logging. Collect twelve decorative stickers without any nutrition requirements. The wardrobe unlocks at 0, 1, 3 and 7 optional self-reported daily nutrition intentions. No calorie thresholds, streaks or required food logging; outfits stay unlocked. Existing diary backups are compatible.
- Local browser storage (IndexedDB, with localStorage fallback), JSON export/import, and an offline app shell after first successful online load.

## Limitations and privacy

- Manual nutrition entry and optional USDA FoodData Central name search and Open Food Facts typed barcode lookup are supported. Live lookups need internet access and may be limited by provider availability, API quotas, or missing data. USDA uses DEMO_KEY or your own session-only key. No camera barcode scanning or AI estimation. Photos are resized and stored locally; HEIC decoding depends on browser support (JPEG/PNG recommended).
- The public GitHub repository contains the app code and generic icons, not your personal entries. Your diary data is stored on your device, not uploaded by this app. The host still receives ordinary page requests. Do not commit private backups or images to GitHub.
- Browser data can be lost when clearing website data, removing the app, changing devices or under storage pressure. Export backups regularly from Studio and keep them private. Safari and installed web app storage can differ; start logging in the installed app. There is no cross-device sync or encryption of exported backups.
- Native Apple Health integration, App Store distribution, native iOS widgets and live activities are not implemented.
- The logo uses an original bold sans-serif approximation, not NIVEA's proprietary font. The supplied inspiration photographs are not bundled; you can upload your own wallpaper privately.
- If editing the app later, update the cache version in `sw.js` when changing the app shell. GitHub Pages requires HTTPS for service workers, which it normally provides automatically.
