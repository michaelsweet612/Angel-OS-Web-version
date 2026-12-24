# Angel OS Changelog

All notable releases of Angel OS are documented here in accordance with the repository release policy.

---

## v2.2.0 — 2026-12-22

### Added
- **Mobile Portrait & Landscape Adaptive Shell (`index.ts`, `index.css`, `index.html`, `vite.config.ts`):**
  - Added a live viewport & orientation controller (`getMobileViewportState()`, `syncResponsiveViewportMode()`, `getViewportSize()`) wired to `resize`, `orientationchange`, and `window.visualViewport` resize events that dynamically tracks `--os-vw`/`--os-vh` dimensions and toggles `body.os-mobile-mode`, `body.os-mobile-portrait`, `body.os-mobile-landscape`, and `body.os-touch-device`.
  - Enabled `viewport-fit=cover` in `index.html`, `orientation: 'any'` in the Vite PWA manifest (`vite.config.ts`), `100dvh` dynamic viewport sizing, `overscroll-behavior: none`, and `env(safe-area-inset-*)` padding across desktop, taskbar, maximized windows, and boot/setup screens.
- **Continuous Orientation Switching & Auto-Fit Window Lifecycle (`index.ts`, `index.css`):**
  - Application windows opened on mobile automatically fit the full portrait or landscape workspace (`dataset.mobileAutoMax`) while staying open and seamlessly re-adapting across live portrait ↔ landscape rotations without losing state.
  - Preserved floating windowed mode via the Maximize/Restore control (`toggleMaximize`), added larger finger-friendly titlebar controls, non-passive touch dragging with `touchcancel` cleanup, `touchstart` focus promotion, and a dedicated `.window-touch-resize-handle` corner grip for restored resizable windows.
- **Scrollable Mobile Desktop Icon Grid & Single-Tap Launch (`index.ts`, `osForeignRuntime.ts`, `index.css`):**
  - Switched `#desktop-icons` on mobile viewports to a responsive, vertically scrollable CSS Grid (`.mobile-grid-mode`) that cleanly adapts column counts across portrait and landscape without overlapping icons, and automatically restores saved desktop coordinates (`free-position-mode`) when returning to desktop widths.
  - Enabled single-tap launching for both built-in desktop icons and foreign runtime icons (`osForeignRuntime.ts`) on mobile/touch devices.
- **Adaptive Mobile Portrait & Compact Landscape Taskbar + Flyouts (`index.css`, `index.ts`):**
  - Tailored the portrait taskbar (`52px` + bottom safe area) with a compact search icon button (automatically focusing `#win11-search-input` in the opened Search flyout), scrollable icon-only `#taskbar-apps`, and trimmed tray chrome so all controls stay inside narrow `360px–430px` viewports without overflow.
  - Added a slim `40px` landscape taskbar maximizing vertical workspace on short mobile landscape displays (`360px–520px` height) and arranged `#tray-calendar-notif-flyout` side-by-side (`flex-direction: row`) in landscape so both Notifications and the Mini Calendar remain completely visible.
- **Touch Drawing, Sticky Drag, Scrollable Boot/OOBE, & Built-In App Reflow (`index.ts`, `osMegaFeatures.ts`, `index.css`):**
  - Wired `touchstart`, `touchmove`, `touchend`, and `touchcancel` listeners plus `touch-action: none` to **AngelPaint** (`#paint-canvas`) and touch dragging to custom desktop sticky notes (`osMegaFeatures.ts`), plus `touchstart`/`pointerdown` idle-timer resets.
  - Made BIOS POST, Windows Boot Manager, OOBE Setup Wizard, Sign-In, and modal backdrops vertically scrollable with responsive padding and button wrapping, and reflowed built-in multi-column app layouts (Browser, Ability to Install, Settings, InstallShield, Hardware Perf, Java Creator, Hockey Cards, Foreign Runtime, Camera) for narrow mobile screens.
- **Updated `v2.2.0` Portable Offline Release Bundle (`package.json`, `index.html`, `osMegaFeatures.ts`, `README.md`, `.github/workflows/release.yml`):** Packaged `releases/Angel-OS-v2.2.0-portable-web.zip` and updated WINVER and documentation download links to `v2.2.0`.

