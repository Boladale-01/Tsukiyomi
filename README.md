<div align="center">

# Tsukiyomi (月読)

### Celestial Manga & Webtoon Reader for Android
Fast, 120Hz-optimized reader with an app-wide Celestial Carbon & Violet-Cyan-Sakura aesthetic, spring-animated navigation icons, floating pill Reader HUD, episode thumbnail previews, automatic Keiyoushi extension updates, and end-to-end AES-256-GCM automatic Supabase account syncing.

[![Latest Release](https://img.shields.io/github/v/release/Boladale-01/Tsukiyomi?label=Latest%20Release&color=9D7BFF&style=for-the-badge)](https://github.com/Boladale-01/Tsukiyomi/releases/latest)
[![Download APK](https://img.shields.io/badge/Download%20APK-v0.28.0%20(arm64)-38BDF8?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Boladale-01/Tsukiyomi/releases/download/v0.28.0/Tsukiyomi-arm64-v8a-v0.28.0.apk)

</div>

---

## Direct APK Download (`v0.28.0`)

- **Latest Release (arm64-v8a — S23 Ultra & Modern Android Phones):**  
  [**Download Tsukiyomi-arm64-v8a-v0.28.0.apk**](https://github.com/Boladale-01/Tsukiyomi/releases/download/v0.28.0/Tsukiyomi-arm64-v8a-v0.28.0.apk)
- **Universal APK (All Architectures):**  
  [**Download Tsukiyomi-universal-v0.28.0.apk**](https://github.com/Boladale-01/Tsukiyomi/releases/download/v0.28.0/Tsukiyomi-universal-v0.28.0.apk)
- **All Releases:**  
  [https://github.com/Boladale-01/Tsukiyomi/releases](https://github.com/Boladale-01/Tsukiyomi/releases)

---

## Highlights in `v0.28.0`

- **Allo Interface Typography & Tabular Numerals:**
  - Bundled Josh Puckett's **Allo** typeface (4 static OTF weights) paired with editorial serif headings across every screen, with OpenType tabular figures (`tnum, ss03, ss05`) on chapter counts, progress badges, and `EP #` labels.
- **Tactile GPU-Only Press Motion:**
  - Added `TsukiyomiMotion` (`cubic-bezier(0.23, 1, 0.32, 1)`, asymmetric enter/exit timings, and `graphicsLayer` press-scale feedback with subtle haptics) across pills, cards, bottom navigation, and reader chrome.
- **9-Pass UI Craft Polish & Design System Tokens:**
  - Refined every primary screen onto a strict `4dp` grid with `>= 44dp` tap targets, `>= 16sp` search & auth inputs, mathematically matched nested corner radii (`inner = outer - padding`), `8%` hairline dividers, and clean sentence-case copy while preserving dark mode, the Reader layout, chapter episode thumbnails, Library `All`/`Lists`, Continue Reading, and simplified Account & Auto-sync controls.

---

## Previous Highlights (`v0.27.1`)

- **Simplified Account & Physical Auto-Sync Switch:**
  - Removed technical sync jargon and setup dialogs from the account card — logged-out users see a clean **Log in** and **Sign up** prompt, and logged-in users get a dedicated physical **Auto-sync** toggle switch plus seamless two-way **Sync now**.
- **Continue Reading Fix:**
  - Anchors Continue Reading directly on your last-read chapter so finishing a chapter advances to the exact next unread chapter (while still hiding caught-up series), tracks live `readAt`/`lastRead` updates across devices, and adds an in-progress library fallback after sync.
- **Tablet / Post-Login Chapter Order & Missing Chapters Fix:**
  - Added chapter-number tie-breakers for tied `sourceOrder`/upload dates, normalized chapter order and sort flags during cloud restore, and eliminated false "missing chapters" banners when chapters are out of order.

---

## Previous Highlights (`v0.27.0`)

- **Dark Editorial UI Redesign:**
  - Refined typography, spacing, pill controls, and hairline dividers across **Home**, **Library**, **Updates**, **Browse**, **Series Details**, **More**, **Account**, and the **Bottom Navigation Bar** in Tsukiyomi's dark palette.
  - Preserves the existing **Reader** layout while matching its floating chrome to the updated dark components, and keeps real **episode chapter thumbnails** in Series Details.
- **Library `All` & `Lists` Controls:**
  - Added dedicated **`All`** and **`Lists`** pill buttons in the Library so you can view every saved series together (deduplicated) or open a clean sheet of all custom lists with item counts and an **Edit lists** shortcut.
- **Zero-Lag Off-Main-Thread Profile Sync:**
  - Replaced the foreground-service restart loop with a single-lane off-main-thread sync pipeline, lock-free outbound delta channel, dedicated REST & Realtime WebSocket clients, and foreground/background lifecycle syncing so cloud sync runs smoothly without UI lag.

---

## Previous Highlights (`v0.26.0`)

- **R8-Minified Production-Speed Release (`devRelease`):**
  - Ships non-debuggable R8-shrunk APKs signed for in-place updates so compose UI, image decoding, and navigation run without debug-build overhead.
- **WEBTOON-Style Lightweight Delta Sync:**
  - Eliminates full `.tachibk` exports and multi-MB vault re-uploads during reading and chapter marking; syncs lightweight AES-256-GCM gzipped delta feeds (~1–3 KB) over WebSocket broadcast + `handle`/`updated_at` while reserving full vault uploads for structural library/category/extension changes.
  - Stops unnecessary 5s REST polling whenever Realtime WebSocket is live (switching to reconnect + foreground catch-up + 45s offline fallback) and flushes pending progress on app background.
- **Reliable Unseen Recommendations:**
  - Home recommendations reactively wait for extensions to initialize, prioritize your active/language-matched sources, and strictly exclude library series, reading history, finished/non-library read titles, and cross-source duplicates, with clean loading and Retry controls.
- **Faster Chapter Thumbnails & Continue Reading:**
  - Downsamples and crops cached JPEG chapter thumbnails (`ChapterThumbnailFetcher` v2) and removes stacked dual-image/alpha-layer overdraw on chapter rows (`MangaChapterListItem`), plus parallelizes Continue Reading loading.

---

## Previous Highlights (`v0.25.0`)

- **Instant Always-On Sync (Phone <-> Tablet via Supabase Realtime):**
  - Live **Supabase Realtime Broadcast WebSockets** stream reading page updates and chapter completions between your signed-in devices within milliseconds while persisting coalesced AES-256-GCM snapshots to `public.tsukiyomi_accounts`.
  - Optional always-running **`dataSync` foreground service** keeps live sync connected in the background with an **Always-On: ON/OFF** toggle directly in the profile card.
- **Backup File Corruption Fix:**
  - Atomic staged `.tachibk` creation with pre-write validation, safe truncation (`wt`), multi-layer GZIP/ZLIB/ZIP decoding support, defaulted model fields, and metadata field recovery prevent false `"Backup file is corrupted"` errors on manual, automatic, and cloud restores.
- **Real Chapter Thumbnails & Clean Solid Material UI:**
  - Displays real first-page chapter artwork via `ChapterThumbnailFetcher` on solid Material surfaces and badges (`EP #`) with liquid/frosted glass effects removed.
- **Silent Automatic Extension Downloader:**
  - Signing in on a new device automatically downloads missing/synced extensions in the background with a clean `"These extensions will be downloaded"` status dialog instead of manual install buttons.
- **Faster Navigation & Snappy Scrolling:**
  - Reduced transition latency and zero-crossfade chapter thumbnail rendering for smoother performance across both flagship and mid-range Android devices.

---

## Previous Highlights (`v0.24.0`)

- **Real Per-Device Account Isolation & Pre-Configured Supabase Sync (`tsukiyomi_accounts`):**
  - Fresh devices start unauthenticated (`Device XXXX — Not signed in`) so you never see another device's account until you explicitly **Sign In** or **Create Account**.
  - Pre-connected out of the box to `public.tsukiyomi_accounts` with **PBKDF2-HMAC-SHA256** + **AES-256-GCM** encryption and unique username enforcement.
- **Auto-Added Keiyoushi Extension Repo & Automatic Extension Updater:**
  - Automatically registers the official **Keiyoushi** extension repository on first launch and automatically downloads/installs updates for installed extensions.
- **Accurate Continue Reading:**
  - Automatically excludes caught-up series (`unreadCount == 0`) from **Continue Reading** and shows real reading progress percentages.
