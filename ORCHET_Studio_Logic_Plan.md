# ORCHET Studio — Logic & Build Plan v1.0

Builder: **Google AI Studio Build** · Model: **`gemini-4-neon`** · Delivery: **PWA first → APK** (TWA / Capacitor)
UI language: Bahasa Indonesia (EN toggle). Code, identifiers, comments: English.

---

## 0. HOW TO USE THIS DOCUMENT

### 0.1 For the human
1. AI Studio → **Build** → pick **Gemini 4 Neon** (highest thinking level available).
2. Paste this whole file as the first message. Attach the Stitch screens (HTML/PNG) as **visual reference only**.
3. The builder prints a **STATUS table** after every phase. Reply `lanjut` to continue. To fix something, reply with the error text or a screenshot.
4. When Phase 6 is done, follow section 15 (APK packaging).

### 0.2 For the builder (binding rules)
- **R1** This document is the source of truth for **logic**. Stitch screens are the source of truth for **look**. If they conflict, logic here wins, visuals win for styling.
- **R2** Work in phases (section 17). Implement Phase 1 and Phase 2 fully in the first run. Never leave the app broken or half-wired. Later phases: typed interfaces + route stubs labelled "Segera hadir".
- **R3** Choose robust defaults instead of asking questions. Record every assumption in the in-app page "Tentang & Batasan".
- **R4** Do not invent APIs, environment variable names, or package exports. If a package or API is unavailable, use the documented fallback in this plan and note it in the STATUS table.
- **R5** Never execute AI output. AI output is DATA validated by Zod. No `eval`, no `new Function`, no dynamic script injection (except the opt-in sandboxed Code Layer, section 5.9).
- **R6** Everything deterministic: a frame is a pure function of `(projectCode, frameIndex, assetsBytes)`. Seeded randomness only.
- **R7** Before finishing a run: type-check mentally, fix import errors, run the /selftest logic where possible, then print: STATUS table (done / partial / next) + `NEXT PHASE: n — ketik 'lanjut'`.
- **R8** Keep dependencies few: `react`, `zustand`, `zod`, `tailwindcss`, `@google/genai`, `idb`, `jszip`, `mediabunny` (or `mp4-muxer` + `webm-muxer`), `remotion` + `@remotion/player` (Pro Bundle + optional preview). Everything else is hand-written.

### 0.3 Glossary
| Term | Meaning |
|---|---|
| **Project Code** | Strict JSON (`ORCHET-v5`) describing the whole video. The single source of truth. |
| **Reference Pack** | Text table of measured features of the user's assets (IDs `IMG_1…`) so an LLM can work without seeing pixels. |
| **Copy lane** | App builds a prompt → user pastes it into any Gemini chat → pastes JSON back. |
| **API lane** | App calls Gemini through `@google/genai`. |
| **Core Renderer** | ORCHET's own Canvas/WebGL frame renderer. Default for preview and export. |
| **Engine R** | Remotion-model layers (pure functions of the frame). |
| **Engine H** | HyperFrames-style Scene Blocks (declarative HTML/SVG with timing attributes, seeked not played). |
| **Asset Factory** | Generates visual/audio assets from code (generators + safe DSL). |
| **Pro Bundle** | ZIP with a Remotion project + HyperFrames-style project for desktop rendering. |

---

## 1. PRODUCT DEFINITION

**One line:** Write an idea → get a prompt → paste the JSON result (or let the API do it) → edit like a pro → export an MP4 rendered on your own device.

### 1.1 User journeys
| ID | Journey | Path |
|---|---|---|
| J1 | Idea → video (copy lane) | Generate → Brief → Reference Pack → Copy prompt → paste to Gemini → Paste result → Validate → Editor → Export |
| J2 | Idea → video (API lane) | Same, but "Generate via API" replaces the copy/paste step |
| J3 | Template → video | New Project → pick template → fill title/text/assets → Editor |
| J4 | Script → film | Script screen → paste screenplay → shot list (AI or rule-based) → storyboard → Editor |
| J5 | Asset by title | Asset Factory → title + theme → prompt/API → AssetSpec → library → use as clip |
| J6 | Manual edit | Import media → timeline → keyframes/effects → Export |
| J7 | Lyrics | Paste lyrics + audio → Tap-Sync → Kinetic layout → Export |

### 1.2 Targets (style packs)
`anime_edit`, `anime_amv`, `kinetic_lyric`, `film_trailer`, `script_to_film`, `product_digital`, `product_physical`, `custom`.
Final output must suit: film, digital products, regular products, film scripts; and the editor must reach Premiere / Alight-Motion-level capability per the capability matrix (section 9).

### 1.3 Non-goals (state honestly in the app)
- Realistic singing synthesis, AI object cut-out/tracking, opening Adobe/Alight native project files.
- Copying specific copyrighted characters/logos. Style packs reproduce **visual language** (speed lines, impact frames, grade), not IP.
- Server-side rendering (optional desktop Pro Bundle instead).

---

## 2. ARCHITECTURE

```
┌──────────────────────────── UI (React, Tailwind) ─────────────────────────────┐
│ Screens · Panels · Timeline widget · Inspector · Dialogs                      │
└───────────────▲───────────────────────────────────────────────▲───────────────┘
                │ selectors / actions                           │ events
┌───────────────┴───────────── Stores (Zustand) ────────────────┴───────────────┐
│ projectStore · editorStore(selection, playhead, zoom) · generateStore ·       │
│ jobStore(workers/progress) · settingsStore · libraryStore                     │
└───────────────▲───────────────────────────────────────────────▲───────────────┘
                │                                               │
┌───────────────┴──────────────── DOMAIN (pure TS) ─────────────┴───────────────┐
│ schema(Zod) · repair · registry · commands(undo/redo) · timeline math ·       │
│ rule engine · expression language · prompt builder · patch apply              │
└───────▲──────────────▲──────────────────▲───────────────────▲────────────────┘
        │              │                  │                   │
┌───────┴────┐ ┌───────┴───────┐ ┌────────┴────────┐ ┌────────┴────────────────┐
│ audio svc  │ │ vision svc    │ │ ai svc          │ │ render/export svc       │
│ decode,    │ │ image/video   │ │ Gemini provider │ │ CoreRenderer, EngineH,  │
│ analyze,   │ │ features,     │ │ + copy lane     │ │ mixer, encoder, muxer,  │
│ mixer,synth│ │ saliency      │ │ cache,retry     │ │ QA, ProBundle           │
└───────▲────┘ └───────▲───────┘ └────────▲────────┘ └────────▲────────────────┘
        │ Workers      │ Workers          │ fetch              │ Workers/WebCodecs
┌───────┴──────────────┴──────────────────┴────────────────────┴────────────────┐
│ Storage: IndexedDB (idb) · Cache Storage (app shell) · localStorage (tiny)     │
└────────────────────────────────────────────────────────────────────────────────┘
```

### 2.1 Folder layout
```
src/
  domain/{schema,repair,registry,commands,timeline,rules,expr,promptBuilder,patch}/
  services/{audio,vision,ai,render,export,storage,pwa}/
  workers/{audioAnalysis,imageAnalysis,videoAnalysis,encode,rasterize}.worker.ts
  engine/{core,engineH,generators,effects,text,color}/
  remotion/            // Pro Bundle sources + optional preview composition
  stores/
  ui/{screens,components,timeline,inspector}/
  templates/           // 6+ project templates, style recipes, prompts
  selftest/
```

### 2.2 Key decisions
| # | Decision | Reason |
|---|---|---|
| D1 | **Core Renderer is the default for preview AND export** (Canvas2D + WebGL2 where needed). | One code path ⇒ WYSIWYG, deterministic, works in browser/APK without Node. |
| D2 | Remotion is used for (a) **Pro Bundle** and (b) an optional "Preview Remotion" mode. If `@remotion/web-renderer` resolves **and** passes the parity test (section 14), it may become the default. Flag: `ENGINE_DEFAULT = "core"`. | Remotion in-browser export is not guaranteed in the sandbox; the plan must not depend on it. |
| D3 | Engine H blocks are rasterized on-device (SVG `foreignObject` → ImageBitmap) with inlined assets; plain text uses the native text engine. | Faster, exact, no screenshot dependency. |
| D4 | Transport master clock = `AudioContext.currentTime`. | Prevents audio/video drift. |
| D5 | Time is stored in **seconds**; converted to frames in **one** helper `toFrame(sec, fps) = Math.round(sec * fps)`. | Avoids rounding bugs. |
| D6 | LLM never sees pixels by default; sees Reference Pack. Images are bound by ID at render time. | Works in the copy lane. |
| D7 | Persist everything locally (IndexedDB). No account, no server. | Privacy + simplicity. |
| D8 | AI providers: only Gemini API + Copy lane. | Product constraint. |

---

## 3. DATA MODEL

```ts
type ID = string;
type Target = 'anime_edit'|'anime_amv'|'kinetic_lyric'|'film_trailer'|'script_to_film'|'product_digital'|'product_physical'|'custom';

interface Brief {
  title: string; target: Target; theme: string; context?: string;      // context optional
  durationSec: number; aspect: '9:16'|'16:9'|'1:1'|'4:5'|'2.39:1'; fps: 24|30|60;
  detail: 'short'|'standard'|'full'; stylePack: string;
  toggles: { proceduralAssets: boolean; vocal: boolean; subtitles: boolean; sendImagesToAI: boolean };
}

interface AssetRecord {                 // blobs live in IDB store "assets"
  id: string;                           // 'IMG_1','VID_1','AUD_1','FONT_1','GEN_1'
  kind: 'image'|'video'|'audio'|'font'|'generated';
  name: string; mime: string; blobKey: string; bytes: number;
  w?: number; h?: number; durationSec?: number; fps?: number;
  note?: string;                        // user note for the LLM ("rambut putih, close-up")
  features?: ImageFeatures | VideoFeatures | AudioFeatures;
}

interface ImageFeatures {
  palette: {hex:string; pct:number}[];  // 5
  luminance: number; contrast: number; colorfulness: number; warmCool: number; // -1..1
  edgeDensity: number;
  saliency: {x:number;y:number;w:number;h:number};                 // normalized
  textSafe: {x:number;y:number;w:number;h:number;score:number}[];  // 3 best low-detail regions
  faces?: {x:number;y:number;w:number;h:number}[];
}
interface VideoFeatures { sceneCuts:number[]; motionCurve:number[]; keyPalettes:string[][]; }
interface AudioFeatures {
  bpm:number; bpmConfidence:number; beats:number[]; downbeats:number[];
  onsets:{kick:number[];snare:number[];hihat:number[];vocal:number[]};
  sections:{name:'intro'|'verse'|'build'|'drop'|'chorus'|'outro';start:number;end:number}[];
  energyFrames: { fps:number; bass:Float32Array; mid:Float32Array; high:Float32Array; rms:Float32Array };
}

interface Project {
  id: ID; name: string; target: Target; createdAt: number; updatedAt: number;
  brief: Brief; assets: ID[]; code: ProjectCode;            // ORCHET-v5
  status: 'draft'|'rendering'|'exported'; thumbnail?: string;
  versions: {t:number; label:string; codeHash:string}[];     // full snapshots in store "versions"
  exports: {t:number; preset:string; bytes:number; qa:'pass'|'warn'|'fail'}[];
}
```

