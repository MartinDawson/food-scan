# food-scan: plan

Revised after an independent critique (see "What the critique changed" at the
end).

## Goal

Capture what was eaten with the least effort: open the app (ideally from a
long press of a phone button), point at a barcode, hear a beep, done. The app
only captures. Each scan becomes one small JSON file in a private GitHub repo;
analysis happens later, elsewhere.

Target phone: Android (Xiaomi HyperOS), Chrome. No server, no login system, no
build step for the app code.

## Architecture

A static site in `app/`, served by GitHub Pages at
`https://martindawson.github.io/food-scan/`. Plain ES modules, no framework,
no bundler. One vendored library, committed under `app/vendor/`: the
`barcode-detector` ponyfill (MIT) with `zxing_reader.wasm` from `zxing-wasm`
(MIT), pointed at the local wasm file (never a CDN). All paths are relative so
the app works under `/food-scan/`.

```
app/
  index.html  manifest.webmanifest  sw.js  css/app.css  icons/
  js/
    records.js    pure: ids, timestamps, file paths, the JSON record
    barcode.js    pure: formats, check digits, GTIN normalising
    dedupe.js     pure: "same code within 5 s" and "seen twice" rules
    store.js      IndexedDB: scans queue, product cache, usuals, settings
    github.js     GitHub REST contents API client (fetch injected)
    off.js        Open Food Facts name lookup (fetch injected, time-limited)
    sync.js       the upload queue runner and its retry timer (page only)
    capture.js    the one way a scan gets created, edited or removed
    detector.js   BarcodeDetector, with the vendored decoder as a safety net
    scanner.js    camera stream + detection loop + frame grab + camera choice
    photo.js      shrink a frame to a JPEG under 300 KB
    feedback.js   beep, vibrate, full-screen flash
    main.js       screens and wiring (scan, recent, settings)
  vendor/         barcode-detector ponyfill + zxing_reader.wasm (committed)
tests/unit/       node --test
tests/e2e/        Playwright, headless Chromium with a fake camera
tests/live/       real GitHub write + delete, and the deployed-site smoke test
scripts/          make the fake camera video and icons, refresh vendor files
docs/             this plan, SETUP.md (token, install, Button Mapper)
```

### Flow of one scan

1. Camera frame -> detector -> a retail code with a valid check digit, seen in
   two detections within 1 s (stops rare misreads; costs about 100 ms).
2. Dedupe: if the same code was last seen under 5 s ago (sliding window, so
   holding the camera on a barcode never saves twice) it is a repeat: a
   different, quieter sound and an amber "Already saved" toast with a "+1"
   button for a deliberate second one. Never silent.
3. Otherwise `capture` writes the scan to IndexedDB with
   `durability: "strict"` and waits for the transaction to complete. Only
   then: beep, vibrate, full-screen green flash, toast with the product name
   (from the local cache if known) and Pin / Note / Undo / +1 buttons.
   - If IndexedDB fails, the scan (without photo) is written to a
     `localStorage` journal instead and replayed into IndexedDB on the next
     start; the toast says "Saved (backup)". If both fail: error sound and a
     red message that stays, so a failed save is never mistaken for a good one.
4. Sync is kicked (not awaited by the UI) and uploads at once. In parallel, if
   the product is not in the local cache, a name lookup runs; when it answers
   it updates the cache and the screen only. A name is written into the file
   only when it was already cached at scan time, so the upload never waits and
   the file never needs a second commit. The enrichment script fills names
   later for every barcode anyway.

Usuals and photo mode go through the same `capture` with `source` set to
`usual` or `photo`.

### The file

Path: `<folder>/YYYY/MM/<id>.json`, default folder `food/scans`. `<id>` is the
local time plus 4 random characters: `2026-12-11T17-05-09-k3f9` (no colons, so
it is a safe file name everywhere). Year and month come from local time. A
photo, when there is one, is `<id>.jpg` in the same folder.

