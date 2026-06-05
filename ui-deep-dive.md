# The `dev.perfetto.VideoFrames` UI plugin — a complete, annotated walkthrough

A line-by-line tour of the Perfetto UI plugin that turns `android.display.video`
trace data into a scrubbable, playable video. The goal: **someone who has never
touched Mithril, WebCodecs, video codecs, or the Perfetto UI can read and review
every file in detail.**

It's long on purpose. Every snippet is explained; every non-trivial algorithm is
derived from the problem it solves, with worked examples and diagrams. If you know
the stack, jump to the per-file sections and the Reviewer's guide (§10) — which
also lists **real bugs** the review surfaced.

**Contents**

- §1 What the plugin does · §2 Architecture
- §3 Background from zero: Mithril · browser APIs (WebCodecs, rAF) · video coding
  · the Perfetto plugin surface · the trace_processor surface
- §4 `index.ts` · §5 `video_frame_player.ts` (the engine) · §6 track + tooltip ·
  §7 details panel · §8 area-selection tab · §9 styles
- §10 Reviewer's guide: invariants, edge cases, **known bugs**

---

## 1. What the plugin does (the user's view)

Load a trace with `android.display.video` data and, per device display, you get:

1. A **timeline track** under a "Video Frames" group — one colored block per
   on-screen change.
2. **Hover** a block → a thumbnail of that exact frame.
3. **Click** a block → the bottom "Current Selection" panel shows it in a preview
   canvas, with **⏮ ⏯ ⏭** transport and a **speed** selector (0.1×–2×). Stepping
   and playback are timestamp-accurate — the video replays at the cadence the
   screen actually changed.
4. **Drag-select** a time range → an area-selection tab to play that window.
   (Caveat: this last one has bugs — see §8/§10.)

Everything is decoded in the browser, on demand. Nothing is decoded at load time;
nothing holds the whole video in memory.

---

## 2. Architecture

Six files. The crucial decision: **all stateful work — decoding, the canvas,
playback, cancellation — lives in one object, `VideoFramePlayer`, created once per
display.** The other files are thin "views" holding a reference to that shared
player.

```
                 ┌──────────────────────────────────────────────┐
                 │            VideoFramePlayer                    │  one per display
                 │  frames[]        currentIdx     playbackRate   │
                 │  canvas          token          playSession    │
                 │  ── decode · seek · play · paint · free ──     │
                 └───────▲───────────────▲───────────────▲────────┘
                         │ uses          │ uses          │ uses
        ┌────────────────┘      ┌────────┘       ┌───────┘
 ┌──────┴────────┐     ┌────────┴─────────┐   ┌──┴───────────────────┐
 │ track (§6)    │     │ details panel(§7)│   │ area-sel. tab (§8)   │
 │ slices +      │     │ canvas + ⏮⏯⏭ +   │   │ scope to a dragged   │
 │ hover preview │     │ speed             │   │ time range           │
 └───────────────┘     └──────────────────┘   └──────────────────────┘
 index.ts (§4): discovers displays → one player + track + tab each.
 styles.scss (§9): preview rescales to fit, never scrolls.
```

**Why one shared player** (this is *the* design idea — referenced throughout):
the preview `<canvas>` is a DOM node owned by the details panel. If each selection
rebuilt the panel, the canvas would be destroyed and recreated — detaching the
decoder's render target, killing playback, and flashing. Centralizing state lets
the canvas (and the decoder writing to it) survive whichever view is on screen.
§6 and §7 just point back here.

---

## 3. Background, taught from zero

Skip what you know.

### 3.1 Mithril (the UI framework)

Perfetto renders with **Mithril**, a small virtual-DOM library. Four ideas:

* **`m(tag, attrs, children)`** builds a virtual node. `m('div', {class:'x'}, 'hi')`
  ≈ `<div class="x">hi</div>`; `m(Button, {...})` renders a component. When reading
  this code, treat `m(...)` as **"render this."**
* **Components** are objects with a `view()` (± lifecycle hooks).
* **Lifecycle hooks** on a DOM vnode: `oncreate({dom})` fires when the real element
  is inserted; `onremove()` when it's about to be removed. The plugin uses them to
  bind/unbind the canvas.
* **`m.redraw()`** re-runs `view()` and **patches** the existing DOM — it diffs the
  new virtual tree against the old and touches only what changed, rather than
  rebuilding. The consequence that matters here:

  > **Identity ⇒ the DOM node is reused.** If `view()` returns the *same component
  > object* in the same position across redraws, Mithril patches that subtree in
  > place — the underlying `<canvas>` element is **not** recreated, so its pixels
  > and the decoder's binding survive. If instead it returned a *new* object each
  > time, Mithril would unmount the old DOM (running `onremove` → destroying the
  > canvas) and mount fresh (`oncreate`). The plugin deliberately returns the same
  > panel object (§6) to stay on the "patch in place" path. This is the whole
  > no-flicker story.

### 3.2 Browser APIs: WebCodecs and requestAnimationFrame

**`requestAnimationFrame(fn)` (rAF):** asks the browser to call `fn` once, just
before the next screen repaint (~60×/s). To run every frame you re-schedule inside
`fn`. The plugin uses it both as the paint loop's heartbeat and as a "yield until
next frame" await. (Backgrounded tabs throttle rAF — relevant in §5.11.)

**WebCodecs** is the codec engine. Four types:

* **`VideoDecoder`** — stateful, asynchronous.
  ```ts
  const decoder = new VideoDecoder({
    output: (frame: VideoFrame) => { /* a decoded frame arrived (async) */ },
    error:  (e) => console.warn('VideoFrames:', e),
  });
  decoder.configure({codec: 'avc1.42c00b', optimizeForLatency: true,
                     hardwareAcceleration: 'no-preference'});
  ```
  `configure(config)` sets the codec (`codec` = an RFC 6381 string like
  `"avc1.42c00b"` for H.264; `optimizeForLatency: true` emits ASAP, right for
  scrubbing). `decode(chunk)` queues an encoded chunk; outputs arrive **later**, on
  the callback, **in decode order**. `flush()` resolves once all queued frames are
  emitted (and *rejects* if the decoder was closed first — callers `.catch` it).
  `close()` frees it. `decodeQueueSize` = chunks queued but not yet decoded (the
  backpressure signal, §5.11). `state` ∈ `unconfigured|configured|closed`.
* **`EncodedVideoChunk`** — one encoded frame:
  `new EncodedVideoChunk({type:'key'|'delta', timestamp: ptsUs, data: bytes})`.
* **`VideoFrame`** — a decoded frame. **It holds GPU/native memory and you MUST
  `.close()` it.** Leaking stalls the decoder (the browser caps outstanding
  frames). *Every `VideoFrame` here is closed* — a core invariant (§10). Draw one
  with `ctx.drawImage(frame, 0, 0)`.
* Availability: WebCodecs is absent in old browsers / non-secure contexts; the
  plugin guards with `typeof VideoDecoder !== 'undefined'`.

### 3.3 Video coding: key frames, GOPs, SPS/PPS, Annex-B

A compressed video is not a sequence of full pictures:

* A **key frame** (I/IDR) is self-contained — decodable alone.
* A **delta frame** (P/B) stores only the *difference* from earlier frames. You
  cannot decode a delta cold; the decoder must first decode its **key frame** (and
  the deltas between).
* A key frame + its dependent deltas = a **GOP** (group of pictures).

```
 index:  0    1    2    3    4    5    6    7
 type:   K    Δ    Δ    K    Δ    Δ    Δ    K
         └──── GOP ────┘└────── GOP ───────┘
 To display frame 5 you decode 3 (its key), then 4, then 5.
```

* **SPS/PPS** = the **codec config** / **csd**: small headers (resolution, profile)
  the decoder needs *before* any frame. Here they're delivered **out-of-band** —
  "out-of-band" meaning sent once, separately, in their own row, not inline in
  every key frame.
* **Annex-B**: the byte format where NAL units are separated by start codes. Its
  useful property: you can **concatenate** Annex-B runs and the result is still
  valid — which is why the plugin glues the SPS/PPS bytes in front of the first
  frame (§5.6).