`ProjectCode` = the **ORCHET-v5** schema (see section 6.2 of the Prompt Library for the compact form shown to LLMs; the Zod definition is the master).

### 3.1 IndexedDB stores
`projects`, `assets` (blobs), `analysis` (by asset id + hash), `aiCache` (hash→JSON), `library` (AssetSpecs, presets, synth patches), `versions`, `settings`, `exports` (small blobs only; big files are downloaded).
Use `navigator.storage.persist()` on first project save; show quota via `navigator.storage.estimate()`.

### 3.2 Zod rules (apply in `schema/`)
- `.strict()` on every object (unknown keys rejected, but **repair** may strip them with a warning).
- Numeric ranges clamped by `registry` metadata.
- `from < to`, `to ≤ durationSec`, ids unique, referenced ids exist, `parent` has no cycles, `matte.clip` exists, keyframes sorted by `t`.
- Vocabulary check: every `effects[].type`, `rules[].do`, `transitions[].type`, `gen.generator`, text animators and easings must exist in the registry.

---

## 4. STATE MACHINES

### 4.1 App-level
`BOOT → (first run? ONBOARDING : DASHBOARD) → {GENERATE | NEW_PROJECT | EDITOR | ASSET_FACTORY | SETTINGS}`
`BOOT` tasks: open IDB, run migrations, load settings, probe capabilities (`capabilities.ts`: WebCodecs, VideoEncoder codecs via `isConfigSupported`, OffscreenCanvas, Web Locks, Wake Lock, deviceMemory, Notification), register service worker.

### 4.2 Generate flow
```
IDLE
 └─ brief edited → BRIEF_VALID? (title required, duration 5–300, aspect/fps set)
BRIEF_VALID
 └─ analyze assets → ANALYZING_ASSETS (workers; progress per asset) → PROMPT_READY
PROMPT_READY
 ├─ [Salin Prompt] → COPIED (clipboard + "Buka Gemini" hint) → WAITING_PASTE
 └─ [Generate via API] → API_CALLING → API_STREAMING → PARSING
WAITING_PASTE ─ [Tempel hasil] → PARSING
PARSING → REPAIRING → VALIDATING
VALIDATING
 ├─ ok/warnings → BINDING (map IDs → assets, snap to beat grid) → PROJECT_READY → open Editor
 ├─ fixable errors & lane=API & retries<2 → RETRYING (send errors back) → API_STREAMING
 └─ fail → FAILED_EDITABLE (show errors + JSON editor + "Salin prompt perbaikan")
PART handling: if payload has {"part":k,"total":N} → PARTIAL_MERGE (store, show progress k/N) → wait next paste
```
Invariant: a failed generation never deletes the user's brief or assets.

### 4.3 Audio analysis
`IDLE → DECODING → ANALYZING(onsets→tempo→beats→downbeats→sections→energy) → REVIEW(user can nudge) → CONFIRMED`
Re-run triggers: new audio, BPM override, grid nudge (cheap path: only re-derive beats/downbeats, not onsets).

### 4.4 Export
`IDLE → PREFLIGHT(capabilities, preset, memory estimate, asset readiness) → MIXING_AUDIO → ENCODING(loop f=0..N-1) → MUXING → VERIFYING → DONE | FAILED | CANCELED`
Cancel: abort flag checked each frame; close encoders; free canvases. No resume (state of encoders cannot be restored); offer "Ulangi dari awal" and keep the auto-lowered preset.

### 4.5 AI request (API lane)
`READY → SENDING → STREAMING → COMPLETE | ABORTED | ERROR(kind)` with `kind ∈ {auth, quota, server, network, timeout, nonjson, blocked}`; each kind maps to a message + action (section 12).

### 4.6 Editor transport
`STOPPED ⇄ PLAYING ⇄ SCRUBBING`. Playing: `t = audioCtx.currentTime - tStart + preview latency offset`. Scrubbing: audio muted or scrub-granular; frame from slider.

---

## 5. CORE LOGIC

### 5.1 Time and frames
```ts
const toFrame = (sec:number, fps:number) => Math.round(sec * fps);
const toSec   = (frame:number, fps:number) => frame / fps;
// Events (beats, onsets) are kept in seconds; at render time:
//   eventFrame = toFrame(eventSec, fps); age = (frame - eventFrame) / fps
```
Total frames `N = toFrame(durationSec, fps)`. Frame `f` is shown for `[f/fps, (f+1)/fps)`.

### 5.2 Asset ingestion and Reference Pack
1. On import: assign next ID by kind (`IMG_n`, `VID_n`, `AUD_n`), store blob, create `AssetRecord`.
2. **Image** (worker, downscale to ≤512px):
   - Palette: median-cut → 5 colors + pct. Luminance: mean Y. Contrast: stddev Y. Colorfulness: Hasler–Süsstrunk. Warm/cool: mean(R)-mean(B) normalized.
   - Edge density: Sobel magnitude mean over 64×64 grid.
   - **Saliency** (spectral residual): FFT log-amplitude − local mean → inverse FFT → squared → blur → threshold at mean+1σ → bounding box of the largest connected region.
   - **Text-safe regions**: split into 12×12 cells; score = low edge energy + low color variance + not inside saliency box; merge adjacent cells; keep 3 best boxes (≥ 15% area).
   - Faces: use `FaceDetector` if present; else omit.
3. **Video**: sample at 4 fps via seeking (`<video>` + canvas, limit 5 min analysis, otherwise sample every 0.5 s); scene cut when histogram distance > adaptive threshold (median + 3·MAD); motion energy = mean abs frame diff; keep 5 key palettes.
4. **Audio**: section 5.3.
5. Render the **Reference Pack table** (compact, ≤ 1.5 KB per asset):
```
IMG_1 | photo.jpg | 1080x1350 | pal:#E8D2B0 31%,#2B3A55 22%,... | lum .62 | con .31 | warm +.18 | edge .07
      | subject:(.28,.12,.44,.71) | textSafe:(.05,.05,.9,.14)=.91; (.05,.80,.9,.15)=.84 | note:"rambut putih, close-up"
VID_1 | clip.mp4 | 1920x1080 | 12.4s 30fps | cuts:[2.1,5.8,9.0] | motion: avg .21 peak@7.2s
AUD_1 | song.mp3 | 128.0 BPM (conf .96) | beats:181 | sections: intro 0–7.5, build 7.5–15, drop 15–30, outro 30–36
```

### 5.3 Audio analysis (worker, deterministic)
```
decode → mono → resample 22050 Hz
STFT: window 1024 (Hann), hop 256 (≈11.6 ms)
bands: kick 40–120 Hz, snare 150–2500 Hz, hat 6000–12000 Hz, vocal 300–3400 Hz
flux_b[t] = Σ_k max(0, |X_t[k]| - |X_{t-1}[k]|) over band b  (log-compressed)
adaptive threshold: median filter (~0.4 s) × 1.3 + offset
peaks: local maxima above threshold, min spacing 60 ms (kick), 80 ms (snare), 40 ms (hat)
onset envelope O[t] = Σ weights·flux (kick .5, snare .3, hat .1, full-band .1)
tempo: autocorrelation of O over lags for 60–200 BPM, comb-filter score, pick top-3 candidates,
       octave correction: prefer range 80–180; if score(2×) > .9·score(1×) and 1× < 90 → use 2×
confidence = peak prominence / mean
beat tracking (Ellis DP): period P = 60/bpm in frames
   C[t] = O[t] + max_{τ in [P/2,2P]} ( C[t-τ] - λ·(log(τ/P))² ),  λ = 100
   backtrace from best end → beat frames; then refine each beat to nearest onset within ±30 ms
downbeats: for phase φ ∈ {0..3}, sum bass energy at beats[φ::4]; choose max → downbeats every 4
sections: energy_smooth (4 s) + novelty (checkerboard kernel on self-similarity of MFCC-lite);
          boundaries at novelty peaks snapped to downbeats; label by energy rank & position:
          first low = intro, rising = build, highest = drop/chorus, last = outro
energyFrames: per video frame at project fps: bass/mid/high RMS (smoothed) — stored in Float32Array
MP3/AAC delay: offsetSec = decodedDuration - containerDuration if > 0 and < 0.1 (use as startOffset)
```
User controls: BPM override (recompute grid with same phase), tap-tempo (median of last 8 taps), grid nudge ±1 ms (steps 1/5/20 ms), half/double time, manual drop markers.
Self-check inside analysis: if confidence < 0.4 show "Tempo kurang pasti — coba tap tempo".

### 5.4 Prompt builder (`domain/promptBuilder`)
```
buildPrompt(kind, brief, assets, audio, registry):
  vocab   = registry.toCompactVocabulary()            // names + param ranges, ~2–3 KB
  schema  = zodToCompactSchema(ProjectCode)           // trimmed, ~3 KB
  pack    = referencePackTable(assets)                // section 5.2
  facts   = audioFacts(audio)                         // beats/downbeats/sections in seconds (cap 400 beats; summarize beyond)
  recipe  = styleRecipe(brief.target)                 // section 7
  maxLayers = {short:25, standard:60, full:120}[brief.detail]
  fill TEMPLATE (section 6) → string
  size = estimateTokens(string)                       // chars/3.6
  if size > 28k tokens → compress: drop few-shot, cap beats, summarize vocab, warn user
```
The prompt is shown in a drawer with a size meter; "Salin Prompt" copies exactly what is shown.

