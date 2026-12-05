# Deep Static Bundle Teardown (2026-12-05)

> Companion static-RE pass over the local production JS/WASM bundles captured in this repository. Back to [README.md](README.md) · [Field Atlas](https://github.com/JWally/dfp-redteam-index/blob/main/guides/DEEP_BUNDLE_TEARDOWNS.md).

# 05_riskified — Deep Static RE Teardown

## 1. Headline Discovery

The unpacked `beacon.riskified.com-beacon.js` (122,390 bytes, plus a resolved sibling) is a full client-side risk collector — not a thin pixel. It ships a `RISKX` global namespace, a `RISKX_SHUFFLE` payload obfuscator, a `R_BOOMR` session layer, and a `v1.8.5` build tag. The interesting part isn't the telemetry volume; it's the **field-level trust scoring** baked into every keystroke/paste event (`is_trusted`, `is_pan`, `is_email`) and a dedicated **incognito/headless detection block** (`safariIncognitoTest`, `queryChromeQuota`, `setIsBrave`, `setServiceWorkerUndefined`).

## 2. Exact Unpacked Mechanics

**Event field capture (per input/paste event):**
- `field_name`, `field_type` (typeof-or-`JSON.stringify`), `is_trusted` ← `event.isTrusted`
- `is_pan` ← regex `/^[\-0-9]{13,23}$/` against `event.target.getData(...)` — PAN-shaped detection on the field value
- `is_email` ← email regex against `event.clipboardData.getData(...)`
- `timestamp: +new Date()`, `last_blur_timestamp`, `last_focus_timestamp` (from `_0x23e4da` focus tracker)

**Environment probes (all under `RISKX`):**
- `getBattery` → `RISKX.batteryData` (wrapped in try/catch, error sentinel `{'error':"?"}`)
- WebGL: `getExtension('WEBGL_debug_renderer_info')` → `UNMASKED_VENDOR`/`UNMASKED_RENDERER` via `getParameter`
- Navigator: `maxTouchPoints` / `msMaxTouchPoints`, `devicePixelRatio`, `nav_lang`, `ontouchstart`
- Heap: `totalJSHeapSize`, `jsHeapSizeLimit`
- Autofill: `input:-webkit-autofill` selector probe
- `getTimezoneOffset()` → UTC offset; `getTimeLocale`, `date_diff_in_days`

**Incognito / headless block (`RISKX.incognitoData`):**
- `safariIncognitoTest` — writes `String(Math.random())` to storage, reads back
- `queryChromeQuota` / `queryWebkitQuota` → `chrome_quota` (0 default)
- `setServiceWorkerUndefined` → `service_worker_undefined = (navigator.serviceWorker === undefined)`
- `setIsBrave` → `is_brave = (navigator.brave !== undefined)`
- Defaults: `{safari:false, chrome_quota:0, service_worker_undefined:false, is_brave:false, error:undefined}`

**Payload codec (`RISKX_SHUFFLE`):**
- `encodeURIComponent(JSON.stringify(payload))` → `(RISKX_SHUFFLE.shouldBtoa() ? btoa : b64Encode)` → `RISKX_SHUFFLE.shuffle(...)`
- Error stage tag: `riskxErrorStagePayloadObfuscate`; boot failure: `riskxErrorStageBootFailed`

**URL hygiene:**
- `trimHash()` strips `[&?]?hash=[^&\n\t\r]*` (gated on `getRiskxConfig().trim_hash`)
- `shorten()` + `RISKX.getHref()` / `RISKX.current_page`; `shadow_url_parse`, `static_url_parse`

**Config / control strings:** `RISKIFIED_BEACON_DEBUG`, `disableRiskxDebug`, `MERCHANT_BLACKLIST_REGEX`, `merchantBlacklisted`, `MIN_ACTIVATIONS_INTERVAL_MINUTES`, `LAST_ACTIVATION_COOKIE_NAME`, `riskified_cookie`, `client_info_sent`, `eventsQueue`, `latency_runs`, `spa_go`, `pm_url`, `getCartId`, `generatePageId`, `page_id`, `senderHandle`, `R_BOOMR.getSessionId()`.

## 3. Killer Quirks & Novelties

- **`is_pan` on the wire.** They don't just flag "sensitive field" — they run a 13–23 digit regex against the actual field value and ship a boolean. That's a PCI-adjacent signal computed client-side and beaconed. Whether the raw PAN leaves the box is a separate question, but the *shape* does.
- **`isTrusted` as a first-class feature.** Every event carries `event.isTrusted` — synthetic-event detection is baked into the schema, not bolted on. Cheap, effective, and worth copying.
- **Three-way incognito triangulation.** Safari gets a storage round-trip; Chrome gets a quota probe; everyone gets `serviceWorker === undefined` and `navigator.brave !== undefined`. Layered, browser-specific, and each result is a named boolean in `incognitoData`.
- **`btoa` vs `b64Encode` shuffle.** `RISKX_SHUFFLE.shouldBtoa()` randomly picks the native or a custom base64 encoder, then shuffles the output. Trivial to defeat, but it breaks naive `atob`-and-`JSON.parse` scrapers — a nice low-cost anti-static-analysis trick.
- **`trimHash` gated on remote config.** Hash stripping only happens if `getRiskxConfig().trim_hash` is truthy — meaning the server can toggle whether fragment identifiers leak into `getHref()`. That's a privacy knob shipped as a feature flag.
- **`merchantBlacklisted` + `MERCHANT_BLACKLIST_REGEX`.** The beacon self-censors per-merchant via regex — a kill-switch embedded in the client, not just server-side.

## 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- `isTrusted` on every event — one line, high signal.
- Layered incognito detection (storage round-trip + quota + `serviceWorker` + `navigator.brave`) as named booleans, not a single opaque score.
- `trimHash` as a config-gated privacy control — let the server decide what leaks.
- Error-stage tagging (`riskxErrorStageBootFailed`, `riskxErrorStagePayloadObfuscate`) so client failures are diagnosable without stack traces.

**Avoid:**
- Computing `is_pan` client-side against raw field values. Even as a boolean, it invites scope creep and PCI questions. Detect the *field*, not the *value*.
- `btoa`/`b64Encode` shuffle as "obfuscation" — it's theater against anyone with a debugger. Fine as a scraper speed-bump, useless as security.
- Shipping `MERCHANT_BLACKLIST_REGEX` in the client — the blacklist is now public. Move it server-side.
- `navigator.brave` as a Brave signal — trivially spoofable and increasingly unreliable; treat as one vote, not a verdict.