* **Decode order vs display order:** WebCodecs emits outputs in *decode* order. For
  B-frames decode order ≠ display order, which would break the plugin's
  "output *j* is frame *k+j*" indexing. This content is **I/P only** (the encoder
  is configured without B-frames), so decode order = display order and the indexing
  holds. (If B-frames were ever introduced, §5.6's indexing would need revisiting.)

### 3.4 The Perfetto UI plugin surface

A plugin is a class with an id and `onTraceLoad(ctx)`. The `ctx` (`Trace`) parts
used:

* `ctx.engine.query(sql)` → run SQL in trace_processor; iterate the result:
  `const it = res.iter({col: NUM, ...}); for (; it.valid(); it.next()) {...}`.
  Column types: `NUM`, `LONG` (→ `bigint`), `STR`, `STR_NULL`, `BLOB`.
* `ctx.tracks.registerTrack({uri, renderer})`; `new TrackNode({uri, name, ...})`;
  `group.addChildInOrder(node)`; `ctx.defaultWorkspace.addChildInOrder(group)`.
* `ctx.selection.selectTrackEvent(uri, id)` — programmatically select an event
  (moves the timeline cursor).
* `ctx.selection.registerAreaSelectionTab(tab)` — a tab shown on drag-select.
* A **details panel** has `async load(sel)` (called when an event is selected) and
  `render()` (the bottom pane).

> **Primer: `QuerySlot`.** A small Perfetto-UI helper for "run an async function,
> cache the result, re-render when it resolves." You call
> `slot.use({key, queryFn, retainOn})`: `queryFn` is the async work, `key`
> identifies the input (re-runs when the key changes), and the returned object's
> `.data` is the latest result (or undefined while pending). `retainOn: ['id']`
> means "while a new `id`'s result is still pending, keep showing the previous
> one." The tooltip uses it (§6).

### 3.5 The trace_processor surface this plugin consumes

Two things (produced by the importer; see the pipeline doc):

* **Table `__intrinsic_video_frames`** — one row per packet:
  `id, ts, display_id, display_name, codec_string, frame_number, codec,
  is_key_frame, pts_us, is_config`. One row per stream has `is_config = 1` (the
  SPS/PPS row); the rest are displayable frames. (`codec` exists in the schema but
  the UI doesn't read it.)
* **Function `__intrinsic_video_frame_au_data(id)`** — a row's compressed bytes
  (the `codec_config` or `au_data`) as a `BLOB`. This is how bytes are fetched on
  demand.

`ts` (boot-time ns) is the timeline + playback clock; `pts_us` is the codec's own
clock, used only as a chunk tag. Keep them distinct.

---

## 4. `index.ts` — discovery & wiring

One `onTraceLoad`. Find the streams:
```ts
const res = await ctx.engine.query(`
  SELECT display_id AS displayId, MAX(display_name) AS displayName
  FROM __intrinsic_video_frames GROUP BY display_id ORDER BY display_id`);
```
`MAX(display_name)` is deliberate: the name is set only on the config row and is
`NULL` elsewhere; grouping and taking `MAX` collapses each display's group to its
one non-NULL name.

Materialize, default missing names, bail if empty:
```ts
const it = res.iter({displayId: NUM, displayName: STR_NULL});
for (; it.valid(); it.next())
  streams.push({displayId: it.displayId,
                displayName: it.displayName ?? `Display ${it.displayId}`});
if (streams.length === 0) return;
```
Make a group node, then per display create the **one shared player** and wire the
track + area tab to it:
```ts
const group = new TrackNode({name: 'Video Frames', isSummary: true, sortOrder: -55});
for (const stream of streams) {
  const uri = `/video_frames/${stream.displayId}`;
  const player = new VideoFramePlayer(ctx, uri, stream.displayId);          // shared
  ctx.tracks.registerTrack({uri, renderer: createVideoFramesTrack(ctx, uri, id, player)});
  group.addChildInOrder(new TrackNode({uri, name: stream.displayName}));
  ctx.selection.registerAreaSelectionTab(
    new VideoFramesSelectionTab(ctx, uri, id, stream.displayName, player));
}
ctx.defaultWorkspace.addChildInOrder(group);
```
Each display gets an independent player (state isolation across displays). The
plugin isn't in `default_plugins.ts`; it auto-registers as a non-core plugin
(available on the plugins page, off by default).

---

## 5. `video_frame_player.ts` — the engine

~520 lines, all the hard logic.

### 5.1 State, data structures, and the public surface

A frame's metadata — **note it holds no encoded bytes, only the row `id`:**
```ts
export interface FrameInfo { id:number; ts:bigint; frameNumber:number;
                             isKey:boolean; ptsUs:number; }   // no bytes!
interface Setup       { codecString:string; config:Uint8Array; }    // RFC 6381 + SPS/PPS
interface QueuedFrame { idx:number; frame:VideoFrame; }             // decoded, awaiting paint
interface PlaySession { decoder:VideoDecoder; queue:QueuedFrame[]; }
```
Fields (abridged): `frames[]` (displayable, ts-ordered, no config row),
`currentIdx`, `playbackRate` (read live by the play loop), `errors[]`, plus
private `canvas?`, `token` (cancellation, §5.9), `playSession?`, and lazily-loaded
`setup?/configId?/codecString?`.

Three getters every view reads:
```ts
get webCodecsAvailable(): boolean { return typeof VideoDecoder !== 'undefined'; }
get playing(): boolean { return this.playSession !== undefined; }
get currentFrame(): FrameInfo | undefined { return this.frames[this.currentIdx]; }
```

**Public control methods (the surface the views call).** All small; each that
changes visible state also calls `m.redraw()`:
```ts
togglePlay(): void { this.playing ? this.stop() : this.play(); m.redraw(); }
setPlaybackRate(rate): void { this.playbackRate = rate; m.redraw(); }
play(): void { this.stop(); void this.runPlayLoop(++this.token, this.currentIdx); }
async seek(eventId): void { const i = this.frames.findIndex(f => f.id===eventId); if (i>=0) await this.seekToIndex(i); }
prev(): void { if (this.currentIdx > 0) this.selectAndSeek(this.currentIdx - 1); }
next(): void { if (this.currentIdx < this.frames.length-1) this.selectAndSeek(this.currentIdx + 1); }
private selectAndSeek(idx): void {                       // paint AND move cursor
  void this.seekToIndex(idx);
  this.trace.selection.selectTrackEvent(this.trackUri, this.frames[idx].id);
}
```
Note the difference, used later: **`seek(eventId)`** finds a frame by row id and
paints it *without* moving the cursor; **`selectAndSeek(idx)`** paints *and* moves
the cursor (used by ⏮/⏭).

### 5.2 Loading the frame index (`ensureFramesLoaded`)

Once (guarded). One query in `ts` order; split out the config row, remember
`codec_string`:
```ts
SELECT id, ts, frame_number AS frameNumber,
       COALESCE(is_key_frame,0) AS isKey, COALESCE(pts_us,0) AS ptsUs,
       COALESCE(is_config,0) AS isConfig, codec_string AS codecString
FROM __intrinsic_video_frames WHERE display_id = ${displayId} ORDER BY ts
```
```ts
if (it.codecString !== null) this.codecString = it.codecString;
if (it.isConfig) { this.configId = it.id; continue; }     // remember, don't list
this.frames.push({id, ts, frameNumber, isKey: it.isKey !== 0, ptsUs: Number(it.ptsUs)});
```
Then it populates `errors[]` (rendered as "Stream error" rows in the panel) from
per-stream health stats:
```ts
SELECT name FROM stats
WHERE name LIKE 'android_video_%' AND idx = ${displayId} AND value > 0
ORDER BY name
```
⚠️ **This query has a known bug** — see §10 (the importer now stores these as
single-value stats with `display_id` as an import-log arg, not the stat `idx`).

### 5.3 Fetching bytes on demand (`fetchAuData`)

By id, one round trip, re-ordered to the request (`IN` doesn't preserve order, and
decode order must match frame order):
```ts
SELECT id, __intrinsic_video_frame_au_data(id) AS data
FROM __intrinsic_video_frames WHERE id IN (${ids.join(',')})
...
const byId = new Map(); for (...) byId.set(it.id, it.data);
return ids.map(id => byId.get(id) ?? new Uint8Array(0));
```

### 5.4 Decoder setup (`loadSetup`)

SPS/PPS bytes (config row, fetched once) + `codec_string`, cached:
```ts
if (this.setup) return this.setup;
if (this.configId === undefined || this.codecString === undefined) return;
const [config] = await this.fetchAuData([this.configId]);
if (config.length === 0) return;
this.setup = {codecString: this.codecString, config}; return this.setup;
```

### 5.5 The GOP helper (`nearestKey`)

```ts
private nearestKey(idx): number { let k = idx; while (k>0 && !this.frames[k].isKey) k--; return k; }
```
`K Δ Δ K Δ Δ Δ` → `nearestKey(5)` walks 5→4→3 and returns 3.

### 5.6 The decode primitive (`decodeUpTo`) — the core algorithm

Everything that shows a frame goes through this. Decode the GOP prefix `[k..idx]`
with a one-shot decoder; return the frames + the key index `k`:
```ts
private async decodeUpTo(idx): Promise<{outs:VideoFrame[]; k:number} | undefined> {
  if (typeof VideoDecoder === 'undefined') return undefined;
  const setup = await this.loadSetup(); if (setup === undefined) return undefined;
  const k = this.nearestKey(idx);                 // 1. GOP start
  const range = this.frames.slice(k, idx + 1);    // 2. frames to decode
  const datas = await this.fetchAuData(range.map(f => f.id));   // 3. their bytes
  const outs: VideoFrame[] = [];
  const decoder = new VideoDecoder({              // 4. throwaway decoder
    output: f => outs.push(f), error: e => console.warn('VideoFrames:', e) });
  decoder.configure(decoderConfig(setup));
  for (let i = 0; i < range.length; i++)          // 5. feed key..target
    decoder.decode(chunkFor(setup, range[i], datas[i], i === 0));  // i===0 ⇒ prepend SPS/PPS
  await decoder.flush().catch(() => undefined);   // 6. wait for all outputs
  if (decoder.state !== 'closed') decoder.close();
  return {outs, k};                               // outs[j] is frame k+j
}
```
1. `k = nearestKey(idx)` — must start here. 2. `range` = exactly the needed frames.
3. fetch their bytes. 4. a fresh decoder whose `output` appends to `outs` (decode
order ⇒ `outs[j]` is frame `k+j`, valid because I/P only, §3.3). 5. decode each;
`i===0` flags the first chunk to prepend SPS/PPS. 6. `flush()` ⇒ `outs` is
complete; then `close()`. The caller finds its target at `outs[idx - k]`. Cost is
**O(GOP length)**, bounded by the key-frame interval — not O(stream).

**Why "pure" matters:** it writes *no* playback state (no `currentIdx`,
`playSession`, canvas), so the interactive-seek and hover-tooltip paths can both
call it, even concurrently, without interfering.

**`chunkFor` — gluing the out-of-band config on, once:**
```ts
function chunkFor(setup, frame, bytes, isFirst): EncodedVideoChunk {
  return new EncodedVideoChunk({ type: frame.isKey ? 'key' : 'delta', timestamp: frame.ptsUs,
    data: isFirst ? concat(setup.config, bytes) : bytes });   // SPS/PPS + frame, only first
}
```
Valid only because Annex-B concatenates (§3.3). `decoderConfig` returns
`{codec, optimizeForLatency:true, hardwareAcceleration:'no-preference'}`.

### 5.7 The byte → pixel step (`drawFrame`)

```ts
private drawFrame(frame): void {
  const c = this.canvas; if (!c) return;
  const w = frame.displayWidth || frame.codedWidth, h = frame.displayHeight || frame.codedHeight;
  if (w<=0 || h<=0) return;
  if (c.width !== w) c.width = w; if (c.height !== h) c.height = h;   // backing store = native px
  c.getContext('2d')?.drawImage(frame, 0, 0);                        // ← pixels
}
```
Backing store stays native resolution (sharp); CSS scales the *displayed* size
(§9).

### 5.8 Interactive seek (`seekToIndex`)

```ts
private async seekToIndex(idx): Promise<void> {
  if (idx<0 || idx>=this.frames.length) return;
  this.stop();                          // cancel in-flight (bumps token)
  const token = this.token;             // capture post-stop generation
  this.currentIdx = idx;
  const decoded = await this.decodeUpTo(idx);    // async
  if (decoded === undefined) return;
  const {outs, k} = decoded;
  if (token !== this.token) { for (const f of outs) f.close(); return; }   // stale → drop+free
  const target = outs[idx - k] ?? outs[outs.length - 1];
  if (target) this.drawFrame(target);
  for (const f of outs) f.close();      // free every decoded frame
  m.redraw();
}
```
The shape to internalize: **stop → capture token → await → re-check token → paint
→ close all.** The re-check is the cancellation pattern, next.

### 5.9 The cancellation pattern (`token`) — derived

**Problem:** decoding is async; users click fast. Click A then B before A finishes
→ A could paint over B, or leak. **Solution:** a single monotonically increasing
generation counter `token`. Operations that should cancel prior work increment it;
async operations capture the current value and, after every `await`, re-check —
bailing (and freeing frames) if it changed.

`stop()` is the canceller (and `play()`/`seekToIndex` call it first):
```ts
stop(): void {
  this.token++;                               // invalidate all in-flight work
  const s = this.playSession; if (!s) return;
  this.playSession = undefined;
  if (s.decoder.state !== 'closed') s.decoder.close();
  for (const f of s.queue) f.frame.close();   // free queued-but-unpainted frames
}
```
```
 click A → seekToIndex: stop() token→5, decodeUpTo(A) ─await─┐
 click B → seekToIndex: stop() token→6, decodeUpTo(B) ...    │
                                                             ▼
       A resolves: token 5 ≠ 6 → close A's frames, paint nothing
       B resolves: token matches → paint B
```
> **Why this is safe without locks:** JavaScript is single-threaded and runs each
> synchronous block to completion — nothing preempts you *between* the
> `if (token !== this.token)` check and the `drawFrame` that follows. State only
> changes across an `await`, which is exactly where the token is re-checked. So
> "check-then-act" is effectively atomic.

This gives the two invariants reviewers care about: **only the latest request
paints**, and **abandoned decodes free their frames** (§10).

### 5.10 The hover thumbnail (`decodeFrameImage`)

Same primitive as §5.8, but rendered to an *off-DOM* canvas and returned as a PNG
data URL — read-only, never touching the live preview or playback. The one novel
point is the `finally`, which closes every decoded frame on *every* early return:
```ts
const {outs, k} = (await this.decodeUpTo(idx))!;
try {
  const frame = outs[idx - k] ?? outs[outs.length - 1];
  ... draw onto document.createElement('canvas') ... return canvas.toDataURL('image/png');
} finally { for (const f of outs) f.close(); }
```
It doesn't use `token` (it's read-only); the `QuerySlot` caller (§6) handles
staleness.

### 5.11 Playback — the big algorithm

`togglePlay() → play() → runPlayLoop(++token, currentIdx)`. Three cooperating
pieces, all gated by `token`:
```ts
private async runPlayLoop(token, fromIdx) {
  const k = this.nearestKey(fromIdx);                    // must seed from the key
  const session = await this.openPlaySession(token, k);  if (!session) return;
  this.startPlaybackLoop(token, session, fromIdx);       // painter (rAF)
  await this.feedDecoder(token, session, k);             // producer (decode)
}
```

> **Why a second decode path at all?** Playback can't just call `decodeUpTo` per
> frame: that re-decodes the whole GOP prefix for *every* frame — O(GOP) work per
> frame, O(GOP·N) total. Instead playback opens **one continuous decoder** and
> streams the whole thing through it: O(N) total. That's the reason for all the
> extra machinery below.

**(a) `openPlaySession` — one long-lived decoder feeding a queue.** Decoded frames
are pushed onto a queue, each tagged with its **absolute** index:
```ts
let decoded = 0;                                   // n-th output is frame k+n
const decoder = new VideoDecoder({
  output: f => {
    if (token !== this.token) { f.close(); return; }    // stale → drop+free
    queue.push({idx: k + decoded++, frame: f});         // tag with absolute idx
  }, error: e => console.warn('VideoFrames:', e) });
decoder.configure(decoderConfig(setup));
const session = {decoder, queue}; this.playSession = session; return session;
```
Why count `decoded` separately from `queue.length`? **Production vs consumption:**
the painter `shift()`s frames off the queue concurrently, so `queue.length` (what's
*left*) can't tell you how many have been *produced*. `decoded` counts productions,
so each frame gets its true absolute index `k + decoded`.

**(b) `startPlaybackLoop` — the virtual clock and painter.**

> **The problem.** Frames carry trace timestamps (`ts`, ns since boot) but we paint
> in wall-clock time. We want replay at the *real cadence* — two changes 1 s apart
> then 3 s idle should pause 3 s. Fixed FPS would be wrong.
>
> **The idea.** Keep a **virtual clock in trace-time** — a running accumulator
> `playbackTs` (in ns) that we push forward each animation frame by the real time
> elapsed since the last frame (scaled by speed). On each tick, paint whichever
> frame is now "due" (`ts ≤ playbackTs`). `lastWallMs` remembers the wall-clock
> stamp of the previous tick so we can measure the delta.

```ts
let lastWallMs = 0, playbackTs = 0n, started = false;
const step = () => {
  if (token !== this.token) return;                 // cancelled → end loop
  // Seed frames: decoded only to prime the decoder (idx < fromIdx); drop, don't paint.
  // (e.g. play on frame 5 with GOP key at 3 ⇒ frames 3,4 are seed, fromIdx = 5)
  while (session.queue.length > 0 && session.queue[0].idx < fromIdx)
    session.queue.shift()!.frame.close();

  let due: QueuedFrame | undefined;
  if (!started) {                                   // first frame: paint now, anchor clock to its ts
    if (session.queue.length > 0) {
      due = session.queue.shift(); started = true;
      lastWallMs = performance.now(); playbackTs = this.frames[due!.idx].ts;
    }
  } else {
    const nowMs = performance.now();
    playbackTs += BigInt(Math.floor((nowMs - lastWallMs) * 1e6 * this.playbackRate));  // ms→ns × speed
    lastWallMs = nowMs;
    // Paint only the LATEST due frame; drop+free earlier due ones (catch-up after a stall).
    while (session.queue.length > 0 && this.frames[session.queue[0].idx].ts <= playbackTs) {
      if (due !== undefined) due.frame.close();
      due = session.queue.shift();
    }
  }
  if (due !== undefined) {
    this.drawFrame(due.frame); due.frame.close();
    if (due.idx !== this.currentIdx) {              // move cursor with playback
      this.currentIdx = due.idx;
      this.trace.selection.selectTrackEvent(this.trackUri, this.frames[due.idx].id);
      m.redraw();
    }
    if (due.idx >= this.frames.length - 1) { this.stop(); m.redraw(); return; }   // end of stream
  }
  requestAnimationFrame(step);
};
requestAnimationFrame(step);
```
Detail by detail:
* **`playbackTs`** is the accumulator (trace-ns); **`lastWallMs`** is the previous
  tick's wall time. `* 1e6` converts the ms delta to ns; `* this.playbackRate`
  scales it (read live ⇒ speed changes apply next tick).
* **The pause is emergent.** During a 3 s on-screen gap, no later frame's `ts` is
  ≤ `playbackTs`, so the inner `while` finds nothing, `due` stays `undefined`, and
  nothing repaints — the canvas keeps showing the last frame. *That* is how a 3 s
  gap becomes a 3 s hold; there's no explicit sleep.
* **"paint only the latest due"** (the loop closing the previous `due`): if a GOP
  decoded slowly or the tab was backgrounded, several frames can be due at once;
  we jump to the newest and free the skipped ones, so playback catches up instead
  of going slow-mo.
* **anchor:** setting `playbackTs = frames[firstPainted].ts` on the first frame
  makes the clock relative to the first frame actually shown, so startup decode
  latency doesn't eat real frames.
* **cursor sync:** when the painted frame changes, it moves the selection and
  redraws; the details panel's `load()` deliberately won't re-decode in response
  (§7), so no flicker.

**(c) `feedDecoder` — producer side, with backpressure.** Pull AU bytes in batches
and decode, without outrunning the decoder:
```ts
for (let base = k; base < this.frames.length; base += FETCH_BATCH /* 32 */) {
  if (token !== this.token) break;
  const end = Math.min(base + FETCH_BATCH, this.frames.length);
  const batch = this.frames.slice(base, end);
  const datas = await this.fetchAuData(batch.map(f => f.id));      // 32 AUs / query
  for (let i = 0; i < batch.length; i++) {
    if (!(await this.waitForDecoderCapacity(token, session.decoder))) return;
    session.decoder.decode(chunkFor(setup, batch[i], datas[i], base + i === k));
  }
}
await session.decoder.flush().catch(() => undefined);
```
Two memory bounds: **batched fetch** (`FETCH_BATCH = 32` ⇒ O(batch) encoded bytes
in flight, not O(stream)), and **decoder backpressure** — stall before queueing
more while the decoder is behind:
```ts
private async waitForDecoderCapacity(token, decoder): Promise<boolean> {
  while (decoder.decodeQueueSize > DECODER_BACKPRESSURE_LIMIT /* 32 */) {
    if (token !== this.token) return false;       // cancelled → caller bails
    await new Promise<void>(r => requestAnimationFrame(() => r()));   // yield a frame
  }
  return token === this.token;
}
```
So the feeder runs at most ~32 chunks ahead, yielding to the paint loop whenever
the decoder is saturated. The painter (`startPlaybackLoop`) and the feeder
(`feedDecoder`) run concurrently, sharing `session.queue`/`session.decoder` with
**no lock** — correctness rests entirely on single-threaded JS plus both gating on
the same `token` (§10).

### 5.12 Canvas attach/detach

```ts
attachCanvas(c): void {
  this.canvas = c;
  if (this.framesLoaded && !this.playing) void this.seekToIndex(this.currentIdx);  // repaint
}
detachCanvas(): void { this.canvas = undefined; this.stop(); }
```
`attachCanvas` repaints the current frame so navigating away and back isn't blank
— but only `if (!this.playing)`, so re-mounting mid-playback doesn't kick off a
competing seek. `detachCanvas` stops playback (no point decoding to a gone canvas).
⚠️ `this.canvas` is a **single field**; if two views bound a canvas to the same
player at once it would be a hazard (§10).

---

## 6. `video_frames_track.ts` — the timeline track + hover preview

`createVideoFramesTrack` builds a `SliceTrack` from a dataset query:
```ts
const src = `SELECT id, ts, -1 AS dur, 0 AS depth, 'Frame ' || frame_number AS name
  FROM __intrinsic_video_frames WHERE display_id = ${displayId} AND COALESCE(is_config,0) = 0`;
```
* **`dur = -1, depth = 0`**: an "incomplete" slice renders spanning to the next
  slice and fading out; `depth = 0` keeps them on one row. Visually: a colored
  block per frame that extends until the next change — like the Screenshots track.
* `is_config` excluded; `name = 'Frame N'` doubles as the color seed.

```ts
const imageSlot = new QuerySlot<string | undefined>();
const panel = new VideoFrameDetailsPanel(player);     // created ONCE (singleton)
return SliceTrack.create({
  trace, uri,
  dataset: new SourceDataset({schema: {id:NUM, ts:LONG, dur:LONG, name:STR, depth:NUM}, src}),
  detailsPanel: () => panel,                          // ← SAME object every call
  colorizer: (row) => materialColorScheme(row.name),
  tooltip: (data) => {
    const image = imageSlot.use({ key: {id: data.id}, retainOn: ['id'],
                                  queryFn: () => player.decodeFrameImage(data.id) });
    return image.data ? [m('img.pf-video-frame-tooltip__img', {src: image.data})] : 'Loading...';
  },
});
```
* **Singleton panel:** `detailsPanel: () => panel` returns the *same* object, so
  Mithril patches it in place across selections rather than remounting the canvas
  (the §2 / §3.1 mechanism). This is one half of no-flicker; the other half is
  §7's `load()` skip.
* **Tooltip via `QuerySlot`** (primer §3.4): caches per frame id; `retainOn:['id']`
  keeps the previous thumbnail up while the next decodes, so sweeping the cursor
  shows a smooth succession instead of blinking "Loading…".

---

## 7. `video_frame_details_panel.ts` — the panel & transport

**`load(sel)`** seeks the player to the selected frame, skipping redundant work:
```ts
async load(sel) {
  if (this.player.playing) return;                                    // playback drives itself
  await this.player.ensureFramesLoaded();
  if (this.player.frames[this.player.currentIdx]?.id === sel.eventId) return;  // already here
  await this.player.seek(sel.eventId);
}
```
Both early returns are the second half of no-flicker: don't fight the playback
loop, and don't re-decode when the player itself just moved the selection. The ⏭
flow: `next()` → `selectAndSeek` paints **and** moves the cursor → fires
`load(sel)` → `load` sees `currentIdx` already matches → no-op.

**`render()`** — a `DetailsShell` ("Video Frame") with a `GridLayout`: a details
tree (frame number, a `Timestamp` widget, one row per stream error) and a Preview
section. The canvas binds via the lifecycle hooks; if WebCodecs is missing, a hint
replaces it:
```ts
p.webCodecsAvailable
  ? m('canvas.pf-video-frame-preview', {
      oncreate: ({dom}) => p.attachCanvas(dom as HTMLCanvasElement),
      onremove: () => p.detachCanvas() })
  : m('span', 'Frame preview requires WebCodecs, ...')
```
**`renderControls()`** — the transport bar (note `compact: true` on each button;
prev/next disabled at the ends and while playing):
```ts
m(ButtonBar,
  m(Button, {icon:'skip_previous', compact:true, disabled: idx<=0 || p.playing,        onclick:()=>p.prev()}),
  m(Button, {icon: p.playing?'pause':'play_arrow', compact:true,
             intent: p.playing?Intent.Warning:Intent.Primary,                          onclick:()=>p.togglePlay()}),
  m(Button, {icon:'skip_next',     compact:true, disabled: idx>=total-1 || p.playing,   onclick:()=>p.next()}),
  m(Select, {title:'Playback speed', onchange:(e)=>p.setPlaybackRate(Number(e.target.value))},
    PLAYBACK_RATES.map(r => m('option', {value:r, selected: r===p.playbackRate}, `${r}x`))));  // [0.1,0.2,0.5,1,1.5,2]
```

---

## 8. `video_frames_selection_tab.ts` — area (range) selection

Shown when you drag-select a time range. It keeps its **own** id list (`rangeIds`)
and index (`idx`) over the subset, plus a `loading` flag, but reuses the shared
player. `render(selection)` acts only for its own track and re-queries only when
the range changes (keyed by `start-end`); a `loading`/empty guard suppresses the
tab until there's something to show:
```ts
if (!selection.trackUris.includes(this.trackUri)) return undefined;
const key = `${selection.start}-${selection.end}`;
if (key !== this.lastSelectionKey) { this.lastSelectionKey = key; this.player.stop(); void this.loadRange(selection); }
if (this.rangeIds.length === 0 && !this.loading) return undefined;   // nothing here
```
`loadRange` sets `loading`, queries the ids in `[start,end]`, seeks to the first;
`seekTo` maps a subset index to a global id and delegates to the player:
```ts
SELECT id FROM __intrinsic_video_frames
WHERE display_id=${displayId} AND COALESCE(is_config,0)=0 AND ts>=${start} AND ts<=${end} ORDER BY ts
...
private async seekTo(idx) { this.idx = idx; await this.player.ensureFramesLoaded();
                            await this.player.seek(this.rangeIds[idx]); }   // player.seek: paint, no cursor move
```
Its render returns `{isLoading: this.loading, buttons, content}` with **three**
buttons (no speed select); prev/next call `seekTo(this.idx ± 1)` over the subset,
and the counter shows `${this.idx+1} of ${total}`.

> ⚠️ **This tab has real bugs** — see §10. In short: pressing **play** here plays
> the *whole stream*, not the selected range (the player's play loop has no range
> bound); the "Frame X of N" counter desyncs from playback (the player advances a
> *global* index while the tab tracks a *subset* index); and it has no
> cancellation guard for rapid re-selection. Treat area-selection as preview-only
> until fixed.

---

## 9. `styles.scss` — making the preview fit

Three rules keep the preview fitted, scrollbar-free, aspect-correct. The bare
default (containers we don't control), the capped hover thumbnail, and the panel
layout that chains height down so the canvas letterboxes:
```scss
.pf-video-frame-preview { display:block; max-width:100%;
  border:1px solid var(--md-sys-color-outline-variant); border-radius:4px; }
.pf-video-frame-tooltip__img { display:block; max-width:180px; max-height:180px; }
.pf-video-frame-shell {
  .pf-content { overflow:hidden; }                                   // body never scrolls
  .pf-grid-layout { box-sizing:border-box; height:calc(100% - 16px); min-height:0; align-items:stretch; }
  .pf-video-frame-preview-section {
    display:flex; flex-direction:column; min-height:0;
    article { flex:1; min-height:0; display:flex; align-items:center; justify-content:center; }
    .pf-video-frame-preview { width:100%; height:100%; max-width:100%; object-fit:contain; }
  }
}
```
The two load-bearing CSS facts: **`min-height: 0`** lets a flex child shrink below
its content size (without it the canvas forces the panel to grow → scrollbar);
**`object-fit: contain`** scales the *displayed* canvas to fit while preserving
aspect ratio (the backing store stays native from `drawFrame`, so it's sharp).
Note `.pf-content`/`.pf-grid-layout` are **DetailsShell's** classes — a deliberate
cross-component override, the one fragile coupling here.

---

## 10. Reviewer's guide — invariants, edge cases, and known bugs

**Invariant 1 — every `VideoFrame` is closed** (leaks stall the decoder). Audit
each decode site: `seekToIndex` (stale path + after paint); `decodeFrameImage`
(`finally`); the playback `output` callback (stale path); `startPlaybackLoop`
(seed frames, skipped "earlier due" frames, each painted frame); `stop()` (whole
queue). Any new decode path must close on every exit.

**Invariant 2 — `token` re-checked after every `await` on a mutating path.** Verify
`seekToIndex`, the playback `output` callback, `startPlaybackLoop`'s `step`,
`feedDecoder`, `waitForDecoderCapacity`.

**Invariant 3 — no decode at import time.** `onTraceLoad` queries metadata only;
the index holds no bytes; nothing pulls `au_data` for all rows.

**Invariant 4 — playback concurrency has no lock.** `feedDecoder` (producer) and
`startPlaybackLoop` (consumer) share `session.queue`/`session.decoder`;
correctness rests on single-threaded JS + both gating on the same `token`. **If
decode is ever moved to a worker, this model breaks.**

**No-flicker is two things together** (§6 + §7): the singleton panel
(`detailsPanel: () => panel`) **and** `load()`'s early returns. Remove either and
the canvas remounts or double-decodes. Test: click around, then play — the canvas
must never blank.

**Memory knobs:** `FETCH_BATCH = 32` and `DECODER_BACKPRESSURE_LIMIT = 32` (both in
`video_frame_player.ts`) are the only bounds on playback memory.

### Known bugs (found in review — worth fixing before/with landing)

1. **Area-selection playback ignores the range.** `runPlayLoop`/`startPlaybackLoop`
   iterate to `this.frames.length - 1` with no range bound, so pressing ⏯ in the
   area tab plays to **end-of-stream**, not the selected window. The feature's core
   promise ("play just this range") isn't met. Fix needs a range bound threaded
   into the play loop (or the tab stopping playback at `rangeIds`' last frame).
2. **Area-tab counter desync.** The tab shows `${this.idx+1} of ${total}` from its
   *subset* `idx`, but renders `player.currentFrame` (global `currentIdx`). During
   playback the player advances the global index and never updates the tab's `idx`,
   so the counter goes wrong immediately.
3. **Area-tab has no cancellation guard.** `render` does `player.stop()` +
   `void loadRange()` per range change; two fast drags fire overlapping async
   `loadRange`s sharing `rangeIds`/`idx`/`loading` with no generation token — the
   §5.9 race, but here unprotected.
4. **Single-canvas field is not multi-view safe.** Both the details panel and the
   area tab bind `attachCanvas`/`detachCanvas` to the same `player.canvas`. If both
   were mounted, the later `oncreate` overwrites the field and the first `onremove`
   `stop()`s the other. (Likely unreachable today since an area selection replaces a
   single-event selection — but the field is a latent hazard.)
5. **Stream-error stats query is stale.** `ensureFramesLoaded` reads
   `stats … WHERE idx = display_id`, but the importer now stores these as
   single-value (kSingle) stats with `display_id` as an *import-log arg*, not the
   stat `idx`. So "Stream error" rows are mis-attributed for display 0 and invisible
   for others. Fix: read the import-logs table by the `display_id` arg (or drop the
   rows). Doesn't affect playback/preview.

### Other edge cases to probe

* **WebCodecs unavailable** → panel shows a hint; track/tooltip degrade.
* **No key frame before a target** → `nearestKey` returns 0 and the first chunk is
  treated as the seed; if it isn't actually a key, the decoder fires `error`
  (logged) and frames just don't appear.
* **Empty `au_data` (id miss)** → `fetchAuData` returns a zero-length array; an
  empty chunk is decoded. During *playback* a chunk that yields no `output` would
  desync the `decoded` counter from the queue (later frames get the wrong `idx`) —
  untested; worth confirming it can't happen.
* **Worst-case hover/seek latency** = O(GOP length); with a 2 s key interval and a
  rapidly-changing screen a GOP can be large. No cross-hover decode cache beyond
  the `QuerySlot` PNG cache.
* **Multi-display** is isolated (one player each); `selectTrackEvent` targets only
  that display's URI, so cursors don't cross-contaminate.

**Scheduling note.** All painting is on rAF; all decode output on the WebCodecs
callback; no workers. `m.redraw()` is avoided on the per-rAF paint path *unless the
painted frame changed*, but control inputs (`togglePlay`, `setPlaybackRate`) and
range loads redraw unconditionally — normal for the rest of the app.

---

That's the whole UI: a discovery shim, three thin Mithril views, and one
`VideoFramePlayer` that turns on-demand encoded bytes into pixels with GOP-aware
seeking, timestamp-accurate playback, a generation-token cancellation model, and
strict frame-closing discipline — plus the handful of rough edges in §10 worth
cleaning up.