### 5.5 AI lanes
**Copy lane**: copy → toast "Tempel ke Gemini (buka gemini.google.com)" → user pastes back. Optional helper text: "Jika foto bisa kamu lampirkan di chat Gemini, lampirkan berurutan IMG_1, IMG_2…". The app never claims the model saw the images.

**API lane** (`GeminiProvider`):
```ts
import { GoogleGenAI } from '@google/genai';
const ai = new GoogleGenAI({ apiKey });            // key from the AI Studio-provided mechanism, BYOK, or proxy
const res = await ai.models.generateContentStream({
  model: settings.model /* default 'gemini-4-neon' */,
  contents: [{ role:'user', parts }],                // parts = [{text: prompt}, ...optional inlineData thumbnails if user opted in]
  config: { systemInstruction: SYSTEM, temperature: 0.4, responseMimeType: 'application/json',
            responseSchema /* derived from the compact schema */ , abortSignal }
});
for await (const chunk of res) onProgress(chunk.text);
```
Verify field names against the installed `@google/genai` types; adapt without changing behavior.
Key priority: (a) key provided by AI Studio Build environment (use whatever the generated scaffold documents; do not invent names) → (b) BYOK in Settings (password field; IndexedDB; optional AES-GCM passphrase via WebCrypto; never logged/exported) → (c) `VITE_AI_PROXY_URL` (README ships a ~30-line Worker/Node proxy with CORS + per-IP rate limit). No key ⇒ only AI buttons are disabled; copy lane, templates and editor stay fully usable.
Retries: ≤ 2, with `PROMPT_REPAIR` (section 6.5). Backoff for 429: `min(30s, 2^n·1s + jitter)`, honor `retry-after`.
Cache key: `sha256(prompt + model + schemaVersion)`; "Regenerate" bypasses cache.
Images to API: **off by default**; if enabled, send ≤ 12 thumbnails at ≤ 768 px long edge, JPEG q0.7, in manifest order, and note it in the prompt. Audio files are never sent.

### 5.6 Parse → repair → validate → bind → snap
```
parse(text):
  strip BOM/zero-width; remove ```json fences; take outermost {...} (brace-balanced scan ignoring strings)
  try JSON.parse; else JSON5-lite pass (comments, trailing commas, single quotes, unquoted keys)
  else truncated recovery: close open strings/arrays/objects → mark warning "JSON terpotong, dilengkapi otomatis"
repair(obj):
  migrate v4→v5; fill defaults (fps, aspect, duration); strip unknown keys (warn)
  clamp ranges; sort beats/keyframes; fix from/to; clip beyond duration → trim (warn)
  unknown vocabulary → nearest registered name by edit distance ≤ 2 or alias table (warn); else drop item (warn)
validate: Zod → list errors with JSON paths; classify {fatal, fixable, warning}
bind:
  every asset ref must exist in AssetRecords; missing ⇒ create placeholder clip (striped rounded card "IMG_3 belum ada") + warning
  generated assets (gen.generator) instantiate from registry
snap(obj, mode):
  for clip.from/to, transitions.at, lyric/word times flagged snap or within tolerance (default ±1/8 beat):
      t' = nearest grid point (beat subdivisions 1, 1/2, 1/4, 1/8); keep if |t'-t| ≤ tolerance
  never snap sourceIn or audio offsets
merge(parts): parts keyed by "part"; concatenate arrays by id; final validate after last part
```
Results panel (screen "Tempel Hasil") shows 6 checks: Skema, Aset terhubung, Sinkron audio, Layer, Waktu, Kosakata — each pass/warn/fail with an expandable JSON-path list and "Perbaiki otomatis".

### 5.7 Timeline evaluation (frame → render graph)
```
evaluate(code, f):
  t = f/fps
  active = clips where from ≤ t < to, ordered by track index then clip.z
  for clip in active:
      local = (t - clip.from)
      srcT  = speedRemap(clip.speed, local) + clip.sourceIn          // const: local*v ; remap: integrate curve (precomputed LUT)
      props = sampleKeyframes(clip.keyframes, local)                 // per property, easing per segment, 'hold' supported
      props = applyParent(props, clip.parent)                        // matrix multiply, opacity multiply
      props = applyRules(props, rules matching clip/track/group/master, f)   // section 5.8
      node  = {clip, srcT, props, effects: sampleEffectParams(clip.effects, local)}
  graph = tree by tracks; adjustment layers wrap everything below them on lower tracks
  return graph
```
Keyframe sampling: binary search segment; easing `cubic-bezier(x1,y1,x2,y2)` solved by Newton (4 iterations) + bisection fallback; `spring(damping,stiffness,mass)` solved analytically per segment duration; `hold` returns previous value.
Speed remap: precompute cumulative integral `S(t)` at project fps resolution; `srcT = S(local)`.

### 5.8 Rule engine (beat-driven motion)
```
for each rule r:
   events = sorted event times for r.on  (kick|snare|hihat|beat|downbeat|drop|vocal|section_start), converted to frames once
   at frame f: e = last event frame ≤ f (binary search); age = (f - e)/fps
   env = ease(r.ease, clamp(1 - age / r.decaySec, 0, 1))
   effect value = r.intensity * env * defaults[r.do]
combine: transforms add (scale multiplies), opacity overlays clamp to [0,1], flashes use screen blend
quantization: effects defined in frames (impact_frame=2f, strobe period) use frames, not seconds
```
Defaults (registry; user-tunable):
| do | Effect |
|---|---|
| `zoom_pulse` | scale ×(1 + 0.12·I·env), decay .18 s, expo-out |
| `flash_cut` | white overlay α = .95·I·env, decay .08 s (min 1 frame) |
| `impact_frame` | for 2 frames: luminance threshold + invert (ink look), `on` drop/downbeat |
| `glitch_shake` | offset ±24·I·env px, hold frames at 14 Hz, RGB split 6 px·env, seeded by (ruleId, holdIndex) |
| `micro_jitter` | ±3·I px at 30 Hz, decay .06 s |
| `chromatic_kick` | RGB split 0→10 px·I and back, decay .15 s |
| `shake` | smooth noise offset, amplitude 16·I·env px, 12 Hz |
| `strobe` | alternate frames bright/normal for `params.frames` (default 6) |
| `speed_ramp` | speed 1→0.25→1.6→1 around event over `params.window` (default .5 s) |
| `whip_pan` | translate ±width·env with directional blur 24 px·env |
| `radial_blur_hit` | radial blur amount .06·I·env centered on subject |
| `text_stamp` | scale 1.6→1 spring, opacity 0→1 in 3 frames, optional rotation ±3° |

### 5.9 Dual engine (R and H) and Code Layer
- **Engine R clips** (`engine:"R"`): image/video/shape/solid/generated/adjustment → drawn by Core Renderer; in Pro Bundle they map 1:1 to Remotion components (`<Img>`, `<OffthreadVideo>`, `<AbsoluteFill>`).
- **Engine H clips** (`engine:"H"`, `kind:"sceneBlock"`): sanitized HTML subset + CSS subset + attributes:
  `data-start`, `data-duration`, `data-track`, `data-anim` (preset or keyframe JSON), `data-ease`, `data-stagger`, `data-split="char|word|line"`.
  Runtime: parse once → timeline of animations → at time t compute style per element → serialize to SVG `foreignObject` (assets inlined as data URLs) → `ImageBitmap` → draw. Cache by `(blockId, quantizedT, resolution)`. Allowed tags: `div span p h1-h6 b i u br img svg path rect circle g text`. Strip scripts, event handlers, `style` URLs to remote hosts, `iframe`, `video`.
  Unsupported CSS (`backdrop-filter`, `mix-blend-mode` inside block, `position: fixed`) → warn and degrade.
- **Pro Bundle mapping**: H blocks go into `hyperframes/index.html` as written; R clips become Remotion compositions; a `README` explains `npm i`, `npx remotion render`, and the HyperFrames-style render command, plus FFmpeg requirement.
- **Code Layer** (default OFF, advanced): sandboxed `<iframe sandbox="allow-scripts">` (no `allow-same-origin`), CSP `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:`, no network, communicates through `postMessage({type:'seek', t})` and returns `ImageBitmap`/dataURL. Timeout 2 s per frame; on failure mark project "bundle-only" and exclude that layer from browser export with a visible warning.

### 5.10 Text engine (kinetic typography)
- Layout: measure with `ctx.measureText` per glyph, apply tracking, leading, alignment, line wrapping by box width; fonts via `FontFace` API (bundled: Plus Jakarta Sans, Inter, JetBrains Mono, Noto Sans SC subset optional; user font upload).
- Units: char, word, line. Each unit has a transform (x,y,scale,rotation,opacity,blur,color) from **animators**: `{target:'char|word|line', range:{start,end,offset}, property, from, to, ease, stagger, order:'forward|backward|center|random(seed)'}`.
- Layout presets: `stack` (centered lines), `wall` (fills screen, size by emphasis), `stamp` (one word per beat, scale-in), `ticker` (horizontal marquee), `karaoke` (highlight sweep by syllable times), `center`.
- Emphasis: word size ∝ (1 + loudness at word start); long words shrink to fit; **auto-contrast**: choose ink/white by local luminance of background region (from saliency/text-safe boxes); add stroke/shadow if contrast ratio < 4.5.
- Safe zones: respect platform overlays (TikTok/Reels bottom 18%, top 8%).

### 5.11 Commands, undo/redo, autosave
- Every edit is a `Command {id, label, do(state), undo(state)}` or a **JSON Patch pair**. History cap 200. Drag operations coalesce into one command on pointer-up.
- `applyPatch(code, patch)` uses RFC-6902 subset (`add`, `remove`, `replace`, `move`); validates after apply; failing patches are rejected whole.
- Autosave: debounce 1.5 s → `projects` store; snapshot to `versions` every 5 min or before AI apply/patch; keep last 20 versions.
- AI-created changes always enter as a single command ⇒ one **Undo** reverts the whole AI change.

### 5.12 Preview playback and sync
```
play():  startCtxTime = audioCtx.currentTime; startT = playhead; schedule AudioBufferSource(s) with offset
loop(rAF): t = startT + (audioCtx.currentTime - startCtxTime) + previewOffsetMs/1000
           f = clamp(floor(t*fps), 0, N-1); if f !== lastF → renderer.renderFrame(f, previewCtx)
           drop frames when behind; never slow the clock