### Removed
- **Fixed `100vh`-only desktop and maximized-window sizing (`index.css`):** Replaced static `100vh`/`100vw` bounds on `.desktop` and `.window.maximized` with `100dvh` and live `--os-vh`/`--os-vw` viewport variables.
- **Absolute pixel `free-position-mode` desktop icon placement on mobile viewports (`index.ts`, `index.css`):** Replaced absolute-positioned icon placement and the hardcoded `Math.max(4, ...)` minimum row floor on small screens with `.mobile-grid-mode` (while keeping `free-position-mode` active on desktop).
- **Floating welcome sticky note and non-essential desktop taskbar chrome on mobile viewports (`index.css`):** Hid `.desktop-sticky-note`, `.taskbar-divider`, `.taskbar-peek-btn`, inline taskbar app labels, and narrow-portrait Widgets/Angel Pilot/search-field clutter on mobile screens (keeping Widgets, Angel Pilot, and Search accessible via Start Menu and the compact Search trigger).
- **Native CSS `resize: both` on mobile touch windows (`index.css`):** Disabled desktop corner `resize: both` inside `body.os-mobile-mode` in favor of `.window-touch-resize-handle`.
- **Superseded `v2.1.0` portable release archive and download references (`releases/Angel-OS-v2.1.0-portable-web.zip`, `README.md`, `index.html`, `osMegaFeatures.ts`):** Replaced with `v2.2.0` build artifacts and links.

### Why Removed
- **Fixed `100vh`-only sizing:** Mobile browsers include dynamic address/navigation bars inside `100vh`, pushing the bottom taskbar below the fold and clipping window controls when the browser chrome or on-screen keyboard appears.
- **Absolute pixel icon positioning & 4-row minimum on mobile:** Clamping absolute desktop coordinates into a narrow portrait or short landscape viewport stacked icons on top of one another along the right and bottom edges and blocked touch scrolling.
- **Floating welcome sticky note & crowded portrait taskbar chrome:** A `265px` top-right floating note obscured most desktop icons on phones, and full desktop search/widget/label chrome exceeded `390px` portrait widths and pushed the system tray off-screen.
- **Native CSS `resize: both` on mobile:** Mobile touch browsers do not expose a usable drag grip for CSS `resize: both`; replacing it with an explicit touch-event corner grip restores reliable resizing for non-maximized windows.
- **Superseded `v2.1.0` archive and links:** Retaining `v2.1.0` artifacts and links would distribute a desktop-only build without mobile portrait/landscape support.

---

## v2.1.0 — 2026-11-26

### Added
- **Consolidated Portable Offline Release Bundle (`scripts/build-release-zip.mjs`, `npm run release:zip`, `npm run release:build`):** Added a cross-platform Node `jszip` packager that compiles and archives the full offline production web app (`dist/`), `physical-booter/` bare-metal toolkit, bundled Java apps (`java/*.jar`) & sample sources (`java-src/`), `LICENSE`, `CHANGELOG.md`, `README.md`, and `OFFLINE_QUICKSTART.txt` into `releases/Angel-OS-v2.1.0-portable-web.zip`.
- **Live Release Download Route & In-App Download Button (`server.ts`, `index.html`, `osMegaFeatures.ts`):** Added hardened `/downloads/:filename` and `/downloads/latest` Express routes (strict filename sanitization, path containment, `Content-Disposition: attachment`) plus a one-click **Download v2.1.0 (.ZIP)** button in the **About Angel OS (`WINVER`)** modal.
- **Automated GitHub Release Workflow & PR Kit (`.github/workflows/release.yml`, `RELEASE_PR_v2.1.0.md`, `README.md`):** Added a GitHub Actions pipeline triggered on `v*.*.*` tag pushes (or manual dispatch) that type-checks, builds, packages the portable `.ZIP`, extracts matching changelog notes, and publishes the GitHub Release with the `.ZIP` asset attached, along with updated `v2.1.0` download links in `README.md` and a ready-to-paste Pull Request draft.
- **Consolidated Feature Roll-Up (`v2.0.0` → `v2.1.0`):** Incorporates the Windows 95 unified Control Center flyout (`Wi-Fi`, `Display/CRT`, `Volume` + slider, `Battery` + Battery Saver), unified two-button system tray with stacked Notifications + Mini Interactive Calendar cards, dev-mode Service Worker auto-purge, 500 interactive store apps, private Firebase/Local per-user saves with first-run setup wizard, and hardened Live Web browser proxy.