```json
{
  "v": 1,
  "id": "2026-12-11T17-05-09-k3f9",
  "time_local": "2026-12-11T17:05:09+00:00",
  "time_utc": "2026-12-11T17:05:09Z",
  "tz": "Europe/London",
  "source": "camera",
  "barcode": "5449000000996",
  "symbology": "ean_13",
  "gtin": "5449000000996",
  "product_name": "Coca-Cola Original Taste",
  "brand": "Coca-Cola",
  "pack_size": "330 ml",
  "note": "half only",
  "photo": "2026-12-11T17-05-09-k3f9.jpg",
  "app": "food-scan 1a2b3c4"
}
```

- Always present: `v`, `id`, `time_local`, `time_utc`, `tz`, `source`
  (`camera`, `usual`, `photo`), `app`.
- `barcode` (exactly as read), `symbology` and `gtin` are present unless it is
  a photo-only entry. `gtin` is the normalised code used for lookups and for
  matching the same product across decoders: EAN-13 as is, UPC-A with a
  leading 0 (13 digits), UPC-E expanded to UPC-A then the same, EAN-8 as is.
- `product_name`, `brand`, `pack_size` (the pack's size, not the amount
  eaten), `note`, `photo` appear only when set.
- Two-space JSON, trailing newline. One file per scan, so uploads never
  conflict. The app is the only writer of these files.
- Order by `time_utc`: file names sort by local time, which repeats for an
  hour when the clocks go back and jumps when travelling.
- Commit messages: `food scan <id>`, `food scan <id> photo`,
  `food scan <id> note`, `food scan <id> removed`.

### Storage on the phone (IndexedDB `food-scan`, version 1)

- `scans` (key `id`): `{ id, record, photo: { bytes: ArrayBuffer, type } |
  null, state, rev, uploadStarted, remote: { jsonSha, photoSha }, attempts,
  lastError, createdAt }`. `state` is `pending` (not on GitHub yet, or edited
  since), `synced`, or `deleting` (a tombstone: the user removed it).
- `products` (key `gtin`): `{ gtin, found, name, brand, packSize, fetchedAt }`.
  "Not found" is retried after 7 days; failures are not cached.
- `usuals` (key `gtin`): `{ gtin, barcode, symbology, name, order }`.
- `settings` (single row): `{ token, repo, folder, tokenExpires, cameraId }`.

Rules that keep it safe:

- Every change to a scan row is a read-check-write inside one IndexedDB
  transaction (`store.updateScan(id, fn)`), and bumps `rev` when the user
  changed something.
- Only the sync runner removes scan rows. Undo/delete only sets `deleting`.
- `uploadStarted` is saved before the first PUT, so a row that never left the
  phone can be dropped without an API call and a row that might be on GitHub
  is always checked there.
- Synced rows are kept (latest 300) for the Recent list; the photo bytes are
  dropped once uploaded. Pending and deleting rows are never pruned.
- `navigator.storage.persist()` is requested. The database closes itself on
  `versionchange`.

### Upload rules (sync.js + github.js)

- `PUT /repos/{owner}/{repo}/contents/{path}` with base64 content, to the
  default branch. Strictly one request at a time (the contents API can return
  409 when two commits race), under a Web Lock (`ifAvailable`) so two open
  copies of the app never run together. Every request has a 20 s abort. The
  JSON PUT uses `keepalive: true` so it can finish if the app is closed right
  after the beep.
- Safe to repeat (`ensureFile`): PUT with the sha we know (none for a new
  file). On 409 or 422, GET the file's sha and compare it with the git blob
  sha of our bytes (SHA-1 computed locally). Same -> already uploaded, done.
  Different -> PUT once more with the fetched sha. Missing (GET 404) or still
  failing -> an item error, not a settings error.
- Order per item: photo first (if any, and not yet uploaded), then the JSON,
  then mark `synced` only if `rev` is unchanged (else keep `pending` with the
  new sha and go round again).
- Deleting (`ensureDeleted`): never started uploading -> drop the row. Else
  for the JSON and the photo: get the sha if unknown (404 -> already gone),
  DELETE, treat 404 as done. Then drop the row.