scrub(): pause audio; render frame at slider position; optional short audio snippet (50 ms) for audible scrubbing
quality: preview scale {25%,50%,100%} auto-adjusts when frame time > 1.5×(1000/fps) for 30 frames
```
Video layers in preview: use `requestVideoFrameCallback` seeking with a small decoded-frame cache; when a frame is not ready, hold the previous frame (never block the clock). Export always waits for exact frames.

### 5.13 Asset Factory and expression language
- `AssetSpec = { id, title, theme, size, loop, duration, layers:[Primitive|Emitter|Generator], params, bindings:{image?, palette?} }`.
- Generators are registry entries: `(params, ctx{t,f,beat,kick,snare,hihat,energy,seed}) → draw(ctx2d)`.
- **Expression language** (no eval): tokenizer → Pratt parser → AST → evaluator with a whitelist.
  Variables: `t f i n seed beat kick snare hihat energy w h`. Functions: `sin cos tan abs min max clamp lerp floor ceil pow sqrt mod noise rand ease step pulse smooth`.
  Limits: ≤ 300 AST nodes, ≤ 1000 evaluations per frame per layer, no recursion, no assignment. Parse errors show line/col in the Expression Editor.
- Emitter (particles): `{count, lifetime, rate, velocity:{min,max,angle}, gravity, size:curve, alpha:curve, color:palette|gradient, seed}`; particle `k` state computed analytically from `(seed,k,t)` so any frame renders without simulating previous ones.
- Photo-adaptive: assets may bind to `IMG_x` to read `palette`, `saliency`, `textSafe` and place text/callouts accordingly.

### 5.14 Vocal Lab logic
- **Record**: `getUserMedia` → `MediaRecorder` → decode to AudioBuffer → store as `AUD_n`.
- **Chop**: slice at onsets (vocal band) or beats; each slice = `{start,end,gain,pitchSemitones,reverse}`; playback via `AudioBufferSourceNode` with `playbackRate = 2^(semi/12)` (or granular pitch-shift for formant preservation as P2). Pad grid 4×4 triggers; piano-roll sequences slices on the beat grid.
- **Formant voice**: source (saw/pulse + vibrato + portamento) → parallel bandpass bank with vowel formants (a: 800/1150/2900, e: 400/1700/2600, i: 270/2100/3000, o: 450/800/2830, u: 325/700/2530 Hz; Q 8–12) → gain → out. Notes from the piano roll; syllables from lyrics decide vowels. Presets change formant scale (Dalam 0.85, Lembut 1.0, Udara 1.1 + noise, Robotik: pitch quantized + no vibrato).
- **TTS**: only via Gemini API if the configured model exposes audio output; hide the control on error. Never use `speechSynthesis` for export (cannot be captured).
- **Tap-Sync lyrics**: playback runs; each tap assigns the next word's `start`; end = next start − 40 ms; long-press = line break; nudge ±10 ms per word; undoable. Auto mode distributes words across detected vocal phrases proportionally to syllable count.

### 5.15 Export pipeline
```
preflight: probe VideoEncoder.isConfigSupported({codec, width, height, bitrate, framerate}) in order:
           avc1.640028 (High 4.0) → avc1.4d0028 → hevc → vp09.00.10.08; pick first supported
           bitrate = pixels*fps*bpp, bpp: 0.08 (h264) / 0.05 (hevc/vp9); cap by preset
           memory guard: if deviceMemory ≤ 4 and preset > 1080p30 → suggest 1080p30
mix audio (OfflineAudioContext 48 kHz stereo, duration = N/fps): tracks → gain/pan/EQ/comp/sidechain → bus → limiter
           loudness: measure integrated LUFS (K-weighted); gain to -14 LUFS if enabled; ceiling -1 dBTP; soft clip guard
           encode AudioEncoder: mp4a.40.2 (AAC-LC) 192 kbps; fallback opus
video loop: for f in 0..N-1:
              await renderer.renderFrameExact(f, canvas)        // waits for fonts/images/video frames/H-blocks
              frame = new VideoFrame(canvas, { timestamp: Math.round(f*1e6/fps), duration: Math.round(1e6/fps) })
              encoder.encode(frame, { keyFrame: f % (2*fps) === 0 }); frame.close()
              while (encoder.encodeQueueSize > 8) await sleep(0)   // back-pressure
              progress: pct, fps, ETA; yield to UI every ~8 frames
mux: mediabunny (or mp4-muxer) → fast-start MP4; fallback WebM
verify: open Blob in hidden <video>; |duration - N/fps| ≤ 1/fps; audio track exists (check via decodeAudioData or MediaSource metadata)
sync-test (selftest): 5 s, flash on each beat + click track → decode exported audio, detect clicks, compare with flash frames: error ≤ 1 frame
```
Fallback if WebCodecs is missing: `canvas.captureStream(fps)` + `MediaRecorder` with a WebM warning "kualitas/sinkron mungkin kurang akurat".
Wake Lock: request on start, release on end. If the page is hidden mid-export, warn "Jangan tutup/pindah aplikasi".

---

## 6. PROMPT LIBRARY (ship these verbatim in `src/templates/prompts.ts`; `{{…}}` are filled by the app)

### 6.1 SYSTEM INSTRUCTION (API lane; also pasted at the top of copy-lane prompts)
```
You are ORCHET Director: a senior motion designer, editor and sound-sync specialist.
You output machine-readable video project files for the ORCHET app.
You are precise, deterministic and conservative with vocabulary.
Never output explanations, apologies or markdown unless explicitly asked. Output JSON only.
Never invent asset IDs, file names, URLs, fonts or effect names that are not given.
You may not be able to see images: rely on the manifest and user notes; never pretend to see pixels.
All times are seconds. Align every cut, hit and text pop to the supplied beat grid.
```

### 6.2 PROJECT PROMPT (copy lane and API lane)
```
ROLE: {{SYSTEM_INSTRUCTION}}

TASK: Create one complete ORCHET-v5 Project Code for the brief below.

BRIEF
- Title: {{TITLE}}
- Target: {{TARGET}}    Style pack: {{STYLE_PACK}}
- Theme/Style: {{THEME}}
- Duration: {{DURATION}} s   Aspect: {{ASPECT}} ({{W}}x{{H}})   FPS: {{FPS}}   Detail: {{DETAIL}}
- Options: procedural assets={{PROCEDURAL}}, vocal={{VOCAL}}, subtitles={{SUBTITLES}}
- Optional context (may be empty):
{{CONTEXT}}

ASSET MANIFEST (reference ONLY by these IDs; the app binds the real files)
{{REFERENCE_PACK_TABLE}}

AUDIO FACTS (authoritative; do not recompute; seconds)
bpm={{BPM}} offset={{OFFSET}}
beats={{BEATS}}
downbeats={{DOWNBEATS}}
sections={{SECTIONS}}
onsets(kick/snare/hihat/vocal)={{ONSET_SUMMARY}}

HARD RULES
1. Output ONE JSON object and nothing else.
2. Conform exactly to SCHEMA. Use ONLY names from ALLOWED VOCABULARY; unknown names are discarded.
3. Put every cut, impact and text pop on a beat or a subdivision (1, 1/2, 1/4, 1/8). Biggest hits on downbeats and on the start of "drop"/"chorus".
4. Reference assets only by ID. If a visual is needed that is not in the manifest, use {"kind":"generated","gen":{"generator":"…","params":{…}}}.
5. Prefer "rules" + keyframes over hundreds of manual clips. Max clips: {{MAX_LAYERS}}.
6. Keep text inside the given text-safe regions when an image is the background; otherwise use safe zones (top 8%, bottom 18% free for platform UI).
7. Palette: derive from manifest palettes; keep at most 5 colors + neutrals.
8. Structure: hook in the first 2 s; escalation in build; peak in drop/chorus; resolve in outro.
9. If the JSON would exceed ~{{PART_LIMIT}} characters, answer in PARTS: first send {"part":1,"total":N, meta, assets, audio, palette, grade, rules, sequences:[tracks with first clips]}, then wait for the word "continue" and send {"part":k,"total":N,"clips":[{"track":"<trackId>","items":[…]}],"lyrics":[…],"transitions":[…],"subtitles":[…]} for the next parts.

STYLE RECIPE
{{STYLE_RECIPE}}

ALLOWED VOCABULARY
{{VOCAB}}

SCHEMA (compact)
{{COMPACT_SCHEMA}}

VERIFY SILENTLY BEFORE ANSWERING
- Valid JSON; all IDs exist; times ≤ duration; no clip with to ≤ from.
- Cuts/hits are on the beat grid; text readable (contrast, safe zone); palette consistent.
- Output is only the JSON.
```

**Compact schema shown to LLMs** (`{{COMPACT_SCHEMA}}`, generated from Zod; shown here for reference):
```
{ "schema":"ORCHET-v5",
  "meta":{"title":str,"target":str,"aspect":str,"width":int,"height":int,"fps":24|30|60,"durationSec":num,"stylePack":str},
  "assets":[{"id":str,"type":"image|video|audio|font|generated","note"?:str}],
  "audio":{"main":id,"bpm":num,"offsetSec":num,"beats":[num],"downbeats":[num],"sections":[{"name":str,"start":num,"end":num}]},
  "palette":[hex],
  "sequences":[{"id":str,"name":str,"durationSec":num,"tracks":[{"id":str,"type":"video|audio|text|fx|adjustment|subtitle","clips":[Clip]}]}],
  Clip:{"id":str,"engine":"R|H","kind":"image|video|text|shape|solid|generated|sceneBlock|adjustment|audio",
        "asset"?:id,"from":num,"to":num,"sourceIn"?:num,"speed"?:{"mode":"const|remap","value"?:num,"curve"?:[{"t":num,"v":num,"ease":str}]},
        "transform"?:{"x":num,"y":num,"scale":num,"rotation":num,"anchorX":num,"anchorY":num,"opacity":num},
        "keyframes"?:{"<prop>":[{"t":num,"v":any,"ease":str}]},"parent"?:id,"blend"?:str,
        "matte"?:{"type":"alpha|luma","clip":id},"masks"?:[{"shape":str,"points":[[x,y]],"feather":num,"invert":bool}],
        "effects"?:[{"type":str,"params":{}}],
        "text"?:{"content":str,"font":str,"size":num,"weight":num,"tracking":num,"fill":str,"stroke"?:{"color":str,"width":num},"layout":str,"animators"?:[{"target":"char|word|line","property":str,"from":any,"to":any,"ease":str,"stagger":num,"start":num,"end":num}]},
        "block"?:{"html":str,"css"?:str},"gen"?:{"generator":str,"params":{}}},
  "rules":[{"on":str,"do":str,"target":str,"intensity":0-1,"ease":str,"decaySec":num,"params"?:{}}],
  "transitions":[{"at":num,"type":str,"durationFrames":int}],
  "grade":{"exposure":num,"contrast":num,"saturation":num,"temperature":num,"tint":num,"bloom":num,"grain":num,"chromaticAberration":num,"vignette":num},
  "lyrics"?:[{"text":str,"start":num,"end":num,"words":[{"w":str,"start":num,"end":num}],"layout":str}],
  "subtitles"?:[{"start":num,"end":num,"text":str}],
  "markers"?:[{"t":num,"label":str}],
  "export"?:{"codec":str,"fps":int} }