### Removed
- **Outdated `v1.9.0` portable download URLs in `README.md`:** Replaced legacy `Angel-OS-v1.9.0-portable-web.zip` links with the `v2.1.0` release artifact download links.

### Why Removed
- **Outdated `v1.9.0` download URLs:** Pointing visitors to `v1.9.0` distributed a pre-v2 build missing private per-user saves, the 500-app store, the redesigned taskbar tray, stacked Notifications + Calendar cards, and the Windows 95 unified Control Center.

---

## v2.0.3 — 2026-11-26

### Added
- **Windows 95 Unified Control Center Flyout (`#win11-quick-settings`):** Rebuilt the system tray Control Center flyout with classic Windows 95 window bevels, etched `fieldset`/`legend` groupboxes, sunken active navy toggle states, and recessed footer status readouts matching the unified tray button.
- **Core Hardware Toggles (`Wi-Fi`, `Display / CRT`, `Volume`, `Battery`):**
  - **Wi-Fi (`#qs-tile-wifi`):** Toggles wireless LAN connectivity, updates the Control Center status readout (`Connected` / `Off`), toggles a red diagonal slash on the taskbar `#tray-wifi-indicator`, and records a `NET_WLAN` hardware log entry.
  - **Display / CRT (`#qs-tile-crt`):** Toggles CRT scanlines with live status readout (`Scanlines On` / `Standard`) synchronized with `systemRegistry.crtEnabled` and the tray indicator.
  - **Volume (`#qs-tile-audio`) & Master Volume Slider (`#qs-volume-slider`):** Toggles mute/unmute and adjusts `systemRegistry.masterVolume` directly with a live tabular percentage readout (`#qs-volume-val`) and synced tray mute indicator.
  - **Battery (`#qs-tile-battery`):** Displays live battery charge level and power source (`AC` / `On` / `Saver`), toggles Battery Saver power mode (reducing display brightness and CRT overlay intensity via `body.os-battery-saver`), updates the tray battery fill color and recessed footer status (`#qs-footer-battery-text`), and records an `ACPI_PWR` hardware log entry.
- **Output Levels & Desktop/Devices Groupboxes:** Added tabular percentage readouts beside both the Volume and Brightness sliders and organized secondary desktop toggles (`56k Dial-Up`, `Night Light`, `Center Bar`, `Bar Labels`, `Top Taskbar`, `Auto-Hide`, `Tile Windows`, `Camera`, `Mic Access`) into a compact Win95 3-column grid.

### Removed
- **Flat ungrouped emoji quick-settings grid (`index.html`, `index.css`):** Removed the legacy 290px ungrouped emoji-tile layout inside `#win11-quick-settings` and the `.qs-icon` emoji wrapper class.

### Why Removed
- **Flat ungrouped emoji grid:** The previous flyout lacked dedicated **Wi-Fi** and **Battery** controls, omitted a **Volume** slider, and did not match the four hardware indicators displayed inside the unified taskbar Control Center button or the classic Windows 95 groupbox visual grammar.

---

## v2.0.2 — 2026-11-26

### Added
- **Dev Cache & Stale Service Worker Auto-Purge (`server.ts`, `osDualInstall.ts`, `vite.config.ts`):** Added `Cache-Control: no-store` headers for dev HTML/assets, a self-unregistering `/dev-sw.js` and `/sw.js` cleanup worker in development mode, client-side stale dev Service Worker unregistration, and Workbox `cleanupOutdatedCaches`, `skipWaiting`, and `clientsClaim` flags for production builds.
- **Raised Tactile System Tray Button Styling (`index.css`):** Upgraded `#taskbar .tray-group-btn` so the unified **Control Center** button (`Wi-Fi`, `CRT`, `Volume`, `Battery`) and the combined **Date/Time + Bell** button render as two clearly separated, raised beveled buttons at rest with crisp hover and pressed states.

