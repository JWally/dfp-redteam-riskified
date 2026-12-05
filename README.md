# Riskified Beacon (Web)

Riskified's browser sensor is a 61,808-byte `_0x`-obfuscated blob that ships a `{cart_token, shop, page_id, href, events}` payload to `c.riskified.com/v2/client_infos` — and its "obfuscation" is `b64(encodeURIComponent(JSON))` plus a static character shuffle. No key, no HMAC, no secret: the payload is fully recoverable from the wire value alone. The sharp part isn't the encoding, though — it's that the browser sensor is a genuine anti-detect stack (ServiceWorker probes, incognito detection, WebGL renderer extraction, `isTrusted` synthetic-event checks, PAN regex) while the decision that actually matters rides on the merchant's **server-to-server** order call.

---

## At a Glance

| | |
|---|---|
| **Read payload** | 🟢 Full payload format + obfuscation recovered from the shipped beacon |
| **Tamper payload** | 🟢 Any event / `cart_token` / `shop` field editable before send — no integrity |
| **Mint token** | 🟡 Payload is client-constructed (forgeable); live beacon POST not captured to prove server acceptance |
| **Verdict** | 🟡 Server-side; not reachable from the browser boundary |
| **Proof model** | Lightweight `/v1/ping` with a client-supplied order/context object; decisions ride on server-side merchant API calls |
| **Transport / crypto** | HTTPS JSON; no client-side crypto envelope observed |
| **Reviewed grade** | — (no numeric grade recorded) |
| **Scope** | Sensor-only; merchant order API decision path not exercised |
| **Atlas** | [dfp-redteam-index](https://github.com/JWally/dfp-redteam-index) · [Ecommerce Fraud & Risk dossier](https://github.com/JWally/dfp-redteam-index/blob/main/dossiers/03-ecommerce-fraud-and-risk.md) · [Integration & API shapes](https://github.com/JWally/dfp-redteam-index/blob/main/guides/INTEGRATION_AND_API_SHAPES.md) · [Quirks & novelties](https://github.com/JWally/dfp-redteam-index/blob/main/guides/QUIRKS_AND_NOVELTIES.md) · [Proof models & crypto](https://github.com/JWally/dfp-redteam-index/blob/main/guides/PROOF_MODELS_AND_CRYPTO.md) |

---

## How It Works & Integrates

The Beacon loads as a single script tag, parameterized by the merchant's shop domain:

```
<script src="https://beacon.riskified.com?shop=<merchant domain>"></script>
```

The `shop` query param identifies the Riskified account — the same identity carried by the `X-RISKIFIED-SHOP-DOMAIN` API header on the server side. Recommended coverage is homepage → product → cart → login → **checkout**. The sensor also parses URLs inside shadow DOM (`riskxErrorStageShadowUrlParse`), so shadow-hosted checkout widgets are in scope, not just the top-level page.

**Wire format.** The sensor builds a payload and ships it via XHR POST to `c.riskified.com/v2/client_infos` as `{"client_info": "<obfuscated>"}` (`Content-Type: application/json; charset=utf-8`). There's an image fallback to `img.riskified.com` and error pings to `c.riskified.com/e.gif`, plus a `downlink_error` / `onerror` channel for network failures.

**The payload** (recovered from the builder):

```js
// RISKX['buildClientInfo']() shape:
{
  cart_token: 'Cart-<...>',      // from RISKX.getCartId()
  shop:        '<merchant domain>',
  page_id:     <ts>,
  href:        shorten(trimHash(location.href)),
  events:      [ {type, t, x, y, k, sel, is_trusted, is_pan, clipboardData, ...} ]
}
```

The `eventsQueue` flushes every **3 seconds** (`setInterval(_, 0xbb8)`) and on page events — focus, blur, keydown, mousemove, pan, mouseup, form submit, paste. A second, coarser throttle (`MIN_ACTIVATIONS_INTERVAL_MINUTES`) rate-limits the sensor's own activation.

**Server API shape.** The browser sensor establishes presence and a `riskified_session_id`, and that's about it for the *decision*. The authoritative fraud verdict is made on the **order data the merchant sends server-to-server** (`/api/v1/merchant/orders`). The rich signals — email, address, card BIN, order history — live on the merchant-supplied order object, *not* on anything the browser collects. The browser cannot forge the inputs that matter because they come from the merchant's backend. But the browser *is* doing real anti-detect work (see below) — it's just not the layer that decides.

---

## How We Took It Apart

The chokepoint was the shipped sensor itself. We captured the real Beacon from a live deployment (`boohooman.com`'s public beacon — the only asset touched) and fully deobfuscated its `_0x` string table: **3,329 decoded strings**. From there the shipping and obfuscation mechanism fell out directly.

The "obfuscation" is a reversible encoding, not encryption:

```js
// RISKX_SHUFFLE["string"](payload):
//   step 1: encodeURIComponent( JSON.stringify(payload) )
//   step 2: b64Encode(step1)      // standard base64
//   step 3: RISKX_SHUFFLE.obfuscate(step2)   // static char-permutation shuffle
```

No key, no secret, no HMAC. The shuffle is a static permutation, so a deobfuscator recovers the plaintext from the wire value alone. `scripts/rsk-resolve.mjs` is that deobfuscator — it recovers all 3,329 strings from the live sensor.

**What broke:** the payload encoding, completely. **What stayed opaque:** the decision. We did *not* capture a live beacon POST to `c.riskified.com` — the beacon wants a full merchant page context with real interactions to fire its event flush, and our synthetic harness booted the beacon but its event queue never populated. The payload shape and obfuscation are recovered directly from the shipped code, which is unambiguous. The verdict layer is server-side and out of browser reach.

**What the second pass added:** the collection surface. The first pass called the sensor "thin by design" — that was wrong. The resolved bundle contains `setServiceWorkerUndefined()`, `setIsBrave()`, `setSafariIsIncognito()` + `RISKX['incognitoData']`, a StorageManager quota probe (`estimate` / `quota` / `queryUsageAndQuota`), `getBattery` / `charging`, `WEBGL_debug_renderer_info`, `ontouchstart` / `maxTouchPoints`, `input:-webkit-autofill`, clipboard reads, and a `Cannot enable debug` anti-debug guard. The event builder stamps `is_trusted` (`event.isTrusted`) and `is_pan` (regex `/^[\-0-9]{13,23}$/` on input values). The error taxonomy is staged: `static_shop_missing`, `static_url_parse`, `beacon_url_invalid`, `shadow_url_parse`, `client_info_send`, `boot_failed`. There's a `merchantBlacklisted` kill-switch keyed on merchant identity. The obfuscation finding held; the "thin sensor" framing did not.

---

## Signals, Tells & Live Behavior

- **Session correlation ID** — generated client-side and echoed in the merchant order API call. It's a join key, not a proof; a script can spoof it.
- **Anti-detect fingerprint stack** — ServiceWorker presence (`navigator.serviceWorker === undefined` is a headless tell), Brave detection (`navigator.brave`), Safari incognito, Chrome storage-quota incognito (`navigator.storage.estimate()`), Battery API (`getBattery` / `charging`), WebGL unmasked renderer (`WEBGL_debug_renderer_info`), touch capability (`ontouchstart` / `maxTouchPoints`), autofill CSS probe (`input:-webkit-autofill`).
- **Behavioral event stream** — mouse/key/focus/blur/form/paste events, batched on a 3-second flush. Every event carries `is_trusted` (synthetic-event detector — script-dispatched events flag `false`) and `is_pan` (regex-tests input values against `/^[\-0-9]{13,23}$/` to flag card-number-shaped input). Paste events read `clipboardData`.
- **Staged error telemetry** — `riskxErrorStage*` constants (`static_shop_missing`, `static_url_parse`, `beacon_url_invalid`, `shadow_url_parse`, `client_info_send`, `boot_failed`) plus `downlink_error` / `onerror`. The `shadow_url_parse` stage proves the sensor parses URLs inside shadow DOM.
- **Server-pushed kill-switch** — `merchantBlacklisted` lets Riskified self-disable the sensor per merchant.
- **The real decision signal set is server-side** — email, address, card BIN, order history, all supplied by the merchant backend, none of it collected by the browser sensor.

The browser side is doing real anti-automation work — `isTrusted`, `is_pan`, ServiceWorker presence, incognito detection, WebGL renderer — but the *verdict* still rides on order behavior, not device signals. That's a deliberate split, not an oversight.

---

## Quirks & Novelties

- **The "obfuscation" is a static permutation.** Same design class as SEON's custom cipher: it hides the payload from casual inspection, not from a determined RE. A deobfuscator recovers plaintext from the wire alone.
- **3,329 strings in the `_0x` table** — a big table, and now we know why: the sensor is doing far more than presence-pinging.
- **`is_trusted` on every event** — a synthetic-event detector hiding in plain sight. Script-dispatched events flag `false`; a real user's events flag `true`. Cheap, effective, and easy to miss.
- **`is_pan` — a PCI-adjacent card-capture detector.** The sensor regex-tests input values against `/^[\-0-9]{13,23}$/` and flags card-number-shaped input. That's a card-capture signal, not just a behavioral event.
- **`Cannot enable debug`** — an explicit anti-debug guard string, paired with the `riskxErrorStageBootFailed` catch block. The sensor actively resists instrumentation.
- **`merchantBlacklisted` + `MIN_ACTIVATIONS_INTERVAL_MINUTES`** — a server-pushed kill-switch and a coarser activation throttle on top of the 3-second flush.
- **`shadow_url_parse` error stage** — the sensor parses URLs inside shadow DOM, so shadow-hosted checkout widgets are in scope. "Single script tag" undersells the reach.
- **Triple transport** — XHR POST to `/v2/client_infos`, image fallback to `img.riskified.com`, error pings to `c.riskified.com/e.gif`, plus `downlink_error` / `onerror`. Belt, suspenders, and a beacon for the beacon.
- **`shop` as account identity** — the same domain string keys both the browser sensor (`?shop=`) and the server API (`X-RISKIFIED-SHOP-DOMAIN`).
- **The most defensible split in the corpus:** authoritative decision on the server-to-server channel, browser sensor as a rich anti-detect join key.

---

## Strengths, Weaknesses & Builder Takeaway

**Copy:**
- Put the authoritative decision on the **server-to-server** channel and treat the browser sensor as a join key only. This is the most defensible split for high-value transactions.
- Stamp `isTrusted` on every event — it's a one-line synthetic-event detector that catches script-dispatched input for free.
- Probe the cheap anti-detect tells: ServiceWorker presence, `navigator.brave`, storage-quota incognito, WebGL unmasked renderer, autofill CSS. None of them require a heavy fingerprint library.
- Stage your error taxonomy (`static_shop_missing`, `shadow_url_parse`, `boot_failed`, …) — it turns silent failures into diagnosable telemetry.

**Avoid:**
- Assuming the correlation ID proves anything on its own — it must be bound to the merchant order record.
- Calling a static base64 + permutation "obfuscation" and expecting it to hold up against RE. It round-trips from the wire value alone.
- Calling the sensor "thin" — it isn't. The browser side runs a real anti-detect stack; the split is about *where the decision lives*, not about how little the sensor collects.
- Shipping a `Cannot enable debug` guard and expecting it to stop a determined RE — it's a speed bump, not a wall.

---

## Demo, Artifacts & Files

`scripts/rsk-obf-demo.mjs` rebuilds a realistic payload per the recovered builder and proves the obfuscation round-trips exactly:

```bash
node scripts/rsk-obf-demo.mjs
```

### Recorded run — obfuscation is reversible (2026-11-01)

```
payload JSON length: 405
obfuscated (b64 of URI-encoded JSON):
JTdCJTIyY2FydF90b2tlbiUyMiUzQSUyMkNhcnQtQ0tjMm5nblBhYWp6NXlPYjg0bDA5T2thViUyMiUyQyUyMnNob3AlMjIlM0ElMjJ3d3cuYm9vaG9vbWFuLmNvbSUyMiUyQyUyMnBhZ2VfaWQlMjIlM0ExNzkz ...

round-trip OK: true

=== readable payload (what Riskified receives after deobfuscation) ===
{
 "cart_token": "Cart-CKc2ngnPaajz5yOb84l09OkaV",
 "shop": "www.boohooman.com",
 "page_id": 1793562000000,
 "href": "https://www.boohooman.com/basket",
 "events": [ { "type": "mousemove", ... }, { "type": "keydown", ... },
             { "type": "focus", ... }, { "type": "blur", ... }, { "type": "submit", ... } ]
}

VERDICT: payload_obfuscate = b64(encodeURIComponent(JSON)) + static char shuffle.
No key, no HMAC — reversible from the wire value alone (same class as SEON).
```

**Proof:** the shipped beacon code contains no key material — only a base64 + permutation — so the payload it sends is readable and tamperable at the client boundary. `scripts/rsk-resolve.mjs` is the deobfuscator (recovers all 3,329 strings from the live sensor).

### Demo video — the obfuscation is reversible

**Watch the capture** (terminal capture of `scripts/rsk-obf-demo.mjs` — builds the payload, obfuscates it (`b64 + shuffle`), and shows `round-trip OK: true` with the full readable JSON):

<img src="assets/videos/full-payload-demo.gif" width="720" alt="Riskified obfuscation demo" />

<video controls preload="metadata" width="720"><source src="assets/videos/full-payload-demo.mp4" type="video/mp4"></video>

Reproduce it yourself:

```bash
node scripts/rsk-obf-demo.mjs
```

Full detail: [RISKIFIED_ASSESSMENT_2026_11_01.md](RISKIFIED_ASSESSMENT_2026_11_01.md)
[Download the mp4](https://raw.githubusercontent.com/JWally/dfp-redteam-riskified/main/assets/videos/full-payload-demo.mp4)

### Files

- `scripts/rsk-obf-demo.mjs` — payload builder + obfuscation round-trip proof
- `scripts/rsk-resolve.mjs`, `rsk-deobf3.mjs` — the deobfuscator (3,329 strings)
- `artifacts/beacon.riskified.com-beacon.js` — the real captured sensor
- `artifacts/beacon-resolved.js` — fully deobfuscated copy
- writeup: `RISKIFIED_ASSESSMENT_2026_11_01.md`

### Writeups in this repo

- [`RISKIFIED_ASSESSMENT_2026_11_01.md`](RISKIFIED_ASSESSMENT_2026_11_01.md) — full client assessment: ship path, payload, obfuscation recovery, anti-detect stack, honest boundary notes.

---

## Boundary / Caveats

Captured the real beacon and recovered the full mechanism **statically**. We did **not** capture a live beacon POST to `c.riskified.com` — the beacon requires a full merchant page context with real interactions to fire its event flush, and our synthetic harness booted the beacon but its event queue never populated. The payload shape, obfuscation, and anti-detect stack are recovered directly from the shipped code, which is unambiguous. No account, no auth, no telemetry forwarded; `boohooman.com`'s public beacon is the only asset touched. The merchant order API decision path was not exercised.

> *"Riskified's Beacon for Web is a client-sent behavioral sensor: it collects `{cart_token, shop, page_id, href, events}` and ships it to `c.riskified.com/v2/client_infos`. The 'obfuscation' is `b64(encodeURIComponent(JSON)) + a static char shuffle` — no key, no HMAC, reversible from the wire alone. The payload is readable and tamperable at the client boundary (same class as SEON). The sensor itself is not thin: it runs ServiceWorker presence, Brave detection, Safari/Chrome incognito probes, Battery API, WebGL unmasked renderer, touch capability, autofill CSS, clipboard reads, `isTrusted` synthetic-event checks, and a PAN regex — plus a `Cannot enable debug` guard and a `merchantBlacklisted` kill-switch. The fraud verdict is still server-side."*