- Error kinds from `github.js`: `auth` (401), `rate` (429, or 403 with
  `x-ratelimit-remaining: 0` or a `retry-after` header), `forbidden` (other
  403), `not_found` (404), `conflict` (409), `unprocessable` (422), `server`
  (5xx), `network` (fetch failed or timed out).
- What sync does with them: `auth`, `forbidden`, and `not_found` on a PUT
  (the token cannot see the repo) stop the run with a "fix in Settings"
  status; scans keep queueing. `rate`, `server` and `network` stop the run
  and retry with backoff (5 s, 15 s, 60 s, then every 5 min) while the app is
  open, plus on `online` and on returning to the app. Anything else is
  recorded on the item (`lastError`, `attempts`) and the queue moves on to
  the next item. Nothing is ever dropped automatically.
- The indicator: "All saved" (green), "N waiting" (amber), "Not set up" or
  "Token problem" (red, tap to open Settings). Each row in Recent shows its
  own state.
- No background upload from the service worker (cut to keep the app small and
  free of page/worker races). Anything still waiting uploads the next time
  the app opens.

### Camera and decoding

- `getUserMedia` with the remembered `cameraId` if set, else
  `facingMode: "environment"`, 1280x720. A "switch camera" button cycles the
  back cameras and remembers the choice (some phones pick a wide or macro lens
  by default).
- Detection about 10 times a second. Formats: EAN-13, EAN-8, UPC-A, UPC-E
  (retail food codes only, so posters and tickets never save by accident).
- Native `BarcodeDetector` when it exists and lists those formats. Safety net:
  Chrome's native detector can return nothing while its module downloads, so
  if the native detector has produced no result 3 s after the camera started,
  the vendored decoder also checks a frame every 400 ms. If native is missing
  or throws, the vendored decoder does all the work. The wasm loads on demand
  and is precached for offline use.