### Removed
- **Development-mode Workbox Service Worker caching (`devOptions.enabled: true` in `vite.config.ts`):** Disabled the dev-mode PWA service worker in Vite.
- **Unconditional dev Service Worker registration (`osDualInstall.ts`):** Removed dev-mode execution of `registerSW({ immediate: true })`.
- **Orphaned `#tray-notif-btn` CSS selector (`index.css`):** Removed the obsolete rule targeting the retired standalone bell button.

### Why Removed
- **Development-mode Service Worker caching:** Running a precaching Service Worker in development caused browsers to continue serving stale `index.html` snapshots and older taskbar markup even after rebuilding or reloading. Disabling dev-mode SW caching and serving an auto-cleanup worker ensures live UI updates appear immediately while keeping production PWA offline caching intact.
- **Orphaned `#tray-notif-btn` selector:** The standalone bell button was replaced by the unified `#tray-datetime-notif-btn` control in `v2.0.1`, leaving the old CSS rule unused.

---

## v2.0.1 — 2026-11-26

### Added
- **Unified Control Center Taskbar Button (`#tray-qs-btn`):** Grouped the Wi-Fi, Display/CRT, Volume, and Battery status icons into one single interactive system tray button that opens the Quick Settings Control Center flyout. Live state indicators inside the unified button reflect audio mute status, CRT scanline state, and real-time device battery level/charging state via the Battery Status API (with a `100% AC` desktop fallback).
- **Unified Date/Time + Notification Bell Button (`#tray-datetime-notif-btn`):** Placed the notification bell and live unread badge directly beside the taskbar clock and date inside a single combined button at the right edge of the system tray.
- **Stacked Notification Center & Mini Calendar Flyout (`#tray-calendar-notif-flyout`):** Clicking the Date/Time + Bell button opens two distinct stacked cards above the taskbar (or below when docked at the top):
  - **Notifications Card (Top):** Displays recent OS events and trophies with a live count indicator, scrollable history, Clear All button, and empty state.
  - **Mini Interactive Calendar Card (Bottom):** Displays today's full weekday/date banner, an **Open Calendar** shortcut launching the full Calendar app, previous/next month pagination, a one-click **Today** jump button, a 7-column tabular-numeral day grid with a highlighted today indicator, and interactive date selection.
- **Shared Hardware Toggle Helpers & Mutual-Exclusion Dismissal (`index.ts`):** Added `toggleCrtScanlines()` and `toggleRetroSfxAudio()` helpers, synchronized `aria-expanded` and active pressed states on both tray buttons, and wired click-outside and `Escape` key dismissal across all taskbar flyouts.

### Removed
- **Fragmented individual system tray icon buttons (`#tray-notif-btn`, `#tray-crt-btn`, `#tray-sound-btn`):** Removed the separate standalone bell, CRT, and sound icon buttons from `#system-tray`.
- **Legacy clock-to-Quick-Settings redirect (`#tray-clock` click handler):** Removed the handler that forwarded clicks on the taskbar date/time to the Quick Settings Control Center.
- **Standalone unstacked `#notif-drawer` fixed drawer:** Replaced the isolated fixed-position notification drawer with the stacked Notification Center + Mini Calendar flyout container.

### Why Removed
- **Fragmented tray icon buttons:** Rendering Wi-Fi, CRT, and Volume as separate tiny buttons scattered hardware controls and created ambiguous click targets. Grouping Wi-Fi, Display/CRT, Volume, and Battery into one Control Center button gives all quick hardware controls a single logical entry point.
- **Clock-to-Quick-Settings redirect:** Clicking a taskbar clock and date is expected to reveal a calendar and notifications rather than hardware quick settings. Routing the combined Date/Time + Bell button to a stacked Notifications-over-Calendar flyout aligns taskbar interaction with standard desktop ergonomics.
- **Standalone fixed notification drawer:** Positioning notifications independently of the calendar caused awkward layout isolation and lacked date lookup. Mounting both cards inside a unified stacked container guarantees consistent spacing, single-action dismissal, and reliable positioning for both bottom and top taskbar docking.

---

## v2.0.0 — 2026-11-26