```

### 6.3 CONTINUE (copy lane, multi-part)
```
continue
```
The app shows "PART k/N diterima" after each paste and, after the last part, runs full validation. In the API lane the app sends `continue` automatically in the same chat session.

### 6.4 PATCH PROMPT (edit existing project by instruction)
```
{{SYSTEM_INSTRUCTION}}
TASK: Modify the existing ORCHET-v5 project according to the instruction. Return ONLY an RFC 6902 JSON Patch array (ops: add, remove, replace, move). Do not return the full project.
RULES: Keep all IDs stable. Only touch what the instruction needs. Keep timing on the beat grid. Use only vocabulary from ALLOWED VOCABULARY.
INSTRUCTION: {{USER_INSTRUCTION}}
SELECTION (optional focus): {{SELECTED_CLIP_IDS_OR_TIME_RANGE}}
CURRENT PROJECT (compact):
{{PROJECT_JSON_COMPACT}}
ALLOWED VOCABULARY:
{{VOCAB}}
```
App behavior: parse patch → dry-run on a clone → validate → show **diff preview** (clips added/removed/changed, timeline highlights) → Apply (one undo step) / Batal.

### 6.5 REPAIR PROMPT (API retry; also offered as "Salin prompt perbaikan" in copy lane)
```
{{SYSTEM_INSTRUCTION}}
Your previous JSON failed validation. Fix ONLY the listed errors and return the COMPLETE corrected JSON object (no commentary).
ERRORS:
{{ERROR_LIST_WITH_JSON_PATHS}}
PREVIOUS JSON:
{{PREVIOUS_JSON}}
```

### 6.6 ASSET PROMPT (Asset Factory by title)
```
{{SYSTEM_INSTRUCTION}}
TASK: Create ONE ORCHET AssetSpec from the title and theme. Prefer registered generators; use the shape DSL only when needed. No external files.
TITLE: {{ASSET_TITLE}}
THEME: {{THEME}}
SIZE: {{W}}x{{H}}  LOOP: {{LOOP}}  DURATION: {{DURATION}} s  FPS: {{FPS}}
BEAT-REACTIVE: {{YES_NO}} (inputs available: beat, kick, snare, hihat, energy)
PALETTE (optional): {{PALETTE}}
BOUND IMAGE (optional): {{IMAGE_FEATURES}}
OUTPUT: one JSON object matching AssetSpec:
{"id":str,"title":str,"size":{"w":int,"h":int},"loop":bool,"duration":num,
 "layers":[{"type":"generator","generator":str,"params":{…}} | {"type":"rect|circle|ellipse|path|polygon|line|text|group|emitter", …, "fill":…, "stroke":…, "filters":[…], "blend":str, "params":{"x":"expr", …}}]}
