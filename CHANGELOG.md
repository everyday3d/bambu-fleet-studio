# Changelog

All notable changes to **Bambu Lab Fleet Studio** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.16] - 2026-12-16

### Fixed
- **Repeated printer alerts**: A fault that dropped off and came back raised a new alert every time. It now alerts once, and again only after it has been gone for 10 minutes. The "Studio / Suite is not compatible with this device" notice (HMS 0500-0500-0001-0031) is about connected software, not the printer, and no longer raises an alert or shows on the card.

## [1.4.15] - 2026-11-28

### Fixed
- **Filament colour names (`#46`)**: The card picked the closest colour from a short list, so Bambu Cocoa Brown showed as "Dark Titanium Gray". It now includes every colour in every material from Bambu Studio's official list (342 entries, including gradient, multi-colour and clear spools) and matches them using the filament ID and colour codes the printer reports. Bambu spools show the colour and filament line, for example "Cocoa Brown • PLA Basic". Bambu filament is never guessed: a colour that isn't on the list shows its colour code. For other brands, a closest-colour name is marked with "≈". Official names are in English, plus Simplified Chinese. **Untested** on a live printer.

## [1.4.14] - 2026-11-27

### Fixed
- **Green "in use" slot on the wrong AMS (`#44`)**: With more than one AMS, the card could highlight the right slot number on the wrong unit, for example AMS 1 slot 3 while AMS 2 slot 3 was printing. Newer firmware reports the loaded slot together with its AMS unit, and Fleet Studio now reads that first. The debug report also shows what the printer sends for the active slot. **Untested** on a live printer with two AMS units.

## [1.4.13] - 2026-11-25

### Fixed
- **Green "in use" slot follows the printer (`#44`)**: When the printer switched to another AMS slot, for example after the first spool ran out, the green highlight stayed on the old slot until the next full AMS report. It now moves as soon as the printer reports the new slot. **Untested** on a live runout.

### Changed
- **The setup guide is hidden by default (`#44`)**: The guide no longer opens every time the card loads. Use the Guide button to show it, or set `show_walkthrough: true` in the card config to keep it open.

### Added
- **`show_header: false` card option (`#44`)**: Hides the top bar (title, counters and buttons) for people who only want the printer cards, for example with a single printer.

## [1.4.12] - 2026-11-20