### Added
- **Windows-Style First-Run Setup Wizard (OOBE):** Brand-new visitors now enter a guided three-step desktop setup flow asking whether to create an account, choose a desktop theme, and configure default browser behavior before entering the desktop.
- **Private Per-User Accounts & Isolated Cloud/Local Saves (`osUserAccounts.ts`):**
  - Integrated Firebase Google Authentication and Firestore cloud persistence (`/users/{uid}/saves/primary`) protected by owner-only, schema-validated `firestore.rules` so each authenticated user's settings, installed apps, documents, bookmarks, stickies, taskbar order, and trophies remain strictly private and automatically restore on return visits.
  - Added isolated Local Offline Accounts (`angelos_v2_save_<profileId>`) with optional PIN protection and profile deletion, plus an ephemeral Temporary Guest mode.
  - Added Start Menu manual Save/Sync button, Account Setup Wizard launcher, and Sign Out / Switch Account flow that flushes saves and wipes workspace state cleanly before switching users.
- **500 New Interactive Apps in Ability to Install (`osAppStore500.ts`):**
  - Added 500 distinct, installable applications across 8 categories (`Games`, `Calculators`, `Creative`, `Dev Tools`, `Productivity`, `Science`, `Text`, `Utilities`) powered by 14 interactive mini-app engines (arcade games, memory match, reaction/typing tests, formula calculators, unit converters, pixel & sketch studios, drum/synth step sequencer, JSON/Base64/regex/UUID/hash dev tools, kanban/pomodoro/habit trackers, physics/astronomy/chemistry simulators, markdown & text analyzers, and system utilities).
  - Upgraded the Ability to Install UI with instant search across all 514 packages, 13 category tabs, an Installed-Only toggle, 50-items-per-page pagination, 1-click Quick Install alongside classic `.EXE` InstallShield setup, and dynamic Desktop & Start Menu shortcuts.
- **Hardened Live Web Proxy & Browser Recovery (`server.ts`, `osExtendedApps.ts`, `osStaticWeb.ts`):**
  - Expanded `/api/browse` redirect traversal from 4 to 8 hops, raised upstream request timeout from 7.5 seconds to 12 seconds, stripped `Content-Security-Policy-Report-Only` and duplicate `<base>` tags, and added formatted JSON/plain-text rendering.
  - Added `resetBrowseBackendState()` and prevented transient upstream failures from permanently marking the Express proxy as unavailable.
- **Dynamic Window Lifecycle & Taskbar Resilience (`index.ts`, `index.css`):**
  - Added reusable window chrome binding and dynamic window spawning/teardown (`ensureDynamicStoreWindow`, `storeMiniAppCleanups`) for all 500 store applications.
  - Added dynamic icon and title resolution in `getAppDockMeta()` and horizontal scroll containment on `#taskbar #taskbar-apps` so large numbers of open windows never compress the system tray or clock.

### Removed
- **Pre-seeded default local accounts (`Michael` and `Guest95`):** Removed hardcoded `Michael` and `Guest95` entries from `DEFAULT_SYSTEM_REGISTRY`, `loadSystemRegistry()` fallbacks, `osPhysicalBooter.ts`, and static `index.html` markup.
- **Shared global single-workspace persistence on boot:** Removed automatic fallback into a shared browser-wide profile without user sign-in or setup resolution.
- **Permanent session-wide Live Web proxy disabling on first transient error:** Removed the unconditional `markBrowseBackend('missing')` call on non-404/transient `/api/browse` fetch errors.

### Why Removed
- **Pre-seeded accounts (`Michael` / `Guest95`):** Hardcoded default profiles caused every visitor to land inside an unwanted pre-configured identity instead of setting up their own account. Removing them ensures clean first-run onboarding and strict account ownership.
- **Shared global persistence:** Storing all state under a single unisolated browser key caused different visitors or accounts to view and overwrite each other's workspace state. Replacing it with UID-scoped Firestore documents and profile-scoped local buckets ensures every user only loads their own save.
- **Unconditional proxy disabling:** Marking the `/api/browse` backend missing after a single slow or failing upstream host broke Live Web browsing for every subsequent URL in the session. Restricting the missing flag strictly to definitive HTTP 404 or SPA HTML fallback responses keeps Live Web reliable after transient network errors.