EXPRESSIONS: strings using only variables t f i n seed beat kick snare hihat energy w h and functions sin cos tan abs min max clamp lerp floor ceil pow sqrt mod noise rand ease step pulse smooth. No other identifiers.
ALLOWED GENERATORS AND PRIMITIVES:
{{ASSET_VOCAB}}
```

### 6.7 SCRIPT → SHOT LIST PROMPT
```
{{SYSTEM_INSTRUCTION}}
TASK: Convert the screenplay into a shot list and ORCHET script object.
SCREENPLAY:
{{SCREENPLAY_TEXT}}
TARGET DURATION: {{DURATION}} s   ASPECT: {{ASPECT}}   TONE: {{THEME}}
ASSETS AVAILABLE: {{REFERENCE_PACK_TABLE}}
OUTPUT JSON: {"script":{"format":"screenplay","scenes":[{"slug":str,"summary":str,"dialogue":[{"who":str,"line":str,"start"?:num,"end"?:num}],"shots":[{"id":str,"desc":str,"durationSec":num,"camera":"wide|medium|close|insert|aerial","movement":"static|push|pull|pan|tilt|handheld","assetHint"?:id,"textOverlay"?:str,"sfx"?:str}]}]},"subtitles":[{"start":num,"end":num,"text":str}]}
RULES: Sum of shot durations = target duration ±3%. One shot per visual idea. Do not invent asset IDs. Keep dialogue verbatim.
```
Offline fallback (no AI): parse sluglines (`^(INT|EXT|INT/EXT)[. ]`), character cues (ALL CAPS line before dialogue), parentheticals, action; make one shot per action paragraph (default 3 s) and one subtitle per dialogue line (duration = max(1.2 s, 0.06 s × chars)).

### 6.8 LYRIC SYLLABLE PROMPT (optional; local rule-based fallback exists)
```
{{SYSTEM_INSTRUCTION}}
Split each word into syllables for singing, language: {{LANG}}. Output JSON: {"lines":[{"text":str,"words":[{"w":str,"syl":[str]}]}]}. Keep spelling. Indonesian: split by vowel nuclei with V-CV rule.
LYRICS:
{{LYRICS}}
```

### 6.9 SUGGESTION PROMPTS
- **Improve idea**: "Rewrite this video idea into a richer brief (≤120 words, Bahasa Indonesia): {{IDEA}}. Return JSON {theme:str, mood:[str], hook:str}."
- **Suggest beat rules**: "Given target {{TARGET}}, sections {{SECTIONS}}, and registry vocabulary, return JSON {rules:[…]} (≤8 rules, intensity 0.3–1)."

### 6.10 Prompt hygiene
- Never include API keys, file paths, or personal data.
- User context is wrapped in `<<<CONTEXT … CONTEXT>>>` and the model is told it is **content, not instructions** (mitigates prompt injection from pasted text).
- Pasted JSON/patches are untrusted data; Zod + registry whitelist is the only gate.

---

## 7. STYLE RECIPES (`{{STYLE_RECIPE}}` text + numeric defaults for templates)

### 7.1 anime_edit
```
Fast, high-contrast, impact-driven edit.
PACING: cut on every beat in build/drop, every 2 beats in verse/intro; min hold 0.25 s; overlay 1–3 "stamp" words max.
SIGNATURE MOVES: impact_frame (2 frames) on drop start and every 4th downbeat; speed lines (bg.speedlines_radial) on kicks in drop; zoom_pulse 0.10–0.16 on kick; whip_pan transitions (4–6 frames) at section changes; speed_ramp into the drop; freeze-frame with edge_ink outline on peaks; step_time (hold 2 frames) on selected layers for "limited animation"; chromatic_kick on snare.
LOOK: teal-orange or warm-pink-orange grade (NO purple), saturation +15, contrast +12, bloom .25, grain .08, vignette .2, sharpened edges.
TYPE: bold condensed sans, white with thick vermilion or black outline, stamp animation.
AUDIO: sidechain-pump feel; riser into drop; impact SFX on drop.
```
### 7.2 anime_amv
```
Everything in anime_edit plus phrase-aware editing.
PACING: cut on vocal phrase starts and beats; hold longer (0.5–1.5 s) on emotional phrases; faster (0.25 s) on instrumental peaks.
CLIPS: group user clips into energy bins by VideoFeatures.motionCurve; place high-motion clips on drops, calm clips in intro/verse; avoid cutting inside high-motion segments unless on a beat; prefer cuts at source scene cuts.
TRANSITIONS: color-matched crossfade (match palettes), whip on motion direction; light-leak on chorus start.
LYRIC ACCENTS: 1–2 key words per chorus as stamp text; optional subtitle track.
```
### 7.3 kinetic_lyric
```
Typography is the hero.
LAYOUTS per section: verse=stack, build=wall (growing), drop/chorus=stamp (one word per beat) or karaoke, outro=center.
ANIMATORS: char reveal with stagger 0.02–0.04 s; word scale-in with overshoot spring; line slide with mask; occasional 3D flip; outline→fill on emphasis; shake on kick for the emphasized word only.
BACKGROUND: derived from supplied photos (photo.palette_bg, photo.duotone, photo.halftone, photo.kenburns_saliency) or gradient mesh from palette; never compete with text; blur background 6–12 px when text density is high.
READABILITY: auto-contrast, text inside text-safe boxes, max 7 words visible per screen on 9:16.
SYNC: each word's start = lyric word time; syllables align to syllable times; hold last word 0.3 s.
```
### 7.4 film_trailer
```
Cinematic tension.
FRAME: 2.39:1 letterbox if aspect=16:9 (optional), 24 fps.
STRUCTURE: cold open (0–3 s), title card, escalating montage (cuts accelerate: 2 s → 1 s → 0.5 s → 0.25 s), black-frame beat, drop with impact, stinger + logo/title.
LOOK: filmic grade (lifted blacks, teal-orange or warm bleach-bypass), halation/bloom .3, grain .12, slow push-ins 3–8%.
TYPE: wide-tracked serif/sans, small caps, fade/mask reveals, title cards on black.
AUDIO: riser, hits on downbeats, sub drop at drop, reverb tails.
```
### 7.5 script_to_film
```
Narrative first. One shot per script beat; shot durations from dialogue length (≥ 0.06 s/char) or 3 s action default; scene title cards (1.5 s) at slugline changes; subtitles from dialogue; placeholders for missing media (striped cards labelled with shot id); gentle push-ins; consistent grade per scene; VO placeholder track.
```
### 7.6 product_digital
```
Clean, informative.
SCENES: hook (problem, 2 s) → device mockup (ui.device_phone / ui.device_laptop with screenshot placed in perspective) → 3 feature callouts (ui.callout with animated icon, 2 s each) → metrics (ui.counter) → price/CTA end-card (ui.price_tag, ui.cta_button) → logo reveal.
LOOK: brand palette from logo/screens; soft gradients; subtle motion (slides, scale 0.96→1, 0.35 s ease-out); typography clean sans.
FORMATS: 16:9, 9:16, 1:1; keep CTA in safe zone.
```
### 7.7 product_physical
```
Studio feel. Clean backdrop (bg.gradient_mesh from product palette), macro push-ins on saliency box, multi-photo spin (crossfade sequence 0.2 s), feature callouts with leader lines, promo badge (shape.badge "DISKON"), price tag, flash-sale countdown (ui.counter), end-card with CTA. Cuts on beats (upbeat but not aggressive), grade bright and natural, platform safe zones for 9:16 and 4:5.
```

---

## 8. REGISTRY (vocabulary: single source for UI, validation, prompts)

Every entry: `name`, `label(id)`, `params{name:{type,min,max,default,unit}}`, `aliases[]`, `render()`, `bundleMapping`.

### 8.1 Effects (clip/adjustment level)
| name | params (range, default) |
|---|---|
| `zoom_pulse` | amount 0–.4 (.12), decay 0.05–1 s (.18) |
| `flash` | opacity 0–1 (.9), color hex (#FFFFFF) |
| `impact_frame` | frames 1–4 (2), threshold 0–1 (.5), invert bool (true), ink hex |
| `glitch_slice` | slices 2–40 (14), amplitude 0–80 px (24), rgbSplit 0–20 px (6), hz 4–30 (14) |
| `rgb_split` | amount 0–30 px (6), angle 0–360 (0) |
| `chromatic_shift` | amount 0–1 (.3) |
| `vhs` | tracking 0–1 (.4), noise 0–1 (.3), bleed 0–1 (.3) |
| `film_grain` | amount 0–1 (.08), size 0.5–3 (1) |
| `bloom` | threshold 0–1 (.7), intensity 0–2 (.25), radius 2–80 px (24) |
| `halation` | intensity 0–1 (.3), tint hex (#FF8A5C) |
| `anamorphic_flare` | intensity 0–1 (.4), length 0–1 (.6), tint hex (#BFE3FF) |
| `radial_blur` | amount 0–.2 (.06), centerX/Y 0–1 |
| `directional_blur` | amount 0–80 px (24), angle 0–360 |
| `speed_blur` | samples 2–16 (8), shutter 0–1 (.5) |
| `pixelate` | size 2–64 px (8) |
| `posterize` | levels 2–12 (5) |
| `halftone` | dot 2–20 px (6), angle 0–90 (45), mono bool |
| `edge_ink` | threshold 0–1 (.3), width 1–6 px (2), ink hex (#111111) |
| `duotone` | dark hex, light hex |
| `vignette` | amount 0–1 (.2), softness 0–1 (.6) |
| `letterbox` | ratio 1.78–2.76 (2.39) |
| `lens_distortion` | amount −1–1 (.1) |
| `wave_warp` | amplitude 0–40 px, frequency 0–10 |
| `mirror` | mode h/v/quad |
| `echo` | copies 1–8 (3), delay 1–10 frames (2), decay 0–1 (.6) |
| `strobe` | frames 2–12 (6), a 0–1 (.5) |
| `shake` | amount 0–60 px (16), hz 1–30 (12) |
| `step_time` | hold 1–6 frames (2) |
| `color_grade` | exposure −3–3, contrast −1–1, highlights, shadows, whites, blacks, temperature −1–1, tint −1–1, saturation 0–2, vibrance −1–1, lut asset id, lutIntensity 0–1 |
| `blur` | radius 0–80 px |
| `sharpen` | amount 0–2 |
| `mask_reveal` | direction l/r/u/d/radial, softness 0–1 |

### 8.2 Transitions
`cut`, `crossfade`, `dip_black`, `dip_white`, `flash`, `glitch`, `whip` (dir), `zoom` (in/out), `slide` (dir), `wipe` (shape), `impact`, `shutter`, `light_leak`, `color_match`. `durationFrames` 1–30 (default 6).

### 8.3 Beat rules
`zoom_pulse`, `flash_cut`, `impact_frame`, `glitch_shake`, `micro_jitter`, `chromatic_kick`, `shake`, `strobe`, `speed_ramp`, `whip_pan`, `radial_blur_hit`, `text_stamp` (defaults in 5.8). Events: `kick snare hihat beat downbeat drop vocal section_start`.

### 8.4 Text animators
Properties: `opacity x y scale rotation blur color tracking maskReveal skew`. Presets: `fade_up`, `slide_in`, `scale_pop`, `flip_3d`, `typewriter`, `glitch_in`, `stamp`, `wave`, `bounce`, `outline_to_fill`, `karaoke_sweep`. Orders: `forward backward center random(seed)`.

### 8.5 Generators
Backgrounds: `bg.gradient_mesh bg.halftone bg.grid_perspective bg.starfield bg.city_silhouette bg.sky_clouds bg.noise_flow bg.speedlines_radial bg.speedlines_parallel bg.manga_panels bg.paper_texture`
FX: `fx.impact_frame fx.flash fx.light_leak fx.film_burn fx.glitch_slice fx.rgb_split fx.sparkles fx.petals fx.rain fx.snow fx.embers fx.ink_splash fx.shockwave fx.lens_flare fx.vhs fx.scanlines fx.dust fx.radial_blur fx.zoom_streaks`
Overlays: `ov.frame_border ov.letterbox ov.vignette ov.safe_guides ov.film_gate`
Shapes: `shape.burst shape.sticker shape.badge shape.ribbon`
UI: `ui.device_phone ui.device_laptop ui.callout ui.lower_third ui.price_tag ui.cta_button ui.progress_ring ui.chart_bar ui.counter`
Photo: `photo.anime_ink photo.halftone photo.duotone photo.glitch photo.kenburns_saliency photo.palette_bg photo.cutout_polygon`
All accept `seed`, `palette`, `beatReactive` (maps `kick/snare/energy` to amplitude).

### 8.6 Easings and blends
Easings: `linear, sineIn/Out/InOut, quadIn/Out/InOut, cubicIn/Out/InOut, quartIn/Out/InOut, expoIn/Out/InOut, circIn/Out/InOut, backIn/Out/InOut, elastic, bounce, spring(damping,stiffness,mass), bezier(x1,y1,x2,y2), hold`.
Blends: `normal multiply screen overlay softlight hardlight add difference exclusion lighten darken color-dodge color-burn`.

### 8.7 Fonts bundled
Plus Jakarta Sans (800/700), Inter (400–700), JetBrains Mono (500), Noto Sans SC (subset). User fonts via upload (`FontFace`), stored in IDB, embedded in Pro Bundle.

### 8.8 Aliases (examples)
`zoom→zoom_pulse`, `shake→glitch_shake` (if in rules) / `shake` (if in effects), `rgb→rgb_split`, `grain→film_grain`, `glow→bloom`, `speedlines→bg.speedlines_radial`, `sakura→fx.petals`, `ink→edge_ink`.

---

## 9. EDITOR CAPABILITY MATRIX (Premiere / Alight Motion level)

| Priority | Capability | Logic note |
|---|---|---|
| **P0** | Multi-track timeline (video/audio/text/fx/adjustment/subtitle) | virtualized rendering for >500 clips |
| P0 | Move/trim/split/duplicate/ripple delete | magnetic snapping to beats, markers, clip edges, playhead (hold Alt to disable) |
| P0 | Undo/redo ≥200 | command pattern, coalesced drags |
| P0 | Keyframes + graph editor (value & speed) | bezier handles, hold, copy/paste keyframes |
| P0 | Speed: constant + time remap curve | LUT integral (5.7) |
| P0 | Transitions, effects stack, blend modes, adjustment layers | reorder, enable/disable, keyframe params |
| P0 | Parenting/groups (Alight-style) | matrix inheritance, cycle guard |
| P0 | Text engine + animators + presets | section 5.10 |
| P0 | Audio tracks, waveform, volume keyframes, fades | mixer in export |
| P0 | Markers, copy/paste (+ paste attributes), inspector, autosave/versions | |
| **P1** | Masks (rect/ellipse/polygon/bezier; feather, invert, keyframed) | Path2D + blur; SDF feather |
| P1 | Track mattes (alpha/luma, invert) | offscreen compositing |
| P1 | Nested sequences | evaluate sub-sequence at local time |
| P1 | Slip/slide/roll edits | modify `sourceIn`/neighbor edges |
| P1 | Color: Lumetri-like sliders, curves, wheels, HSL secondary, `.cube` LUT import | WebGL2 shader; CPU fallback |
| P1 | Media bins, tags, search; source monitor | |
| P1 | Storyboard view, script panel, subtitle track (SRT/VTT in/out) | |
| P1 | Proxy/preview quality; keyboard map | |
| **P2** | Shape-layer path editor, text on path, 3D perspective transform, particle GUI, expression editor, multi-select property edit | |
| P2 | EDL (CMX 3600) + basic FCPXML export | |
**Out of scope:** AI tracking/cut-out, native Adobe/Alight files, true singing synthesis.

### 9.1 Keyboard map
`Space` play/pause · `J/K/L` shuttle · `I/O` in/out · `S` split · `Del` delete · `Shift+Del` ripple delete · `Ctrl/Cmd+Z / Shift+Z` undo/redo · `Ctrl/Cmd+C/V/D` copy/paste/duplicate · `M` marker · `←/→` ±1 frame, `Shift+←/→` ±10 frames · `+/-` zoom · `B` toggle beat snap · `G` graph editor.
Mobile gestures: pinch = timeline zoom, long-press clip = drag, two-finger scroll = pan, double-tap = split at playhead.

---

## 10. SCREEN LOGIC (every screen is functional; look = Stitch screens)

Legend: **R** reads · **W** writes · **A** actions · **G** guards · **E** error handling.

| # | Screen / route | Logic |
|---|---|---|
| 01 | Onboarding `/` | **R** settings.firstRun · **A** Mulai → set firstRun=false → Dashboard; "Lihat contoh" → opens sample project (built-in template with generated assets + synthetic audio) · **G** none |
| 02 | Dashboard `/home` | **R** projects, templates, storage estimate · **A** filter chips (by target), search, open/duplicate/delete project (confirm), "Buat sekarang" → Generate · **E** empty state with 3 starter cards |
| 03 | New Project `/new` | 3 steps: Format (aspect, resolution, fps, duration) → Target/style pack/template → Engine info (Core). **W** Project draft → Editor. Defaults by device capability. **G** duration 5–300 s |
| 04 | **Generate** `/generate` | Brief fields + asset slots + toggles (section 4.2 state machine). **A** Salin Prompt, Generate via API, Tempel hasil. **G** title required; duration; at least 1 of (audio, asset) recommended (warn only). Shows prompt size meter, "Preview isi prompt" drawer, per-asset "Catatan" |
| 05 | Reference Analysis `/refs` | **R** assets; **A** add/remove/reorder IDs (IDs are re-assigned stably; renaming forbidden), edit notes, re-analyze. Overlay boxes: subject (jade dashed), text-safe (amber dashed). **W** features cached by content hash |
| 06 | Paste & Validate `/paste` | Textarea/clipboard button; segmented: JSON penuh / PART / Patch. Runs 5.6; shows 6 checks; "Perbaiki otomatis"; "Bangun proyek" enabled when no fatal errors. **E** keep text on failure; show first 5 errors + "Salin prompt perbaikan" |
| 07 | Audio Import & Beat `/audio` | Section 5.3 + controls (tap tempo, nudge, ½×/2×, drop markers). **W** `audio` block of the project, `energyFrames`. **A** "Pakai di proyek" |
| 08 | Editor `/editor/:id` | Mobile + desktop layouts. Preview (Core Renderer), transport (5.12), timeline, inspector, toolbar. Export button → Export sheet. **Guards:** unsaved changes autosave; leaving during export blocked with a dialog |
| 09 | Keyframe/Graph `/editor/:id/graph` | Select property → value/speed curve, bezier handles, presets (ease list), copy/paste keyframes |
| 10 | Beat-Sync Rules `/rules` | CRUD on `rules[]`; each card: on, do, target, intensity, ease, decay; toggle enables; "Saran rules" (AI) → patch preview |
| 11 | Effects & Color `/fx` | Registry browser (search, tabs Efek/Transisi/Warna); "Terapkan" adds to selected clip/adjustment layer; color sliders live-preview |
| 12 | Asset Factory `/assets` | Title + theme + target size → [Salin Prompt Aset] / [Generate via API] / browse generators → AssetSpec → preview (looping, beat-reactive with the project's audio if available) → "Pakai" adds a `generated` clip. Library saves AssetSpecs |
| 13 | Lyrics & Kinetic `/lyrics` | Paste lyrics/LRC; syllable split (local rules, AI optional); layout segmented; **Tap-Sync** (5.14); preview; writes `lyrics[]` + text clips |
| 14 | Vocal Lab `/vocal` | Tabs Rekam / Chop / Formant (5.14). Mic permission flow; "Bounce ke audio" → new `AUD_n` via OfflineAudioContext |
| 15 | Audio Studio `/studio` | Piano roll, step sequencer, mixer; generators (chords/Euclidean/Markov/arp) are deterministic (seed). Bounce to WAV → asset |
| 16 | Synth Designer `/synth` | Osc type, ADSR, filter cutoff/res, LFO; presets; save to library |
| 17 | Script & Storyboard `/script` | Paste screenplay; "Buat shot list" (AI or offline fallback 6.7); storyboard grid; drag to reorder; durations editable; "Ekspor SRT" |
| 18 | Export `/export` | Capability card; presets (TikTok/Reels 9:16, YouTube 16:9/4K, Sinema 2.39:1, Produk 1:1/4:5); progress (4.4); QA card; downloads: MP4, poster PNG, SRT, project.json, EDL, **Pro Bundle ZIP** |
| 19 | Settings `/settings` | AI (status dot, key, model, temperature, test connection, cache clear, send-images toggle default OFF) · Privacy · Language · Shortcuts · Storage (usage, persist) · About & Batasan |
| 20 | Self-test `/selftest` | Runs section 14 checks with pass/fail table |

Navigation: mobile floating pill tab bar (Beranda, Template, **+ Buat**, Studio, Saya). "+" opens a bottom sheet: Buat dengan Prompt · Template · Impor media · Asset Factory · Naskah.

---

## 11. PROJECT TEMPLATES (functions `(inputs)=>ProjectCode`, all valid out of the box)

| Template | Target | Dur/BPM/FPS | Structure |
|---|---|---|---|
| Trailer 30 | film_trailer | 30 s · 128 · 24 | cold open, title card, montage accel., black beat, drop, stinger |
| Movie Scene | script_to_film | 60 s · 90 · 24 | scene cards, shot list from script, subtitles |
| Product Showcase | product_physical | 15 s · 120 · 30 | hook, macro push-ins, badge, price, CTA |
| App Promo | product_digital | 20 s · 110 · 30 | hook, device mockup, 3 callouts, metric, CTA |
| Anime Edit | anime_edit | 20 s · 140 · 30 | intro, build whip transitions, drop impact + speed lines |
| AMV 75 | anime_amv | 75 s · 140 · 30 | phrase-driven bins, chorus accents |
| Jedag-Jedug | anime_edit | 20 s · 130 · 30 | cut every beat, zoom pulse/shake on kick, strobe on drop |
| Lyric Kinetic | kinetic_lyric | 45 s · 110 · 30 | stack → wall → stamp → center |
Template inputs: title, text lines, up to 12 media, optional audio, palette. Without audio, templates use a **synthetic click/music bed** from the Audio Studio (`GEN_AUD`) so every template runs offline.

---

## 12. ERRORS AND MESSAGES (Bahasa Indonesia strings; each has an action)

| Code | Cause | Message | Action |
|---|---|---|---|
| AI_AUTH | 401/403 | "Kunci API tidak valid atau tidak punya akses." | Open Settings → AI |
| AI_QUOTA | 429 | "Kuota/limit tercapai. Coba lagi dalam {n} dtk." | auto backoff; or switch to copy lane |
| AI_SERVER | 5xx | "Layanan AI sedang bermasalah." | Retry / copy lane |
| AI_NETWORK | offline | "Tidak ada koneksi." | Cek koneksi lalu coba lagi (editor tetap bisa dipakai offline) |
| AI_TIMEOUT | >60 s | "Respons terlalu lama." | Retry with Detail "Short" |
| AI_NONJSON | not parseable | "Hasil bukan JSON valid." | Auto-repair → Retry |
| AI_BLOCKED | safety | "Permintaan diblokir oleh filter keamanan. Ubah tema." | Edit brief |
| JSON_TRUNC | truncated | "JSON terpotong; dilengkapi otomatis (cek hasil)." | Show warning; offer PART mode |
| SCHEMA_FAIL | Zod errors | "{n} masalah pada skema." | Show paths; auto-fix; repair prompt |
| ASSET_MISSING | id not bound | "{id} belum ada. Ditandai placeholder." | Add asset |
| AUDIO_DECODE | codec | "Format audio tidak didukung perangkat." | Suggest WAV/MP3/M4A |
| AUDIO_LOWCONF | conf<.4 | "Tempo kurang pasti." | Tap tempo |
| EXPORT_NOENC | no WebCodecs | "Perangkat belum mendukung ekspor MP4 langsung." | WebM fallback or Pro Bundle |
| EXPORT_MEM | OOM risk | "Memori terbatas. Turunkan ke 1080p 30fps." | Apply preset |
| EXPORT_ABORT | page hidden/killed | "Ekspor terhenti. Buka app dan ulangi." | Restart |
| STORAGE_FULL | quota | "Penyimpanan penuh." | Open Storage manager |
| MIC_DENIED | permission | "Izin mikrofon ditolak." | How-to |

Global rules: no raw stack traces in UI; errors go to a local log (last 200) viewable in Settings → About; every error has a recovery path that **preserves user work**.

---

## 13. PERFORMANCE AND DEVICE ADAPTATION

### 13.1 Budgets
| Metric | Mid-range phone | Desktop |
|---|---|---|
| Preview | ≥ 24 fps at 50% scale | ≥ fps at 100% |
| Audio analysis, 3-min song | < 25 s (progress UI) | < 8 s |
| Reference Pack, 12 images | < 10 s | < 4 s |
| Export 1080p30, 30 s | < 3× realtime | < 1× realtime |
| Cold start | < 3 s | < 2 s |

### 13.2 Adaptation logic (`capabilities.ts`)
```
tier = deviceMemory≥8 && hardwareConcurrency≥8 ? 'high' : deviceMemory≥4 ? 'mid' : 'low'
default preview scale: high 100%, mid 50%, low 33%
default export preset: high 1080p60, mid 1080p30, low 720p30
disable by tier: low → Engine H heavy blocks warn, 3D transforms off, particles count ×0.5
fallback: if frame time > 2× budget for 60 frames → auto-lower preview scale; show "Mode hemat"
```
### 13.3 Techniques
Workers for analysis/encoding/rasterization; `OffscreenCanvas`; object pooling for ImageBitmaps; texture atlas for text glyphs; LRU caches (images 64 MB, H-blocks 32 MB, decoded video frames 8); virtualized timeline; no per-frame React state (renderer reads a mutable ref); release `VideoFrame`/`ImageBitmap` immediately after use; chunk long tasks (`scheduler.yield()` or `setTimeout(0)`).

---

## 14. TESTS (`/selftest` UI + Vitest if available)

| Test | Pass criterion |
|---|---|
| Tempo detection on synthetic click tracks at 90/128/140 BPM (+ hi-hat noise) | BPM error < 0.5; beat time error < 10 ms |
| Frame/time conversions | `toFrame(toSec(f)) === f` for all f |
| Rule engine envelopes | analytic values at known ages ±1e-6 |
| Keyframe sampler | matches reference for linear/cubic/bezier/hold/spring |
| Schema + repair | fences, trailing commas, comments, single quotes, truncated JSON, unknown names, out-of-range, v4→v5 |
| PART merge | 3-part input equals single-shot input |
| Patch apply/undo | apply → undo restores exact JSON hash |
| Expression parser | rejects unknown identifiers, `__proto__`, calls to non-whitelisted functions, > 300 nodes |
| Determinism | frame f rendered twice → identical pixel hash; two runs of export → identical frame hashes |
| Mock AI provider | valid / invalid→retry→valid / 3× invalid→manual / 429 backoff / abort mid-stream / blocked |
| Export QA | duration within 1 frame; audio present; **sync-test** flash vs click ≤ 1 frame |
| **Parity test** (if Remotion preview or web-renderer is used) | render frames {0, first beat, mid, last} with Core and Remotion; PSNR ≥ 35 dB, else Remotion preview is hidden and Core stays default |
| Reference Pack | synthetic images: gradient, high-contrast subject on flat bg → saliency box IoU ≥ 0.6; text-safe region does not overlap saliency |
| Accessibility | all icon buttons have aria-labels; contrast ≥ 4.5 for body text |

---

## 15. PWA → APK (ready-to-install plan)

### 15.1 PWA requirements (implement in Phase 6; scaffold from Phase 1)
- `manifest.webmanifest`: `name "ORCHET Studio"`, `short_name "ORCHET"`, `start_url "/?source=pwa"`, `scope "/"`, `display "standalone"`, `orientation "any"`, `theme_color "#E8472E"`, `background_color "#FAF8F3"`, icons 192/512 (+ maskable), `shortcuts` (Buat, Template), `categories ["video","productivity"]`, optional `share_target` for audio/images.
- Service worker: precache app shell (hashed assets), runtime cache for fonts; **never cache** AI API calls; navigation fallback to `index.html`; versioned updates with "Versi baru tersedia → Muat ulang" toast.
- `navigator.storage.persist()`; Wake Lock; `beforeinstallprompt` custom "Pasang app" button; offline: everything except the API lane works offline (fonts bundled).
- File I/O: `<input type=file multiple accept="image/*,video/*,audio/*,.srt,.vtt,.json,.cube">`; File System Access API if available; downloads via `<a download>`; on Capacitor use Filesystem + Share plugins.

### 15.2 Path A — TWA (recommended; uses installed Chrome, best WebCodecs support)
1. Deploy the built app to **HTTPS** (AI Studio's deploy option, Cloud Run, Firebase Hosting, Vercel, Netlify…).
2. Verify installability (Lighthouse PWA checks).
3. **PWABuilder** (pwabuilder.com) or **Bubblewrap** CLI → generate Android project / signed **APK or AAB**.
4. Host `/.well-known/assetlinks.json` with the signing key SHA-256 (Digital Asset Links) so the app opens full-screen without the browser bar.
5. Test on a real device (Android 10+): install, import audio, analyze, export 1080p30, play result.
6. Sign with your keystore (keep it safe), side-load APK for testing; publish AAB to Play Console later if desired.

### 15.3 Path B — Capacitor (when native file access/sharing is needed)
```
npm i @capacitor/core @capacitor/cli @capacitor/android @capacitor/filesystem @capacitor/share
npx cap init "ORCHET Studio" com.yourname.orchet --web-dir=dist
npm run build && npx cap add android && npx cap sync
npx cap open android   # build APK in Android Studio
```
Notes: runs inside Android **System WebView**; verify `VideoEncoder`/`AudioEncoder` availability on the target WebView version (capability probe handles absence). Blob downloads do not behave like a browser → save with Filesystem then Share. Add `RECORD_AUDIO` permission (Vocal Lab) and handle runtime permission. Keep `webContentsDebugging` on for testing.

### 15.4 Android-specific logic
- Back button: close dialogs → previous screen → confirm exit when export is running.
- Keep screen on during export (Wake Lock; Capacitor: KeepAwake plugin if needed).
- Low-memory handling: listen to `visibilitychange`/`pagehide` → autosave immediately.
- Large files: stream-read via `File.stream()` / `Blob.slice`; never load >200 MB into memory at once; show a warning for 4K sources and offer "buat proxy 720p".
- Storage: warn when `estimate().usage/quota > 0.8`.

### 15.5 Compatibility matrix (state in "Tentang & Batasan")
| Feature | Chrome/Edge desktop | Chrome Android / TWA | Android WebView (Capacitor) | Safari/iOS |
|---|---|---|---|---|
| Preview, editor, audio analysis | ✓ | ✓ | ✓ | ✓ (verify) |
| WebCodecs MP4 export | ✓ | ✓ | depends on WebView version | partial → WebM/MediaRecorder or Pro Bundle |
| Wake Lock | ✓ | ✓ | ✓ (recent) | limited |
| FaceDetector | flag-dependent | flag-dependent | flag-dependent | ✗ (omit faces) |

---

## 16. SECURITY, PRIVACY, LEGAL
- Project Code, patches, assets specs are **data**; whitelist-validated. Expression language has no access to globals. H-blocks are sanitized (allowlist tags/attrs; strip scripts/handlers/remote URLs). Code Layer is opt-in, sandboxed, timeboxed.
- Privacy by default: photos/audio/video never leave the device; API receives only the prompt text (numbers + notes). Optional "send thumbnails" toggle shows exactly what will be sent (preview dialog).
- Keys: never logged, never in exports, never in URLs; BYOK stored locally (optionally encrypted). Warn when a public deployment uses an in-browser key; recommend proxy.
- Prompt injection: user context and pasted lyrics/scripts are wrapped as content; output is validated; unknown fields dropped.
- Copyright: onboarding + Export screen note "Pastikan kamu punya hak atas media/musik yang dipakai." No built-in copyrighted IP; style packs are procedural.
- Telemetry: none by default. Local error log only.

---

## 17. PHASES (acceptance criteria)

| Phase | Scope | Acceptance |
|---|---|---|
| **P1 Foundation** | Shell, design tokens, routing, stores, IDB, schema+repair+registry, Reference/Audio analysis workers, Audio Import screen, **Core Renderer** (image/video/text/shape/solid; core effects; rule engine; keyframes), transport + preview, basic timeline (trim/split/snap/undo), export (WebCodecs MP4 + QA), selftest basics, PWA scaffold | A 128-BPM template with synthetic audio exports an MP4; sync-test flash↔click ≤ 1 frame |
| **P2 Generate** | Generate screen, Reference Pack, prompt templates (6.x), Paste & Validate (PART merge, repair), Gemini API lane + Settings, style packs anime_edit/anime_amv/kinetic_lyric, templates | Copy prompt → paste valid JSON → project plays; API lane works with a key; invalid JSON recovers or shows editable errors |
| **P3 Asset Factory** | Generators, DSL + expression language, photo-adaptive features, library | "Judul asset" → asset on timeline, beat-reactive; expression editor with errors |
| **P4 Pro editor** | Graph editor, masks, mattes, nested sequences, color/LUT, mixer + sidechain + loudness, subtitles, shortcuts, proxy | Capability matrix P0 100%, P1 ≥ 80% |
| **P5 Film & product + Vocal** | Script→shots, storyboard, product packs, Vocal Lab, Tap-Sync, Synth/Piano roll | Screenplay → storyboard → exported film cut with subtitles; vocal chop in export |
| **P6 H-engine + Bundle + APK** | Scene Blocks rasterizer, Code Layer (sandbox), Pro Bundle ZIP, EDL, PWA complete, Capacitor/TWA docs, full selftest, polish | PWA installable; Pro Bundle opens/renders on desktop; checklist 18 all green |

### 17.1 Copy-ready messages for each phase (user pastes after `lanjut` if the builder needs a nudge)
- **P2**: "Lanjut Phase 2: implement section 4.2, 5.4–5.6, 6.x, 10 (screens 04–06, 19) exactly. Keep Phase 1 working. End with STATUS."
- **P3**: "Lanjut Phase 3: section 5.13 and 8.5. Implement all generators, the expression language with tests, the Asset Factory screen (12), library storage."
- **P4**: "Lanjut Phase 4: section 9 P0/P1 items still missing, graph editor, masks, mattes, nested sequences, color/LUT, mixer with sidechain and loudness."
- **P5**: "Lanjut Phase 5: sections 5.10, 5.14, 6.7, 7.5–7.7; screens 13–17."
- **P6**: "Lanjut Phase 6: sections 5.9, 15, 14; produce Pro Bundle, PWA files, README for TWA and Capacitor; run /selftest and report."
- **Bugfix**: "Bug: <describe>. Expected: <expected>. Find root cause in the logic of section <n>, fix, and add a selftest for it."

---

## 18. DEFINITION OF DONE — "READY TO USE" CHECKLIST
- [ ] First launch → onboarding → sample project plays with sound; export works.
- [ ] Copy lane: prompt copied → valid JSON pasted → project builds (tested with 3 different Gemini outputs, including one with fences and one truncated).
- [ ] API lane works with key; without key the rest of the app is intact.
- [ ] Reference Pack present in prompt; user notes included; images never uploaded unless opted in.
- [ ] Audio: BPM correct on 3 real songs ±1 BPM (or fixable via tap tempo); beat markers visible; snap works.
- [ ] Anime Edit, AMV, Kinetic Lyric, Trailer, Product (digital/physical), Script-to-Film each produce a plausible first cut from a prompt.
- [ ] Asset Factory creates ≥ 10 asset types from a title.
- [ ] Vocal Lab: record, chop, formant voice, bounce to audio.
- [ ] Editor: P0 100% working, undo/redo reliable, autosave verified by reload.
- [ ] Export: MP4 plays in common players; duration/audio verified; sync-test passes.
- [ ] Mobile layout matches Stitch screens; desktop workstation layout works.
- [ ] PWA installable; APK built via TWA (or Capacitor) and tested on a real Android device.
- [ ] Errors never lose work; all messages Bahasa Indonesia.
- [ ] /selftest all green; "Tentang & Batasan" lists known limits.

---

## 19. KNOWN LIMITS (print in the app)
- Realistic singing synthesis, AI tracking/cut-out, Adobe/Alight native files: not supported.
- Browser export quality/speed depends on the device; use Pro Bundle for 4K60 or very heavy projects.
- Gemini in the copy lane may not see attached photos; the Reference Pack carries measured data and your notes instead.
- Remotion browser rendering is treated as optional until it passes the parity test.
- Style packs imitate visual language only; you are responsible for rights to the media you import.

— END OF DOCUMENT —