### Changed
- **Debug report shows the camera stream state (`#43`)**: The report now has a "camera" section that says whether the printer uses the RTSP camera stream and what the printer reports about it (for example `disable` when the printer's LAN Mode Liveview switch is off). Only real stream addresses are hidden; plain switch values like `disable` are shown.

## [1.4.11] - 2026-11-19

### Fixed
- **Print hours you type in Edit Device now show on the card (`#43`)**: When ha-bambulab was installed, its total usage sensor always replaced the hours on the card, so a value entered in Edit Device never appeared (the odometer meters did). Hours you enter yourself now take priority over the ha-bambulab sensor. Printers where you haven't entered hours keep using the sensor as before. **Untested** with a live ha-bambulab sensor.

## [1.4.10] - 2026-11-19

### Fixed
- **AMS HT shows one slot (`#43`)**: An AMS HT holds a single spool, but the card drew four slots for it. It now shows one. The unit type is also read from the unit's own info code (3 = AMS 2 Pro, 4 = AMS HT), which was confirmed from a real X2D report. **Untested** on a live card.

### Changed
- **Debug logging now switches itself off after 5 minutes** instead of 30.

## [1.4.9] - 2026-11-19

### Fixed
- **AMS type is read from the printer (`#43`)**: The AMS type used to be guessed from the printer model, so an AMS HT showed up as an AMS 2 Pro on the X2D and as an AMS Lite on the A1. Fleet Studio now reads the attached AMS units from the printer's version info (AMS, AMS Lite, AMS 2 Pro) and treats units with ids from 128 up as AMS HT. The old model-based guess is only used when the printer doesn't say. **Untested**, as no AMS HT is available here; the manual AMS type override in Edit Device still works.

## [1.4.8] - 2026-11-18

### Added
- **"Setup incomplete" alert on the card (`#43`)**: A printer that is missing its IP address, serial number or LAN access code now shows a clear alert on its card ("Missing: LAN access code. Click Edit Device…") instead of just blank temperatures and AMS. Previously this only appeared in the Home Assistant log, so a printer that was never configured looked like a bug.

## [1.4.7] - 2026-11-18

### Fixed
- **Debug window is easier to use (`#43`)**: The debug switch is now a clear **Turn debugging ON / OFF** button with an ON/OFF status label instead of a small checkbox, and debug logging now switches itself off after 30 minutes so it can't be left running by accident.
- **Printer named like its model**: A printer named just like its model (for example "P2S") no longer has its model hidden in the debug report.

## [1.4.6] - 2026-11-18

### Added
- **🐞 Debug log for troubleshooting (`#43`)**: A new **🐞 Debug** button on the Fleet Studio header opens a window where an administrator can switch debug logging on, then copy a report to paste into a GitHub issue. The report shows connection events, message counts, which fields each printer sends, and the last 20 raw printer messages. Serials, IP addresses, access codes, Wi-Fi names, printer names, file names, MAC addresses, emails and links are removed automatically. Turn it off when you're done. *Please tell us if you ever spot personal details in a report.*

## [1.4.5] - 2026-11-18

### Fixed
- **False "printer error" alerts when slicing or sending a print**: The critical "reported a print error or HMS fault" alert could fire when nothing was wrong, for example right after Home Assistant restarted or while the printer prepared a new job. The first fault report after connecting is now treated as a baseline, and only serious or fatal HMS entries trigger an alert. When an alert does fire, a warning in the log shows exactly what caused it. *The HMS severity filter is untested; please report any real faults that were missed.*
- **Better connection diagnostics (`#43` — *Untested; Community Feedback Needed!*)**: A printer is now only counted as sending full status once real temperature data arrives. The "No full status report" warning also shows whether the printer is online, a successful MQTT connection is logged, and a printer with a missing IP, serial or access code now logs why it didn't start.

## [1.4.4] - 2026-11-18

### Fixed
- **Clearer warning when a printer never sends full status (`#43` — *Untested; Community Feedback Needed!*)**: If a printer connects but doesn't send temperatures, AMS or device data within 30 seconds, Fleet Studio now logs a single warning showing how many messages arrived and which fields were in the last one. This doesn't fix the blank temperature/AMS cards some `X2D` and `A1` users see, but it shows us what those printers are actually sending so we can.

## [1.4.3] - 2026-11-17

### Fixed
- **Conflict with the ha-bambulab integration's cards (`#43`)**: The placeholder cards Fleet Studio registers for old `ha-bambulab-*` dashboards could claim the names `ha-bambulab-ams-card`, `ha-bambulab-print_status-card` and `ha-bambulab-spool-card` before the real ha-bambulab integration loaded, causing its cards to fail with "name has already been used" errors. The placeholders are now registered a few seconds after the page loads, and only if nothing else has taken those names. *Untested with ha-bambulab installed alongside; please report back if you still see the error.*

## [1.4.2] - 2026-11-17

### Fixed
- **Blank temperatures / progress / AMS after a print (`#43` — *Untested; Community Feedback Needed!*)**: Some printers (reported on `X2D` and `A1`) showed the Idle/Finished status and print hours but no temperatures, progress or AMS. The root cause isn't confirmed yet, so this release adds a safety net and better diagnostics. If a printer connects but doesn't send its full status, the integration now asks again every `10s` (instead of `60s`) until it arrives. The first unreadable message and every printer disconnect are now logged with details, so we can see what's going on. I don't have an `X2D` here, so please report back in [#43](https://github.com/everyday3d/bambu-fleet-studio/issues/43) if you still see blank cards.

## [1.4.1] - 2026-10-24

### Added
- **🛠️ Printer Maintenance Reminders & 1-Click Reset Log (`#42`)**:
  - Keeping up with routine maintenance across multiple printers is easy to forget until a print starts acting up. Each printer now keeps track of its own print hours and reminds you when it's time to **wipe down carbon rods or lubricate linear rails** (every `250h`), **clean and regrease the Z lead screws** (every `500h`), **brush out the extruder gears and check the nozzle** (every `500h`, or clean the optics on an `R1` Laser), and **swap out the carbon air filter** on enclosed printers (every `400h`).
  - Added a small **`🛠️ OK`** or **`🛠️ Due`** badge right inside the Odometer box on each printer card, plus a maintenance tracker inside **✏️ Edit Device** where you can click **✓ Reset** on any item (or **✓ Reset All**) whenever you finish servicing a printer.

## [1.4.0] - 2026-10-24

### Added
- **🔧 Bambu Lab H2C 7-Nozzle Changer & H2D / X2D Dual-Nozzle Support (`#41` — *Untested; Community Feedback Needed!*)**:
  - **H2C Vortek 7-Nozzle Changer Rack**: H2C printer cards now include a dedicated **Vortek 7-Nozzle Changer** section showing the **fixed Left nozzle** alongside all **6 swappable Right induction hotends (`R1`–`R6`)**, including which nozzle is currently mounted, which slots are docked or empty, nozzle sizes (`0.2mm`–`0.8mm`), flow types (`Standard` or `High-Flow`), and print hours.
  - **Dual-Nozzle Temperatures (`L + R`)**: `H2C`, `H2D`, `H2D Pro`, and `X2D` cards now show both **Left (`L`)** and **Right (`R`)** nozzle temperatures and targets side-by-side, and Smart Plug safety locks now wait until **both** nozzles cool below `60°C` before allowing power-off.
  - **🧪 Help Us Test `H2C` & `X2D`**: Since we don't have a physical `H2C` or `X2D` in our shop yet, this support is marked **Beta / Untested**. If you own an `H2C` or `X2D`, please try it out and let us know in **[GitHub Issues](https://github.com/everyday3d/bambu-fleet-studio/issues)** or **[Discussions](https://github.com/everyday3d/bambu-fleet-studio/discussions)** how it looks and if anything needs tweaking!
- **🎉 Now Available in the Official HACS Store**:
  - **Bambu Lab Fleet Studio** has been reviewed and merged into the official **HACS Default Store** (`hacs/default#11882`), with improved camera streaming security and automatic Home Assistant repair alerts if a printer's LAN Access Code ever changes.

## [1.3.4] - 2026-10-24

### Security & HACS Compliance (Frenck Review Round 3 — Fixes #40)
- **Signed Camera Cache-Busting Query Parameter (`_ts`)**: Included `?_ts=<timestamp>` inside `_sign_camera_url()` and `_build_printer_notification_data()` **before** calling `async_sign_path()`, so `_ts` is signed inside `authSig` query parameter claims. Removed all client-side `&_ts=` appends in `bambu-fleet-cards.js`; both the card stage loop (`_startRtspFrameLoop`) and camera modal polling (`startModalFramePolling`) now consume fresh server-signed URLs from `/api/bambu_fleet_studio/status`.
- **Thread-Safe Issue Registry Scheduling (`functools.partial`)**: Wrapped `async_create_issue` and `async_delete_issue` in `functools.partial(...)` when scheduling via `self.hass.loop.call_soon_threadsafe(...)` in `_mqtt_loop` so keyword arguments (`is_fixable`, `severity`, `translation_key`, `translation_placeholders`, `learn_more_url`) execute cleanly on the Home Assistant event loop without raising `TypeError`.

## [1.3.3] - 2026-10-24

### Security & HACS Compliance (Frenck Review Round 2 — Fixes #39)
- **Universal HTML Escaping in Frontend Cards**: Ran every interpolated value in `bambu-fleet-cards.js` through `escapeHtml()`, including dropdown option labels/values, entity pickers (`friendly_name`), hardware cards, serial badges, and bed plate options.
- **MQTT Access Code Auth Circuit-Breaker & Exponential Backoff**: On invalid LAN access codes (`rc in (4, 5, 134, 135)`), halted loop retries and registered repair issues in Home Assistant's Issue Registry (`bad_access_code_{serial}`) via `async_create_issue`. Added exponential backoff (up to 60s) on general network disconnects. Automatically cleared repair issues on successful connection (`rc == 0`).
- **Authenticated Camera Views with HMAC Path Signing**: Applied `async_sign_path` in `to_status_dict` for live camera snapshots (4-hour expiration) and camera streams (4-hour expiration). Applied `async_sign_path` with 24-hour expiration to push notification snapshot attachments. Updated frontend card `<img src>` elements to consume signed URLs.
- **Zero Foreign Namespace / Integration Tampering**: Completely removed background auto-importing of `bambu_lab` (`ha-bambulab`) config entries, removed `/api/bambu_lab/*` routes from discovery views, removed foreign config entry deletion in frontend modal, removed foreign entry reloads, and removed `handler: "bambu_lab"` fallback flows.
- **Notification Domain Whitelist & Entity Verification**: Added prefix validation in `async_update_notifications` (`notify.`, `switch.`, `light.`, `media_player.`) and validated target service existence in `async_send_notification` before calling `hass.services.async_call`.

## [1.3.2] - 2026-10-24

### Security & Compliance (HACS Review Feedback — Fixes #38)
- **Authenticated Camera Views**: Set `requires_auth = True` on camera snapshot and stream endpoints; automatically generate and pass temporary HMAC-signed URLs (`async_sign_path`) with 4-hour validity for dashboard viewing and 24-hour validity for Companion App notifications.
- **Strict Administrator Privilege Enforcement**: Guarded all state-modifying REST endpoints (`/printers`, `/command`, `/notifications`, `/discover_serial`) with an administrator check (`request["hass_user"].is_admin`), returning HTTP 403 for non-admin sessions.
- **Service & Entity Validation**: Restricted notification dispatches strictly to `notify` and `persistent_notification` domains; validated target entities for cooldown plugs (`switch.*`), RGB lighting (`light.*`), and voice alerts (`media_player.*`).
- **MQTT Auth Failure Circuit Breaker**: Detected bad access code responses (`rc in (4, 5, 134, 135)`), suspended tight reconnect loops, and created an issue in Home Assistant's Issue Registry (`issues.bad_access_code`) to notify the user until credentials are updated.
- **XSS Prevention in Frontend Cards**: Added universal HTML escaping across all interpolated dynamic values (printer names, print task names, HMS messages, spool types and colors).
- **Static Card Serving & De-duplication**: Removed duplicate root `bambu-fleet-cards.js`, added `frontend` to integration dependencies in `manifest.json`, and registered the card via `async_register_static_paths` and `add_extra_js_url`.
- **Cleaned Hardcoded Device References**: Removed all hardcoded `jims_iphone` occurrences from the frontend card.
- **Integration Unload Cleanup**: Ensured `async_unload_entry` stops all runtimes and clears `hass.data[DOMAIN]`.
- **Documentation Refinement**: Removed obsolete `configuration.yaml` recommendation from `README.md`.

### Added
- **Boxerdawg3D maker logo** in the Fleet Studio Command Center header, embedded as a transparent PNG (no extra file to install), with a faint light outline so it stays readable on dark glass.

## [1.3.1] - 2026-10-12

### Added
- **Live Bambu Lab Fleet Studio Integration Version Badge & GitHub Release Update Indicator (`⬆`) (`#37`)**:
  - Added a clickable `.cmd-version-pill` integration version badge (`v1.3.1 ✓`) in the top Fleet Studio Command Center header next to `LAN • TLS` that displays the installed **Bambu Lab Fleet Studio** integration version and automatically checks `everyday3d/bambu-fleet-studio/releases/latest` (via both `/api/bambu_fleet_studio/status` backend cache and browser fallback).
  - When a newer release of **Bambu Lab Fleet Studio** is available on GitHub, the badge highlights in glowing amber/emerald with an animated up arrow (**`v1.3.1 ⬆ vX.Y.Z`**) and links directly to the latest GitHub Release download & changelog page.
- **Deep-Linked Push Notifications Directly to Target Printer Card + Exact Filament Grams (`g`) & Meters (`m`) Used (`#36`)**:
  - Upgraded Print Complete, HMS Fault, Low Spool, Safe Cooldown, and Test push notifications (`notify.mobile_app_*`) so tapping the notification or its actionable buttons (**`🎯 <Printer Name> Card`** and **`📹 Live Camera`**) deep-links directly to `/bambu-fleet/fleet-overview?printer=<serial>&prefix=<prefix>#printer-card-<prefix>`, automatically scrolls the target printer's card into the center of the viewport inside `BambuFleetStudio.shadowRoot`, highlights it with a glowing focus border, and optionally opens the live camera modal (`&camera=1`).
  - Added `BambuPrinterRuntime.get_job_filament_usage()` (`⚖️ Filament Used: <weight>g (<length>m)`) to Print Complete and Test notifications, with automatic fallback calculation from job/RFID odometer extrusion deltas when `.3mf` `print_weight` is `"0"` or `"—"`.
- **WLED Live Print Progress Bar (`0%` → `100%`), 3× Completion Flash, Solid Green & 5-Minute Auto-Shutoff (`#35`)**:
  - Upgraded **🌈 RGB Status Light Sync (`rgb_light_sync`)** for WLED strips (`light.wled` / `number.wled_intensity` + direct WLED HTTP JSON API `/json/state`):
    - **Live `0%` → `100%` Print Progress Bar**: Sets WLED to the `Percent` effect (`fx: 98`) with a black unlit background (`[0, 0, 0]`) and updates `number.<slug>_intensity` (`ix: 1..99`) in real time as the active printer's `mc_percent` advances so the lit LED bar grows proportionally from `0%` to `100%` along the strip.
    - **100% Completion Celebration (3× Flash → Solid Emerald Green → 5-Minute Auto-Shutoff)**: Upon reaching `100%` / `finish`, fills the bar to `100%`, flashes **Emerald Green (`[16, 185, 129]`) 3 times**, holds **100% Solid Emerald Green** across all LEDs, and automatically shuts off the WLED / RGB status light after **5 minutes (`300s`)** if no other printer is actively printing.
    - **Interactive WLED Progress Bar Demo (`🎨 Test Light` / `test_wled_bar`)**: Promoted the WLED Status Bar selector & 8-button interactive test toolbar to the top of the **🔔 1-Click Printer Notifications & Automations** modal.
- **Offline Printer `Last Online:` Timestamp & Relative Duration Readout (`#34`)**:
  - Offline printer cards now display a **`🕒 Last Online: <relative> (<time>)`** pill badge next to the `OFFLINE` status pill, inside the Camera Offline viewport box, and in the **`➕ Add / Manage Printer`** network discovery list (localized across all 12 supported languages).
  - Persists `last_online_ts` in `BambuPrinterRuntime` (`.storage/bambu_fleet_studio.printers`) across Home Assistant restarts, with automatic fallback to Home Assistant entity `last_changed` (`binary_sensor.<prefix>_online`, `sensor.<prefix>_print_status`, or bound Smart Plug `switch.*` power-off timestamp) and browser `localStorage` (`bambu_fleet_studio_last_online_v1`).
- **4 User-Configurable 1-Click Smart Home & Hardware Automations (`#33`)**:
  - **🌈 RGB Status Light Sync (`rgb_light_sync` — `light.*`)**, **🔊 Smart Speaker Voice Alert (`tts_voice_alert` — `media_player.*` with 🌙 Quiet Hours)**, **🔌 Safe Cooldown Smart Plug Auto-Off (`safe_cooldown_plug_off` — `switch.*` $\le 50^\circ\text{C}$)**, and **📦 Low Spool Filament Alert (`low_spool_alert` — AMS RFID Watchdog $\le 15\%$)**.
- **Persistent Notification Target Save Button & Streamlined Read-Only Filament Studio (`#32`, `#35`)**:
  - Added an inline **`💾 Save`** button with a live **`✓ Saved: <service>` / `● Unsaved — Click Save`** status badge next to **`Notification Target Service`** (`#autoNotifySel`) plus a **`💾 Save Settings`** primary button in the footer of the **🔔 1-Click Printer Notifications & Automations** modal (`bambu-fleet-cards.js`).
  - Removed the manual Filament Spool Edit modal (`mode === "spool"`) and click-to-edit handlers on AMS tray slots, keeping Cross-Fleet Filament Studio and AMS decks strictly clean, read-only live telemetry with 1-click **`🎯`** printer location.
- **Expanded 100% Local-LAN Project Roadmap & Multi-Provider AI Vision Guard (`README.md` & GitHub Discussion `#30`)**:
  - Updated the roadmap with 8 Local-LAN-first feature modules (including **Multi-Provider AI Vision Guard** supporting `Ollama`, `Gemini`, `OpenAI`, `Claude`, `OpenRouter`, and HA AI Tasks, **Live G-Code Object Skip (`skip_objects`)**, **Timelapse Archiver + Smart Plug `kWh` Ledger**, **Workshop Air Quality / BentoBox Exhaust Automation**, and **Wall-Tablet Multi-Camera Matrix Wall**), moved scratched-off completed milestones (`~~...~~ ✅`) to the bottom, and marked remote AMS active drying initiation as a Cloud/Touchscreen-only firmware restriction.

### Fixed
- **iOS Companion App Notification `404` Attachment Banner Fix (`#36`)**: Omitted relative `/api/bambu_fleet_studio/camera/...` `data.image` attachment URLs when Home Assistant `external_url` is unset, preventing the iOS `NotificationServiceExtension` from resolving relative paths against stale Nabu Casa `hooks.nabu.casa` cloudhook URLs and displaying an `HTTP 404` attachment error banner.
- **Fleet Odometer KPI Pill `undefined` Readout Fix (`#37`)**: Added `primary: metersDisplay` and `kg: kgDisplay` aliases to `formatOdometer()` in `bambu-fleet-cards.js` so the 4th Command Bar KPI pill renders total fleet hours and extruded kilometers (`2607.3h • 11.73 km`) cleanly.

## [1.3.0] - 2026-10-12

### Added
- **Per-Printer Extrusion Odometer (`m` / `km` / `kg` / `Spools`) & Live Print Hours Tracker (`#24`)**:
  - Upgraded the 4th telemetry tile on every printer card to **`⏱️ Hours & Odometer`**, displaying cumulative lifetime print/laser hours alongside extruded filament length (`m` or `km` when $\ge 1000\text{ m}$), extruded mass (`kg`), and equivalent 1 kg spools (`📦 ~X.X Spools (X.XXkg)` at $330\text{ m} \approx 1\text{ kg}$ of $1.75\text{ mm}$ filament), plus active job filament weight & length (`⚖️ <g>g • 📏 <m>m`) in the job progress bar and fleet-wide odometer totals in the top Command Bar KPI pill.
  - Added real-time Local LAN MQTT odometer accumulation in `custom_components/bambu_fleet_studio/__init__.py` (`_apply_print_dict`), tracking elapsed `RUNNING` seconds (`usage_hours`), `.3mf` job filament length/weight × `mc_percent` progress deltas, and Bambu RFID `remain%` drops (`1% ≈ 3.3m` / `10g`), persisted to `.storage/bambu_fleet_studio.printers`.
  - Added baseline odometer calibration in the **`✏️ Edit Device`** modal (`Total Print Hours (h)` + `Lifetime Extruded Filament (m)` with a 1-click **`⚡ Est. from Hours`** button at $\sim 4.5\text{ m/h}$ and live `spools / kg / km` preview) that updates in-memory and `.storage` state without dropping the active Port 8883 TLS MQTT connection.
- **Model-Size-Aware Build Plate Selector — Official Bambu Lab + BIQU CryoGrip & Panda Plates (`#25`)**:
  - Added `BUILD_PLATE_CATALOG` and `getBuildPlateOptionsForModel()` tailored to each printer's physical build volume (`180×180mm` for `A1 Mini`, `256×256mm` for `A1`/`P1P`/`P1S`/`P2S`/`X1C`/`X1E`, `350×320mm` for `H2D`/`H2C`/`H2S`/`X2D`, and `400×400mm` for `R1` Laser).
  - Includes all **Official Bambu Lab Plates** (*Textured PEI Plate*, *Smooth PEI Plate*, *Dual-Texture PEI Plate*, *Cool Plate SuperTack*, *Cool Plate (PLA)*, *High Temperature Plate*, *Engineering Plate*, and *3D Effect Sheets*: Carbon Fiber, Diamond, Starry, Galaxy) plus **BIQU CryoGrip & Panda Plates** (*🧊 BIQU CryoGrip Pro Glacier*, *❄️ BIQU CryoGrip Pro Frostbite*, *🐼 BIQU Panda BuildPlate Double-Sided Textured PEI*, and *🍊 BIQU Panda Juicy Plate*).
  - Clicking the **`🛏️ Build Plate / Bed & Chamber`** tile or opening **`✏️ Edit Device`** allows instant build plate selection with cyan `🧊 BIQU ...` / emerald `🟢 ...` plate badges on every printer card.
- **Complete Simplified & Traditional Chinese Localization (`zh` / `zh-Hans` — 🇨🇳 简体中文 & `zh-tw` / `zh-Hant` — 🇹🇼 繁體中文) (`#23` — *Untested / Community Feedback Needed*)**: Added full Simplified Chinese (`zh`) and Traditional Chinese (`zh-tw`) localization across the frontend Lovelace suite (`bambu-fleet-cards.js`) and standalone Home Assistant backend integration (`custom_components/bambu_fleet_studio/strings.json` & `translations/{en,zh-Hans,zh-Hant}.json`). *(Note: Chinese `ZH` / `ZH-TW` localization is currently untested in production—community feedback and terminology corrections are very welcome!)*
  - **Locale Auto-Detection & Selector**: Added `🇹🇼 繁體中文 (zh-tw)` alongside `🇨🇳 简体中文 (zh)` in `SUPPORTED_LANGUAGES`, and updated `normalizeLangCode()` to automatically map `zh-Hans` / `zh-CN` / `zh-SG` → `zh` and `zh-Hant` / `zh-TW` / `zh-HK` / `zh-MO` → `zh-tw`.
  - **Localized Bambu Filament Color Palette & Bilingual Search**: Added Simplified and Traditional Chinese names to all 26 entries in `BAMBU_COLOR_PALETTE` (`玉石白`, `象牙白`, `竹炭黑`, `哑光黑` / `霧面黑`, `拓竹绿` / `拓竹綠`, `樱花粉` / `櫻花粉`, `天空蓝` / `天空藍`, `丝绸金` / `絲綢金`, etc.) with bilingual English + Chinese search matching in `collectFleetSpools()`.
  - **Full Filament Studio, Top Lovelace Header Tabs & 4-Step Walkthrough Localization**: Localized all Cross-Fleet Filament Studio KPI pills, Color Family filter pills, Ready-to-Print / Empty Slot toggles, spool status pills, top Lovelace header tabs (`机队总览` / `機隊總覽`, `耗材工坊`, `添加打印机` / `新增列印機`), 17-model hardware showcase subtitles, and 6-series 4-Step Setup Walkthrough cards.
- **Multi-Color Neon SVG & 3D Hardware Icon Suite for Lovelace Header Tabs, Command Bar & Printer Cards (`#22`)**: Replaced Home Assistant's 1980s monochrome wireframe top view tab icons (`mdi:printer-3d` / `mdi:printer-3d-nozzle-outline`) and flat OS emojis (`🎨`, `🔔`, `📖`, `➕`, `💡`, `🔄`, `✏️`, `🗑️`, `📹`, `🖼️`, `🎛️`) with a bespoke **High-Contrast Multi-Color Neon SVG & 3D Hardware Icon Suite** (`SVG_ICONS` + `enhanceLovelaceTopTabs()`). Dynamically upgrades Home Assistant's `hui-root` top header tabs into glowing dark-glass pills with multi-color vector SVGs (`Fleet Studio`, `Filament Studio` with live loaded spool badge, `Add Printer`), miniature 3D Bambu printer studio renders (`Bambu A1`, `Bambu P2S`, `Bambu P1S`, `A1 Mini`) with live online status dots, and bold labels. Keeps the main `Fleet Studio` overview uncluttered (`show_filament_finder: false` by default) while the dedicated **`Filament Studio`** icon tab (`path: "filament-studio"`, `mode: "filament_only"`) is always visible at the top of the screen.
- **Dedicated Cross-Fleet Filament Studio Area, Color Name Resolver & Live LAN MQTT AMS Slot Programmer (`#21`)**: Promoted the Cross-Fleet Filament & Spool Studio into a dedicated **`Filament Studio`** Lovelace view tab (`mode: "filament_only"`) at the top of the screen plus an expandable drawer on the main overview. Added RGB Euclidean distance color-name resolution (`resolveSpoolColorInfo` against `BAMBU_COLOR_PALETTE` so raw `PLA` + hex trays display and search as `Bambu Green • PLA Basic`, `Sakura / Coral Pink • PLA`, `Ice / Sky Blue • PLA`, `Crimson / Scarlet Red • PLA Basic`, `Mandarin Orange • PLA`, `Charcoal Black • PLA`, `Ash / Light Gray • PLA`, `Jade White • PLA`), **Color Family filter pills** (`Green`, `Blue / Cyan`, `Red / Pink`, `Orange / Gold`, `Black / Gray`, `White`, `Purple / Brown`), **`🟢 Ready to Print Now`** filter (online idle printers), **`👁️ Show/Hide Empty Slots`** toggle, AMS `% RH` humidity warnings on spool cards, and an interactive **🎨 Spool Studio & Live LAN MQTT AMS Slot Programmer Modal** (`ams_filament_setting` over Port 8883 TLS + `localStorage` custom label/remaining weight overrides). Also fixed `_restoreScrollContext` so clicking Filament Studio controls never scrolls the page away.
- **Modern Glassmorphic Command Bar with Live Print Ticker & Interactive KPI Filter Dock (`#18`)**: Redesigned `.cmd-bar` with a `backdrop-filter: blur(18px)` dark-glass surface, top gradient accent hairline, custom vector 3D-printer emblem with live status dot, `LAN • TLS` protocol pill, dynamic **Live Print Ticker** subtitle (displays active printer progress & ETA when printing), compact top-row `🌐` language pill, **loaded spool count badge** on the Filament Finder button, and an interactive **4-segment KPI filter dock** (`All`, `Online`, `AMS`, `Alerts`) that filters the printer grid on click with zero extra toolbar clutter.
- **100% Standalone Local LAN MQTT & Camera Engine — Zero `ha-bambulab` Dependency (`#15`)**: Added bundled self-contained Home Assistant backend integration (`custom_components/bambu_fleet_studio/`) and standalone frontend telemetry/command runtime in `bambu-fleet-cards.js`. Connects directly to Bambu Lab printers and lasers over **Local LAN MQTT TLS (`Port 8883`, `bblp` + 8-Char Access Code)** and streams live video directly via **Port 6000 TLS JPEG** (`A1`, `A1 Mini`, `A2L`, `P1P`, `P1S`) and **Port 322 RTSPS TLS-to-RTSP Digest Auth Bridge** (`P2S`, `X1C`, `X1E`, `X2D`, `H2` series, `R1`) without requiring `greghesp/ha-bambulab` or any external custom component. Includes persistent storage (`.storage/bambu_fleet_studio.printers`), automatic one-time migration of existing printer IP/Serial/Access Code credentials, `/24` LAN Port 8883 TLS auto-discovery scanner, and native HTTP endpoints (`/api/bambu_fleet_studio/{status,printers,command,camera,camera_stream,discover_serial,scan_network}`).
- **12-Language `i18n` Localization (`en`, `de`, `fr`, `es`, `it`, `nl`, `pl`, `pt`, `ru`, `zh`, `zh-tw`, `ja`) (`#14`, `#17`, `#23`)**: Added built-in multi-language translation dictionary (including **Russian `ru` — 🇷🇺 Русский** and **Chinese `zh` / `zh-tw`**; *note: `RU`, `ZH`, and `ZH-TW` are currently untested in production—community feedback welcome!*) with automatic detection from `hass.language` / `navigator.language`, optional card YAML `language:` configuration (plus visual card editor dropdown), and an instant **`🌐 Auto / Language`** switcher dropdown in the Command Bar (`localStorage` persisted).

### Fixed
- **MQTT Access Code Rejection Diagnostics & Zero-Exposure Credential Masking (`#28`)**: Added `auth_failed` (`authFailed`) detection in `BambuPrinterRuntime._mqtt_loop` (`custom_components/bambu_fleet_studio/__init__.py`) when a printer's Port `8883` TLS broker returns MQTT `CONNACK` `rc in (4, 5, 134, 135)` (`Not Authorized`), surfacing a high-visibility **`🔑 LAN Access Code Rejected (Port 8883 TLS)`** banner on the printer card instead of silently displaying `OFFLINE`. Also hardened `GET /api/bambu_fleet_studio/printers` so the backend never returns plaintext `access_code` values over HTTP (returning `has_access_code: bool` instead) and masked `#codeInp` as `type="password"` in both **Add Printer** and **Edit Device**.
- **Cross-Fleet Filament Studio `i18n` Key Resolution (`ff_status_ready` / `ff_ready_status`, `ff_ready_btn`, `ff_live_lan_badge`, `ff_search_ph`) (`#26`)**: Mapped all 15 Filament Studio & Walkthrough `t()` alias keys across all 12 supported languages and updated `t()` to resolve `I18N_KEY_ALIASES` against `I18N_EXTRA`, ensuring `🟢 Ready`, `🖨️ Printing`, and `💤 Offline` pills render properly when filtering by Ready spools.
- **Automatic DHCP IP Change Self-Healing & Add/Edit Modal Credential Preservation (`#20`)**: Fixed an issue where a router DHCP lease change left a printer offline until manually re-paired. `async_scan_bambu_network` (`__init__.py`) and `fetchStandaloneFleet` (`bambu-fleet-cards.js`) now automatically detect `ip_changed` by matching the printer's 15-character Serial Number on Port 8883 TLS and self-heal `host` in `.storage/bambu_fleet_studio.printers`, while preserving the saved `access_code` on the backend during 1-click IP updates in **Add Printer** / **Edit Device**.
- **Full-Width Desktop Dashboard Layout & Standalone MQTT Reconnect Loop Fix (`#19`)**: Added `getGridOptions()` (`{ columns: "full", rows: "auto" }`) and `getLayoutOptions()` (`{ grid_columns: "full", grid_rows: "auto" }`) on `BambuFleetStudio` and switched `bambu-fleet` Lovelace views to `type: "panel"` so desktop viewports span 100% screen width instead of compressing into a narrow ~500px single column. Fixed `_mqtt_loop` in `custom_components/bambu_fleet_studio/__init__.py` where `on_disconnect` set `self.online = False` and caused the inner loop condition `if self.online and (time.time() - self.last_seen) > 180.0:` to spin forever without reconnecting when an A1/ESP32 broker recycled idle TLS sockets, and added frontend auto-reload self-healing + camera frame availability preservation in `bambu-fleet-cards.js`.
- **Mobile Command Bar & Printer Card Pill Overflow + `snake_case` `i18n` Key Resolution (`#16`)**: Constrained `.cmd-bar`, `.p-card`, `.cmd-kpis`, `.cmd-actions`, `.p-telemetry-grid`, and `.ams-slots-grid` using `minmax(0, 1fr)` CSS Grid tracks, `min-width: 0; max-width: 100%; box-sizing: border-box; overflow: hidden; text-overflow: ellipsis;` on `.cmd-btn` and `.lang-select`, and full-width `grid-column: 1 / -1` on `.cmd-btn.primary` (`➕ Add Printer`) so action pills never bleed outside card boundaries on mobile viewports (`<= 680px` / `<= 420px`). Also mapped all 91 `snake_case` `t()` keys (`cmd_subtitle`, `kpi_printers`, `btn_filament_finder`, `tel_nozzle`, etc.) across all languages, added `.flag` properties to `SUPPORTED_LANGUAGES` (eliminating `undefined 🌐 Auto (HA)`), and fixed `STANDALONE_FLEET_STATE.lastFetch === 0` so standalone printer status loads immediately on card mount.

## [1.2.3] - 2026-10-11

### Fixed
- **Automatic Fahrenheit (`°F`) → Celsius (`°C`) Temperature Normalization (`#12`)**: Fixed an issue on Home Assistant systems configured with Imperial/US units where printer temperature sensors (`nozzle_temperature`, `nozzle_target_temperature`, `bed_temperature`, `bed_target_temperature`, `chamber_temperature`, and `ams_*_temperature`) reported in `°F` (e.g. `73.4°` nozzle / `75.2°` bed / `Target 32.0°` when idle at room temperature, and falsely triggered the `> 60°C` Smart Plug thermal safety lock). All printer and AMS temperature sensors now automatically inspect `attributes.unit_of_measurement` and normalize `°F` values to 3D-printing Celsius (`°C`) with explicit `°C` unit labels.
- **AMS Lite Open-Air Sensor Handling (`#12`)**: Because the Bambu `AMS Lite` is an open-air rotary feeder with no enclosure temperature or humidity sensor (`0°C` / `32.0°F` and `0%` humidity), `AMS Lite` decks now display a clean **`🌬️ Open-Air Rotary`** hardware badge instead of dummy `🌡️ 0°C` / `💧 Idx 1` enclosure chips.

## [1.2.2] - 2026-10-11

### Added
- **Inline Chamber Temperature, Aux/Chamber Fans & Door Sensor Telemetry (`#11`)**: On enclosed printers (`P2S`, `P1S`, `X1C`, `X1E`, `X2D`, `H2`, `R1`), the existing Build Plate tile now shows `🛏️ Bed & Chamber` with live chamber temperature (`• 🏠 24°`) and door state (`🚪 Door Closed` / `🚪 Door Open`), the Cooling & Speed tile sub-line shows live `Aux %` and `Chamb %` fan speeds alongside the speed profile, and an inline `🚪 Door Open` pill appears in the card header only when the enclosure door is open.
- **Actual AMS Relative Humidity (`% RH`) & Wet-Filament Highlight (`#11`)**: Reads `sensor.*_ams_<N>_humidity` (`% RH`) alongside `humidity_index` inside the existing AMS header badge (e.g. `💧 47% RH • Idx 5`), automatically highlighting the pill in amber (`>= 45% RH`) or red (`>= 55% RH`) with `⚠️` when desiccant or active drying is needed.
- **Exact Finish Clock Time in Existing ETA Badge (`#11`)**: Displays the target completion clock time alongside the remaining countdown inside the existing `⏱️` job progress pill (e.g., `1h 12m • 7:42 PM`) when a print is active.

## [1.2.1] - 2026-10-11

### Fixed
- **P2S / X1 / H2 RTSPS Camera Live Feed Fix (`#10`)**: Resolved an issue where RTSPS cameras (`P2S`, `X1C`, `X1E`, `H2D`, `R1`) displayed a black 320×240 placeholder image with a red exclamation mark (`!`) even after enabling `LAN Only Liveview`. Root cause: Home Assistant Core's `/api/camera_proxy_stream/` endpoint invokes `camera._async_camera_image()` directly, bypassing `use_stream_for_stills = True` and returning `BambuLabRtspCamera.camera_image()`'s hardcoded 320×240 red-exclamation fallback instead of decoding the RTSPS stream. RTSPS cameras now use double-buffered offscreen preloading against `/api/camera_proxy/camera.<id>` (which calls `camera.async_camera_image()` → `stream.async_get_image()` and delivers full 1920×1080 HD live frames) in both the card viewport and fullscreen lightbox modal.
- **Zero-Scroll Card Action & Chamber Light Toggle (`#10`)**: Fixed a bug where clicking any button on a printer card (such as toggling the Chamber Light `💡` ON/OFF or switching viewport tabs) caused the dashboard page to scroll back to the top and momentarily blinked live camera streams. Added scroll-container & viewport-card-offset anchoring (`_captureScrollContext` / `_restoreScrollContext`), live camera `<img>` DOM node preservation across `_render()` updates, `type="button"` + `btn.blur()` focus management, and instant optimistic UI toggling on the Chamber Light buttons.
- **Notification Automation Blueprint Compatibility (`#10`)**: Fixed `buildAutomationBlueprint` so non-`mobile_app` notification services (`notify.notify` / `notify.persistent_notification`) omit mobile-only `data.image` fields that caused Home Assistant validation errors.

## [1.2.0] - 2026-10-11

### Added
- **Built-In LAN Printer Auto-Discovery Scanner (`#9`)**: Added an automatic `/24` local network scanner (`/api/bambu_lab/scan_network` & `/api/bambu_lab/discover_serial?scan=1`) and interactive **`📡 Auto-Discovered Bambu Printers on Network`** deck inside the **`➕ Add Printer`** modal:
  - Concurrently sweeps the local subnet on TCP Port `8883` TLS in ~1.2 seconds, validates the `BBL CA` X.509 peer certificate, extracts the 15-character Serial Number (`CN`), infers the hardware model from the serial prefix (`22E` → `P2S`, `039` → `A1`, `030` → `A1 Mini`, `01P` → `P1S`, `01S` → `P1P`, `00M` → `X1C`, `03W` → `X1E`, `094` → `H2D`), and merges with Home Assistant's device registry.
  - Renders clickable discovery cards with model studio render, IPv4 address, 15-character Serial Number, and status pills (`✨ NEW ON LAN`, `⚠️ NEW IP`, `✅ PAIRED • ONLINE`, `💤 PAIRED • OFFLINE`).
  - Clicking any discovered printer populates **Model, IPv4 Address, 15-Character Serial Number, and Display Name** in 1 click and focuses the **8-Char Access Code** field (and automatically pre-selects the first unconfigured printer found on the LAN).
- **1-Click DHCP IP Relocator in Edit Device Modal (`#9`)**: Added a **`📡 Find IP on LAN`** button next to the **Local IP Address (Host)** field in the **Edit Device** modal to automatically locate a printer's new IPv4 address on Port `8883` TLS by its 15-character Serial Number if DHCP reassigns its IP.

## [1.1.1] - 2026-10-11

### Added
- **Automatic 15-Character Serial Number Discovery (`#8`)**: Added live LAN TLS certificate & device registry serial number auto-population in both the **Add Printer** modal (with automatic IP-to-Serial lookup, `🔍 Auto-Detect` button, and optional serial entry) and the **Edit Device** modal (with a 1-click `📋 Copy` button). Also added automatic serial-prefix model inference (`22E` → `P2S`, `039` → `A1`, `030` → `A1 Mini`, `01P` → `P1S`, `01S` → `P1P`, `00M` → `X1C`, `03W` → `X1E`, `094` → `H2D`).
- **Multi-AMS Spool Deck Support (`#8`)**: Printers with multiple daisy-chained AMS units (e.g., dual `AMS 2 Pro` units `#1` and `#2` on `P2S`, `X1C`, or `H2` series, including area-prefixed entities) now render every attached AMS deck (`A1`–`A4`, `B1`–`B4`, etc.) on the printer card and in the **Cross-Fleet Filament Finder**.

### Fixed
- **P2S / H2 / X1 Live Camera RTSP Stream & "Enable LAN Only Liveview" Diagnostics (`#8`)**: Upgraded RTSP camera handling to support native Home Assistant `<ha-camera-stream>` WebRTC/HLS playback alongside MJPEG stream switching, added `pick_image` preview fallback when the camera entity is offline/disabled, added a 1-click **Reconnect Camera** trigger, and added an interactive **"Enable LAN Only Liveview on Printer"** touchscreen guide (`Settings ⚙️ → LAN Only → Toggle ON "LAN Only Liveview"`) when a P2S reports `rtsp_url: "disable"`.

## [1.1.0] - 2026-10-11

### Added
- **Embedded Studio Artwork for AMS Lite, AMS HT, AMS 2 Pro & AMS (`#7`)**: Added high-resolution transparent-background studio PNG renders for **`AMS Lite`** (`AMSLITE` — 4-spool open rotary feeder), **`AMS HT`** (`AMSHT` — 85°C High-Temperature active dryer & feeder), **`AMS 2 Pro`** (`AMS2PRO`), and **`AMS`** (`AMS`). Displayed alongside the **AMS & Filament System** header on printer cards, inside the **Edit Device** modal (with per-printer AMS unit & artwork selector), in a dedicated **`🎨 AMS Lite / AMS HT`** walkthrough tab, and in the 17-tile **Supported Hardware Lineup** gallery.
- **Complete 14-Model Artwork & R1 55W CO2 Laser Support (`#6`)**: Embedded high-resolution studio renders and full model selection/override support for **`P2S`**, **`A2L`**, **`H2C`**, **`H2D`**, **`H2D Pro`**, **`H2S`**, **`X1C`**, **`X2D`**, and Bambu Lab's new **`R1` (55W CO2 Laser Cutter & Engraver)** alongside **`A1`**, **`A1 Mini`**, **`P1S`**, **`P1P`**, and **`X1E`**.
- **Clickable Hardware Lineup Gallery & 6-Series Walkthrough Tabs (`#6`, `#7`)**: Added 6 hardware series tabs (`A1 / Mini / A2L`, `P1S / P1P / P2S`, `X1C / X1E / X2D`, `H2C / H2D / H2S`, `🔥 R1 CO2 Laser`, `🎨 AMS Lite / AMS HT`) and a clickable 17-tile **Supported Hardware Lineup** gallery in the 4-Step Setup Walkthrough.

### Fixed
- **Lovelace Dashboard Configuration Errors Resolved (`#6`)**: Registered `custom:bambu-printer-studio-card` alongside `custom:bambu-fleet-studio`, added legacy compatibility shims for `ha-bambulab-print_status-card`, `ha-bambulab-ams-card`, and `ha-bambulab-spool-card` so views never throw `Custom element doesn't exist` errors, added automatic model-fallback and "Ready to Pair" empty-state cards for single-printer tabs, and cleaned up redundant legacy card sections on the live `bambu-fleet` Lovelace dashboard.

## [1.0.0] - 2026-10-11

### Added
- **Zero-Config Automatic Printer Discovery (`#1`)**: Automatically discovers all Bambu Lab 3D printers & lasers registered in Home Assistant via `ha-bambulab`.
- **Model-Accurate Printer Studio Cards (`#1`)**: Embedded high-resolution printer graphics paired with a 3-mode interactive viewport switcher (`📹 Live Cam` with fullscreen lightbox, `🖼️ 3MF Cover`, and `🎛️ Quick Controls`).
- **Smart Conditional AMS Deck (`#1`)**: Automatically inspects the Home Assistant Device Registry for attached AMS units (`AMS`, `AMS Lite`, `AMS 2 Pro`, `AMS HT`). Printers with an AMS render a 4-slot color-coded spool deck with live hex colors, remain bars, temperature, humidity index, and active drying status; single-extruder printers without an AMS display only a compact Direct External Spool card.
- **In-Dashboard Add, Edit, Reload & Delete Printer Manager (`#1`)**: Native integration with Home Assistant's `config_entries/flow` and `config_entries/options/flow` APIs allowing direct LAN printer onboarding (Port `8883` TLS), IP/Access Code updates, device renaming, and Bambu Cloud wizard hand-off without leaving the dashboard.
- **Cross-Fleet Filament Finder Drawer (`#1`)**: Collapsible spool inventory drawer in the Command Bar aggregating all loaded AMS trays (`A1`–`A4`) and Direct External Spools across every printer with material filter pills (`All`, `PLA`, `PETG`, `ASA`, `TPU`), search input, and click-to-highlight printer navigation.
- **Conditional HMS Error & Print Pause Diagnostic Banner (`#1`)**: Zero-height when healthy; automatically renders a high-visibility amber/red alert banner when `hms_errors`, `print_error`, or filament runout occurs, with a 1-click **Bambu Wiki ↗** button.
- **Safety-Locked Smart Plug Power Toggle & Live Wattage (`#1`)**: Optional per-printer `switch.*` and `sensor.*_power` binding in the **Edit Printer** modal with live wattage (`W`) pill and automatic thermal safety lock (`🔒`) while printing or while `nozzleTemp > 60°C`.
- **1-Click Notification & Camera Snapshot Automation Builder (`#1`)**: Auto-discovers Home Assistant `notify.*` services and provides 1-click installation, YAML copy, and live test push for 3 blueprints (*Print Complete Push + Snapshot*, *HMS Error & Filament Runout Alert*, and *Auto-Off Chamber Light after 5m*).
- **Mobile & Home Assistant Companion App Optimization (`#1`)**: Added CSS `@container` (`inline-size`) queries and mobile breakpoints (`<= 680px` / `<= 420px`) with 2×2 mobile AMS spool decks, 4-column KPI bar, 2×2 touch command buttons, horizontal swipeable filter pills, 16px mobile inputs, and `dvh` bottom-sheet modals.
- **HACS Frontend Plugin Support & Dashboard Spotlight (`#1`)**: Full `hacs.json` manifest, automated `hacs/action` CI validation workflow (`.github/workflows/validate.yaml`), visual Lovelace Card Editor (`bambu-fleet-studio-editor`), expanded maker welcome note, and 5 high-resolution Dashboard Spotlight screenshots (`docs/screenshots/`).
