# TRASURE X Web Explorer and Android Client Portal

100% open-source public distribution, offline-capable Progressive Web App (PWA), and Android APK download portal for **TRASURE X** (`v4` / `v5` runtime engine, `v2.5.0`).

- **Live Web Explorer:** https://pheonix14.github.io/trasure-x-app/
- **APK Download Portal:** https://pheonix14.github.io/trasure-x-app/download.html
- **Latest APK (Direct Download):** https://pheonix14.github.io/trasure-x-app/TrasureX.apk
- **GitHub Repository:** https://github.com/pheonix14/trasure-x-app
- **Releases:** https://github.com/pheonix14/trasure-x-app/releases

---

## Why This Repository Is Structured This Way

If you have seen the other TRASURE-X repositories (`TRASURE-X`, `TRASURE-X-PROTOTYPE`, `trasure-x-server`, `trasure-data`), you may notice that `trasure-x-app` contains prebuilt web assets, a Service Worker, static HTML entry points, and Android APK binaries rather than the full React, Capacitor, or Python backend source trees.

This separation is intentional for five architectural reasons:

1. **Zero-Build GitHub Pages Distribution**  
   GitHub Pages serves directly from the root (`/`) of the `main` branch. Keeping compiled static assets (`index.html`, `assets/`, `download.html`, `sw.js`, `manifest.json`) at the root allows instant global CDN delivery over HTTPS without requiring server-side rendering or CI build steps on the public distribution branch.

2. **Strict Security Boundary Between Client and Server**  
   Backend APIs, ML inference scripts, database schemas, admin panels, and dataset backups live in decoupled repositories (`pheonix14/trasure-x-server`, `pheonix14/trasure-data`, `pheonix14/TRASURE-X-PROTOTYPE`). Isolating the public distribution portal ensures server configurations, environment templates, and internal admin tooling are never mixed into public static hosting.

3. **Offline-First PWA Runtime (`sw.js`)**  
   The web explorer ships with a dedicated Service Worker (`trasu-x-offline-v4.1`) using cache-first delivery with background revalidation for static JS/CSS/font/SVG assets and network-first with cached fallback for navigation and API calls (`openstreetmap.org`, `arcgisonline.com`, `supabase.co`).

4. **Direct Mobile APK Distribution Without Store Gatekeeping**  
   Prebuilt Android APKs (`TrasureX.apk`, `TrasureX-v5.apk`, `TrasureX-v4.apk`, `app-debug.apk`) are hosted alongside `download.html` so Android 8.0+ devices can download and install directly over HTTPS without third-party store delays.

5. **Decoupled Backend and User-Owned Keys**  
   The client does not lock users to a single hosted server. It supports connecting to a self-hosted `trasure-x-server` instance and configuring user-supplied API tokens (Hugging Face, Mapbox, ElevenLabs, OpenWeatherMap) directly in the client settings.

---

## Core Client Capabilities

- **3D Vector Mapping:** MapLibre GL hardware-accelerated rendering with 60-degree pitch clamping on mobile screens to prevent horizon tile tearing.
- **Proximity-Gated Verification:** Physical GPS fencing within 100 meters for verified check-ins, reviews, and rewards; preview mode remains strictly isolated for advance trip planning.
- **Zero-Telemetry Seed Pass:** Anonymous local mnemonic seed keys provide cross-device portability without phone numbers, tracking cookies, or telemetry collection.
- **Ground Transit Intel:** Crowdsourced bus, metro, and auto fare updates distinguishing live recorded tracks from mapped routes.
- **Zero-Emoji Tactical UI:** Strictly vector-based SVG iconography and geometry across markers, badges, and alerts with zero emojis.

---

## Repository Contents

| Path | Role |
| :--- | :--- |
| `index.html` | Main PWA entry shell loading the built Vite bundle and Service Worker |
| `download.html` | Official APK download portal, Android installation guide, and v5 changelog |
| `trasurex.html` | Direct redirect route to tactical search (`/?page=search`) |
| `manifest.json` | Web App Manifest (`standalone` display mode, `#050510` theme) |
| `sw.js` | Offline Service Worker (`trasu-x-offline-v4.1`) |
| `assets/` | Compiled Vite CSS and JS bundles (`index-BZ971p8R.css`, `index-D0xr-jUX.js`, `index-C-TTwu14.js`) |
| `favicon.svg`, `icons.svg`, `vite.svg` | Vector icons and application favicons |
| `LICENSE` | MIT License (100% open source) |
| `TrasureX.apk`, `TrasureX-v5.apk` | Latest Android APK build (5,601,209 bytes) |
| `TrasureX-v4.apk` | Android APK v4 build (5,597,383 bytes) |
| `app-debug.apk` | Debug APK build (5,601,500 bytes) |

---

## Installing the Android APK

1. Open the [APK Download Portal](https://pheonix14.github.io/trasure-x-app/download.html) or download [`TrasureX.apk`](https://pheonix14.github.io/trasure-x-app/TrasureX.apk) directly on an Android 8.0+ device.
2. Open the downloaded file from your notification shade or **Files > Downloads**.
3. If prompted for **Install unknown apps**, enable **Allow from this source** for your browser or file manager.
4. Tap **Install** and launch **TRASURE X**. Your local seed pass is generated automatically on first launch.

---

## Related TRASURE-X Repositories

| Repository | Purpose |
| :--- | :--- |
| `pheonix14/trasure-x-app` | Public web explorer, PWA, and Android APK distribution portal (this repository) |
| `pheonix14/TRASURE-X-PROTOTYPE` | Full-stack prototype workspace (UI source, Capacitor Android wrapper, server, docs) |
| `pheonix14/trasure-x-server` | Decoupled Flask backend API, ML inference engine, and localhost-isolated admin console |
| `pheonix14/trasure-data` | Automated 24-hour CSV/JSON data backups |
| `pheonix14/TRASURE-X` | Earlier SIH 2026 repository |

---

## Open Source

TRASURE X (`trasure-x-app`) is **100% open source** under the [MIT License](./LICENSE) and built with zero telemetry by [pheonix14](https://github.com/pheonix14).
