# Password in the Pocket — Interactive Presentation

An independent, fully offline presentation website with an enlarged simulation of the real
LilyGO T-Display-S3 interface (320×170 TFT, two buttons). It is a **simulation**: it never
connects to the ESP32, never modifies firmware or device data, and uses demonstration-only data.
The firmware ZIP was only read, never modified.

## Launch

**Easiest:** double-click `index.html` (Chrome, Edge or Firefox). No server, no internet, no install.

Optional local server (same result):

```
cd PasswordInThePocket-Presentation
python3 -m http.server 8080      # then open http://localhost:8080
```

**Presenting:** click **⛶ Present** (or press **F**) for a full-screen simulator sized for a projector.
Press **Esc** to leave. Put your names on the title slide via `assets/js/presentation-config.js`.

## Controls

| Action | Mouse / touch | Keyboard |
|---|---|---|
| BTN1 short | click | `1`, `←`, `A` |
| BTN1 long | hold ≥ 0.65 s (ring fills) or **Long press** link | hold the key, or `Shift`+key |
| BTN2 short | click | `2`, `→`, `D` |
| BTN2 long | hold ≥ 0.65 s or **Long press** link | hold the key, or `Shift`+key |
| Full screen | ⛶ buttons | `F` |
| Stop a demo | any button | `Esc` |

Keyboard control is active while the simulator is on screen. The *Lab conditions* panel sets
things a browser cannot measure (RTC state, battery, Wi-Fi clients, vault state, flash/heap numbers).
The *Reboot* button simulates a power cycle (Wi-Fi OFF; brightness and rotation return to defaults,
as in the firmware).

## What is reproduced from the source

| Firmware | Simulator |
|---|---|
| `Ui.cpp` `render*()` — layouts, labels, colours, markers, footers | `assets/js/firmware.js` (line-by-line port) |
| `Ui::handleButton()`, `tick()` (1 s refresh, 450 ms on Authenticator, 1.8 s splash) | same |
| `Buttons.cpp` — 35 ms debounce, 650 ms long press, short fires on release | same, driven by virtual GPIO0 / GPIO14 levels |
| `Totp.cpp`, `Validate.cpp`, RFC 6238 self-test | `assets/js/totp.js` (pure-JS SHA-1/HMAC; checked against Node crypto) |
| `PasswordGen.cpp`, `Rng.cpp`, `WifiAp.cpp` key generator | `assets/js/totp.js` |
| `RtcClock`, `Battery` (discharge curve), `WifiAp`, vault health text | `assets/js/firmware.js` |
| TFT_eSPI drawing + fonts 1, 2, 4 | `assets/js/tft.js`, `assets/js/fonts-data.js` (from the library) |

Colours use the RGB565 constants in `Ui.cpp` (the hex values in its comments are approximate).

### Simulated / approximated (not real hardware)
RTC chip state, battery voltage, Wi-Fi clients, flash usage and free heap come from the Lab panel
(defaults are placeholders; enter your device's real readings to match it). Randomness comes from the
browser, not the ESP32 TRNG. Backlight is a CSS brightness filter. There is no radio, web server or flash.

### Findings from reading the source
* The splash title (font 4) is 328 px wide on a 320 px screen, so its edges are clipped; the simulator shows that.
* No PIN, auto-lock, screen timeout, HTTPS or portal login exists; brightness/rotation are not persisted; TOTP is SHA-1 only.
* The TFT UI is read-only for accounts: add/edit/delete and RTC setting happen in the embedded web portal.

## Deploying
See **DEPLOY.md** (GitHub + Netlify). Build command `npm run build`, publish directory `dist`.

## Tests

```
node tests/run-tests.js          # 231 headless checks: timing, every screen × every button, features, RFC 6238
npm install --no-save jsdom && node tests/page-test.js   # loads index.html, drives UI, runs all 7 demos (~3 min)
```

## Files

```
index.html / 404.html         presentation (10 sections) and error page
netlify.toml · package.json   Netlify build + headers (see DEPLOY.md)
scripts/                      build.js (validate + package), serve.js (local preview), verify-dist.js
assets/css/style.css          styling
assets/js/app.js              page logic (buttons, keyboard, demos, lab panel)
assets/js/firmware.js         Ui / Buttons / RTC / battery / Wi-Fi port
assets/js/totp.js             TOTP, validation, RNG, generators
assets/js/tft.js              TFT_eSPI drawing model
assets/js/fonts-data.js       bitmap fonts from TFT_eSPI
assets/js/presentation-config.js   your names
tests/                        headless + page tests
```