- The camera stops when the app is hidden and after 90 s without a scan ("Tap
  to scan"); a screen wake lock is held while it runs.
- Photo mode: grab the current frame, scale to at most 1600 px on the long
  edge, JPEG quality stepping down (then size stepping down) until under
  300 KB.

### Product names

`https://world.openfoodfacts.org/api/v3/product/<gtin>?fields=product_name,brands,quantity`
with a 4 s limit, at most once per code per session (their limit is 15
product reads a minute). 404 means not found. Never awaited by the save path.
Product text is only ever put on the page with `textContent`.

### Usuals

After a scan, "Pin" adds the product to usuals. Usuals show as big buttons
under the camera; one tap saves a scan (`source: "usual"`) with the same beep.
A second tap on the same usual within 1 s is ignored (double-tap guard).
Unpin from the Recent screen.

### Settings and the token

Fields: token (password field), token expiry date (filled in as today + 366
days when a token is pasted, editable; the app warns from 14 days before),
repo (`MartinDawson/personal-context`), folder (`food/scans`). "Test" does a
real write and delete of a small marker file in the folder and reports the
result in plain words, because only a real write proves the token's rights.
In-app steps for making the token, with a link that pre-fills GitHub's form:
fine-grained, only the one repository, Contents: Read and write, nothing else.

The token lives only in the phone's IndexedDB. It is sent only in the
`Authorization` header to `api.github.com`. It is never put in a URL, a log,
an error message or the page text (the field shows dots; a saved token is
shown as "saved", not echoed). No `innerHTML` or similar anywhere in the app
(a unit test greps for it). A Content-Security-Policy meta tag:
`default-src 'none'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self';
img-src 'self' blob: data:; media-src 'self' blob:; connect-src 'self'
https://api.github.com https://world.openfoodfacts.org; manifest-src 'self';
worker-src 'self'; base-uri 'none'; form-action 'none'`. No analytics, no
third-party scripts. Referrer policy `no-referrer`.

### PWA

- `manifest.webmanifest`: `id` and `start_url` `./`, `scope` `./`,
  `display: standalone`, portrait, 192 and 512 icons plus a maskable 512.
- `sw.js` (classic, no imports): precaches the app shell and vendor files
  under a versioned cache name, fetching each with `cache: "reload"` (Pages
  serves `max-age=600`); cache-first for same-origin GETs; never touches
  other origins. The deploy step stamps the commit SHA into `sw.js` and
  `version.json`, so every deploy installs fresh files; `skipWaiting` +
  `clients.claim`, so the next launch runs the new version. Registered with
  `updateViaCache: "none"`.
- Launch from a hardware button: the installed app is a normal Android app
  (WebAPK), so Button Mapper can start it. Steps in `docs/SETUP.md`.

### Hosting and deploy

Public repo `MartinDawson/food-scan`. GitHub Actions (actions pinned by commit
SHA): `ci.yml` runs unit and end-to-end tests on every PR and on main;
`pages.yml` deploys `app/` to GitHub Pages on every push to main (after
stamping the version). The public repo holds app code and docs only.

## Module contracts

All modules are ES modules that also load in Node (no DOM access at import
time). Browser globals are injected with defaults so unit tests can fake them.

```js
// barcode.js
export const FORMATS = ['ean_13', 'ean_8', 'upc_a', 'upc_e'];
export function isValidRetailCode(value, format) // digits, length, check digit
export function toGtin(value, format)            // normalised string, or null

// records.js
export const SCHEMA_VERSION = 1;
export function randomSuffix()                    // 4 chars of [a-z0-9]
export function scanId(date, suffix)              // local time, see above
export function timeLocal(date)                   // 2026-12-11T17:05:09+00:00
export function timeUtc(date)                     // 2026-12-11T17:05:09Z
export function buildRecord({ date, suffix, source, barcode, symbology,
                              product, note, hasPhoto, tz, appVersion })
                              // product: { name, brand, packSize } | null
export function jsonPath(folder, id)              // food/scans/2026/12/<id>.json
export function photoPath(folder, id)
export function serialize(record)                 // 2-space JSON + "\n"

// dedupe.js
export function createDedupe({ windowMs = 5000, now = Date.now })
  // -> { check(key) -> 'accept' | 'repeat' }   every call refreshes last-seen
export function createConfirm({ needed = 2, withinMs = 1000, now = Date.now })
  // -> { see(key) -> boolean }                 true once seen `needed` times

// store.js
export async function openStore({ indexedDB = globalThis.indexedDB,
                                  name = 'food-scan' })
  // -> { addScan(row), getScan(id),
  //      updateScan(id, fn),        fn(row) returns the new row; one
  //                                  transaction; resolves to the new row, or
  //                                  undefined if the row is gone;
  //                                  returning null deletes the row
  //      listScans({ limit = 100 }) newest first,
  //      listQueue()                pending + deleting, oldest first,
  //      counts()                   { pending, deleting, synced },
  //      pruneSynced(keep = 300),
  //      getProduct(gtin), putProduct(p),
  //      listUsuals(), putUsual(u), deleteUsual(gtin),
  //      getSettings()              defaults merged in,
  //      setSettings(patch), close() }
export const DEFAULT_SETTINGS = { token: '', repo: 'MartinDawson/personal-context',
                                  folder: 'food/scans', tokenExpires: '', cameraId: '' };

// github.js
export class GitHubError extends Error { status; kind; retryAfterMs }
export function createGitHub({ token, repo, fetch = globalThis.fetch,
                               timeoutMs = 20000 })
  // -> { putFile(path, bytes, { message, sha, keepalive }) -> { sha },
  //      getSha(path) -> sha | null,
  //      deleteFile(path, sha, { message }),
  //      ensureFile(path, bytes, { message, sha, keepalive })
  //                               -> { sha, already },
  //      ensureDeleted(path, { sha, message }),
  //      testWrite(folder)        writes then deletes a marker file }
export async function gitBlobSha(bytes)           // hex
export function toBase64(bytes)

// off.js
export async function lookupProduct(gtin, { fetch = globalThis.fetch,
                                            timeoutMs = 4000 })
  // -> { found: true, name, brand, packSize } | { found: false } | null

// sync.js
export function createSync({ store, makeGitHub = createGitHub,
                             locks = globalThis.navigator?.locks,
                             isOnline, setTimeout, clearTimeout,
                             onChange = () => {} })
  // -> { run()    one pass; resolves to { status, uploaded, deleted,
  //               remaining }; status: 'ok' | 'no_token' | 'auth' |
  //               'forbidden' | 'repo' | 'offline' | 'retry'.
  //               A call during a pass makes one more pass follow it.
  //      kick()   run() now and keep retrying with backoff while the status
  //               is 'offline' or 'retry',
  //      status() the last result }
  // onChange() fires after every row change and status change.

// capture.js
export function createCapture({ store, sync, feedback, lookup = lookupProduct,
                                now = () => new Date(), appVersion,
                                journal = globalThis.localStorage,
                                onChange = () => {} })
  // -> { fromCamera({ rawValue, format }) -> { result, row }
  //                         result: 'saved' | 'backup' | 'repeat' | 'invalid'
  //                                 | 'error'
  //      fromUsual(usual)   same results; 1 s double-tap guard
  //      fromPhoto({ bytes, type }) -> { result, row }
  //      again(row)         the "+1": same product, new id and time, no dedupe
  //      setNote(id, note), remove(id)      mark pending / deleting, kick sync
  //      pin(row), unpin(gtin),
  //      replayJournal() }
  // capture owns dedupe + the feedback calls, so every entry point behaves
  // the same.

// detector.js
export async function createDetector({ formats = FORMATS,
                                       Native = globalThis.BarcodeDetector,
                                       loadFallback, now = Date.now })
  // -> { kind: 'native' | 'fallback',
  //      detect(source) -> [{ rawValue, format }],   format in FORMATS naming
  //      reset() }        called when the camera (re)starts: restarts the 3 s
  //                       safety-net clock

// scanner.js
export function createScanner({ video, detector, onDetect, onState,
                                intervalMs = 100, idleMs = 90000,
                                mediaDevices = navigator.mediaDevices,
                                getCameraId, setCameraId })
  // -> { start(), stop(), poke() (resets the idle timer), nextCamera(),
  //      grabFrame() -> HTMLCanvasElement, state }
  // onState: 'starting' | 'running' | 'idle' | 'denied' | 'no_camera' | 'error'

// photo.js
export async function toJpegUnder(canvas, { maxBytes = 300000, maxEdge = 1600 })
  // -> { bytes: ArrayBuffer, type: 'image/jpeg', width, height }

// feedback.js
export function createFeedback({ flashEl, AudioContextCtor, vibrate })
  // -> { ok(), repeat(), error() }   never throws
```

## Test plan

1. Unit (`node --test`, `fake-indexeddb`): ids and paths (month folders,
   offsets, clocks going back), record shape, check digits and GTIN
   normalising, dedupe and confirm rules with a fake clock, GitHub client
   against a mocked `fetch` (create, already-exists, stale sha, lost-response
   delete, 401/403/404/409/422/429/5xx, rate-limit headers, timeout, path
   encoding, UTF-8 base64, blob sha against a known git value, token never in
   a URL or error), the queue (offline then online, order, backoff, auth stop,
   edit during upload, undo during upload, crash between PUT and mark-synced,
   delete with lost response, photo then JSON, one bad item does not block the
   rest, nothing lost on any failure, two runners at once), capture (dedupe,
   +1, IndexedDB failure falls back to the journal and replays), Open Food
   Facts client (found, 404, timeout, bad JSON), the detector safety net, and
   a grep that the app code has no `innerHTML`, `eval` or token logging.
2. End to end (Playwright pinned, headless Chromium,
   `--use-fake-device-for-media-stream --use-fake-ui-for-media-stream
   --use-file-for-fake-video-capture=<generated I420 .y4m showing a real
   EAN-13>`, written by a plain Node script, no ffmpeg), GitHub and Open Food
   Facts mocked at the network layer by an in-memory fake:
   - a scan decodes through the real vendored decoder, shows the name, uploads
     exactly one file with the right path and content, and does not save again
     while the barcode stays in view;
   - native path: a stub `BarcodeDetector` is injected and used;
   - offline: a scan while offline shows "1 waiting", a reload keeps it, going
     online uploads it; a 401 shows the token problem and keeps the scan;
   - usuals: pin after a scan, one tap saves a second scan;
   - photo mode: saves a JPEG under 300 KB and a JSON pointing at it;
   - note edit and delete after upload; undo;
   - settings: token saved, never rendered back in the page text;
   - service worker: registers, and the app reloads and works with the
     network off.
3. Live GitHub test (`tests/live`): the real app in headless Chromium against
   the real GitHub API, with the token from `gh auth token` passed only in
   the test process environment (no trace, no video, temp profile). It scans
   into the marked folder `food/scans-selftest`, checks through the API that
   the file is there with the right content, deletes it through the app,
   checks it is gone, and sweeps the folder in a `finally` step. Limit: gh's
   token is broader than the phone's fine-grained one, so the token's exact
   rights are first proven by the in-app "Test" button on the phone.
4. After deploy: the live URL answers over HTTPS; the deployed version equals
   the merged commit; the manifest parses and its icons load; Chrome reports
   no installability errors; the service worker takes control; the page
   reloads offline; a fake-camera scan works on the deployed build (GitHub
   mocked).
5. Independent code review by a fresh reviewer for bugs, data loss and token
   leaks; fix and re-run everything.
6. On the phone (cannot be automated here; in the handoff as a checklist):
   install, first scan lands, beep with no tap after a button launch, right
   lens, native detector working.

## Risks

- **No phone in the loop.** Native `BarcodeDetector`, the no-tap beep, lens
  choice and the WebAPK install are only checked on the real phone. The app
  hedges each: the vendored decoder as a safety net, a full-screen flash as
  the signal that needs no permission, a camera switch that is remembered.
- **Vibrate needs a tap first.** Chrome blocks `navigator.vibrate` until the
  page has been touched. Launched from a button with no tap, the beep (allowed
  for installed apps) and the flash signal success.
- **The token can read and write the whole target repo**, not just the scans
  folder; GitHub tokens cannot be limited to a folder. Every GitHub Pages site
  of the same account also shares the `martindawson.github.io` origin and so
  could read this app's storage. Mitigations: strict CSP, no third-party
  code, no HTML injection. The root fix, if wanted, is a separate private repo
  just for scans (the repo is a setting) and/or a custom domain.
- **Token expiry.** A warning 14 days ahead, then a clear red state; scans
  keep queueing until a new token is pasted.
- **Phone storage wiped** (clearing Chrome data) loses scans not yet uploaded
  and the usuals. Uploads happen within seconds when online.
- **HyperOS may stop Button Mapper** in the background; setup covers autostart
  and battery settings. Launch with the screen off needs extra tools after
  every reboot, so the steps assume the phone is unlocked.
- **If Chrome cannot make a WebAPK** the app is only a home-screen shortcut
  and Button Mapper may not list it. The setup steps say how to check.
- **Open Food Facts gaps.** Some products have no entry; the barcode is still
  saved.
- **Update lag.** A new deploy shows on the second launch after it.

## What the critique changed

- A 404 no longer always means "wrong repo": it is read by request (done for
  a delete, item error after a 422, settings problem only on a PUT).
- Undo is a tombstone handled by the sync runner; row updates are atomic;
  `uploadStarted` is recorded before the first PUT.
- Upload no longer waits for the name lookup; GitHub calls time out at 20 s;
  the JSON PUT uses `keepalive`.
- IndexedDB failure falls back to a `localStorage` journal.
- A repeat scan gives its own signal and a "+1" button instead of silence.
- The file gained `gtin` and `app`, and `quantity` became `pack_size`.
- Rate limits are detected by header, not by the absence of one; the Settings
  test does a real write; the token's expiry date is tracked in the app.
- The CSP allows wasm; the decoder library is named and committed; precache
  uses `cache: "reload"`; the smoke test checks the deployed version.
- Background upload from the service worker and the torch button were cut.
- Not taken: moving scans to a dedicated repo (the brief asks for
  `personal-context`; noted as a risk and a one-setting change).
