# `android.display.video` — the whole pipeline, end to end

How a device's screen becomes a scrubbable, playable video inside a Perfetto
trace: from the hardware encoder on the phone, through the trace wire format,
into trace_processor, and finally onto a `<canvas>` in the Perfetto UI.

### How to read this

Written for two readers at once:

* **New to Perfetto / video codecs?** Read the **📘 Primer** boxes — they
  explain access units, key frames, Annex-B, protobuf extensions, WebCodecs, and
  the Perfetto plugin model from scratch. Read top to bottom.
* **Know the Perfetto code already?** Skip the primers; the **⚙️ For Perfetto
  devs** asides and the snippets are the substance.

> 📎 **Companion doc:** for a code-level, line-by-line walkthrough of the **UI
> plugin** — Mithril & WebCodecs taught from zero, every snippet explained,
> the algorithms derived, and a reviewer's guide (incl. known bugs) — see
> [**ui-deep-dive.md**](ui-deep-dive.md).

The pipeline has four stages, ordered the way a byte flows. The single end-to-end
diagram is in §5 — refer back to it.

> 📘 **Primer: the words used the most.** An **access unit (AU)** is one
> compressed frame's bytes — the codec's output for a single picture, and the
> unit everything downstream moves around. The bytes are in **Annex-B** format:
> the codec's "NAL units" separated by start-code markers. Annex-B matters
> because you can **concatenate** chunks back-to-back without any container/muxing
> — that's why the parameter sets can simply be glued in front of a frame later.

---

## 0. The thesis

Each device display is captured as a **hardware-encoded H.264/HEVC video stream**.
The encoder emits a one-time *codec config* (the SPS/PPS parameter sets) and then
one *access unit* **only when the screen actually changes**. Those bytes go into
the trace as a protobuf extension. trace_processor parses them into a table of
per-frame metadata plus a zero-copy store for the compressed bytes, exposed to
SQL. The UI plugin reads that surface and decodes the **minimum** bytes needed
with the browser's WebCodecs API, painting frames onto a canvas — with
hover-preview, frame-stepping, and timestamp-accurate playback.

The defining property: **nothing is decoded or copied eagerly.** Idle screens
cost ~zero on device; in the UI everything is *pull* — fetched and decoded only
when you hover, seek, or play.

---

## 1. CAPTURE — pixels → compressed bytes (on device)

> 📘 **Primer: key frames, GOPs, SPS/PPS.** A codec doesn't store each frame
> whole. It stores occasional **key frames** (I-/IDR frames) that are
> self-contained, and **delta frames** (P/B) that encode only the *difference*
> from earlier frames. A key frame plus its dependent deltas is a **GOP** (group
> of pictures); to show a delta frame you must decode from its GOP's key frame
> forward. Separately the codec needs **parameter sets** — for H.264 the **SPS**
> and **PPS** — describing resolution/profile. Those are the "codec config" (a.k.a.
> "csd"); without them nothing decodes.

The producer is the Android `android.display.video` data source
(`frameworks/base`). Three things to understand: how it's turned on, how it
captures cheaply, and what it emits.

### 1.1 Turning it on (trace config)

Like any data source, it's enabled from the trace config, with optional knobs:

```
data_sources { config {
  name: "android.display.video"
  display_video_config {
    scale: 0.25                    # capture at 1/4 resolution (the default)
    format: FORMAT_H264            # or FORMAT_HEVC
    key_frame_interval_secs: 2
    max_stream_size_bytes: 268435456   # 256 MB per display
  }
}}
```

Defaults (`VideoFrameDataSource.Config`): **`scale = 0.25`** (so the captured
video is quarter-resolution — that's why the preview looks small; it's
intentional, to keep traces tiny), `key_frame_interval = 2s`, `max_stream =
256 MB/display`, `format = H.264`. Bitrate is derived from the scaled resolution.

### 1.2 The controller and per-display sessions

`VideoFrameTracing` is the top-level controller. On `onStart` it spins a worker
`HandlerThread`, registers a `DisplayManager.DisplayListener`, and creates **one
`DisplayVideoEncodeSession` per physical display** (internal/external; virtual
displays are skipped). Displays hot-plugged mid-trace start/stop sessions live.
`onStop` releases every session and quits the thread.

```
                         ┌──────────────────────────────┐
 DisplayManager ───────▶ │ VideoFrameTracing (worker)   │
   DisplayListener       │  SparseArray<…EncodeSession> │  one session per display
 (add/remove displays)   └───────────────┬──────────────┘
                                          │
                         ┌────────────────┴────────────────┐
                         ▼                                  ▼
                 EncodeSession(display 0)          EncodeSession(display 1) …
```

### 1.3 Capturing with ~zero overhead

Each session points an **`AUTO_MIRROR` `VirtualDisplay`** **directly at a hardware
encoder's input `Surface`** (`MediaCodec.createInputSurface()`). SurfaceFlinger
composites the mirrored screen straight into the encoder — no readback, no copies
in the app. A mirror only produces output **when the screen changes**, so an idle
screen yields no frames and the encoder stays idle.

```
  display ──▶ SurfaceFlinger ──▶ encoder input Surface ──▶ MediaCodec(H.264/HEVC)
              (AUTO_MIRROR mirror; emits only on change)            │
                                                                    ▼ access units
```

> ⚙️ **For Perfetto devs.** The encoder is configured `COLOR_FormatSurface`, VBR,
> `KEY_FRAME_RATE = 30` (for bitrate budgeting only), sparse
> `KEY_I_FRAME_INTERVAL`, and crucially **no** `KEY_REPEAT_PREVIOUS_FRAME_AFTER`
> (no synthetic repeats — a mirror emits only on change). The data source uses
> `STALL_AND_DROP` buffer-exhausted policy.

### 1.4 What it emits

Encoded buffers arrive on a callback and split into exactly two packet kinds:

```java
public void onOutputBufferAvailable(codec, index, info) {
  byte[] data = /* copy out info.size bytes */;
  if ((info.flags & BUFFER_FLAG_CODEC_CONFIG) != 0) {
    emitCodecConfig(data);                                // one-time SPS/PPS
  } else {
    boolean key = (info.flags & BUFFER_FLAG_KEY_FRAME) != 0;
    emitAccessUnit(data, key, info.presentationTimeUs);   // one compressed frame
  }
}
```

So per display: **one `codec_config` packet**, then **one `video_frame` packet per
on-screen change**. On the config packet the producer also computes and sends the
**`codec_string`** (RFC 6381, e.g. `"avc1.42c00b"`) directly from the SPS, so the
consumer never has to parse NAL headers. Any failure (no encoder, display gone,
encoder error, size cap) emits a single **`video_frame_error`** and tears the
stream down; healthy streams emit no error packets.

> ⚙️ **For Perfetto devs.** Codec config can also arrive via
> `onOutputFormatChanged` (`csd-0`/`csd-1`) on some encoders — both paths call
> `emitCodecConfig`. There are **two independent size caps**: the producer's
> (emits `SIZE_CAP_HIT` + tears down) and a parse-time cap in trace_processor
> (§3) — belt and suspenders for traces recorded without a producer cap.

---

## 2. WIRE — how it's stored in the trace

> 📘 **Primer: protobuf "extensions."** A trace is a stream of protobuf
> `TracePacket`s; each field has a number. Android-specific data isn't given a
> core field — it's a *plug-in field*: Android defines an extra `TracePacket`
> field, in its own repo, at a high number reserved for it, so Perfetto's core
> schema stays untouched. In proto2 that's an **`extend`** block.

Display video is a **frameworks_base TracePacket extension** (the same mechanism
the app-wakelock data source already uses at field 116):

```proto
// protos/third_party/android/frameworks/base/proto/tracing/
//   frameworks_base_trace_packet.proto   (package com.android.internal)
message FrameworksBaseTracePacket {
  extend perfetto.protos.TracePacket {
    optional AppWakelockBundle app_wakelock_bundle = 116;  // pre-existing sibling
    optional VideoFrame        video_frame         = 1000; // ← this feature
    optional VideoFrameError   video_frame_error   = 1001;
  }
}
```

The payload messages (the `// set on …` notes are the *only* place a field is
written; everything else is on every frame packet):

```proto
message VideoFrame {
  optional uint32 display_id    = 1;  // which display; groups streams
  optional uint64 frame_number  = 2;  // display label only — ordering is by ts
  optional Codec  codec         = 3;  // H264 / HEVC (on config AND frame packets)
  optional bytes  codec_config  = 4;  // Annex-B SPS/PPS   — set on the config packet
  optional bytes  au_data       = 5;  // one access unit   — set on frame packets
  optional bool   is_key_frame  = 6;
  optional uint64 pts_us        = 7;  // codec presentation timestamp (see below)
  optional string display_name  = 8;  // "Built-in Screen" — set on the config packet
  optional string codec_string  = 9;  // RFC 6381          — set on the config packet
}
message VideoFrameError {
  optional uint32 display_id = 1;
  optional Reason reason     = 2;  // SIZE_CAP_HIT, CODEC_ERROR, DISPLAY_GONE, …
}
```

**Two timestamps, never mixed** — remember this for §4.5:

* the **TracePacket `timestamp`** (boot-time ns) places the frame on the
  timeline and is the *only* clock used for playback;
* the inner **`pts_us`** is the codec's own presentation clock, used *only* as the
  WebCodecs chunk tag for decode ordering. The config packet has no `pts_us`.

> ⚙️ **For Perfetto devs.** Numbers 1000/1001 are carved into the
> `android_frameworks_base` allocation in `extensions.json` (allocation ranges
> `[[116,116],[1000,1001]]`; scope range `[[116,116],[1000,1999]]`). Source of
> truth is AOSP; the Perfetto repo carries the mirror under `protos/third_party`.
>
> ⚠️ **Migration note.** The shipped wire is the extension at 1000/1001. The AOSP
> producer's field-number constants are being moved from the **old core fields
> 133/134** to the extension 1000/1001 as part of this change — if you read a
> current AOSP snapshot you may still see `makeFieldId(133)`. The trace_processor
> side already reads 1000/1001 only.

---

## 3. TRACE_PROCESSOR — bytes → a queryable table

> 📘 **Primer: trace_processor (TP).** Opening a trace runs it through TP, a C++
> engine that parses packets into **SQL tables** the UI queries. Parsing is
> modular: each "importer module" registers for the packet fields it understands.

### 3.1 The table + the zero-copy blob store (what stage 3 produces)

The importer turns each packet into a row of metadata and stashes the compressed
bytes separately, **zero-copy**:

> 📘 **Primer: "zero-copy".** The big binary blob (the compressed frame) is **not**
> copied into the table. The table stores a *window* (pointer + length) into the
> trace buffer that's already in memory — a `TraceBlobView`. So a 256 MB stream
> isn't duplicated; it's referenced.

```cpp
tables::AndroidVideoFramesTable::Row row;
row.ts = ts; row.display_id = display_id; row.frame_number = ...;
row.is_key_frame = ...; row.pts_us = ...; row.is_config = ...;
auto id = table_->Insert(row).id.value;

// bytes: a zero-copy window, parallel to the table by row id
au_data_->emplace_back(packet.slice(payload.data, payload.size));
```

This is exactly the HPROF/ETM blob pattern: keep large binary out of the column
store, expose it via a scalar function. The SQL surface — the UI's **entire** API
— is just two things, both `__intrinsic_` (private; the `__intrinsic_` prefix
means "not public stdlib, only this plugin reads it"):

* **`__intrinsic_video_frames`** — columns `id, ts, display_id, display_name,
  codec_string, frame_number, codec, is_key_frame, pts_us, is_config`.
* **`__intrinsic_video_frame_au_data(id)`** — returns a row's compressed bytes
  (`codec_config` or `au_data`) as a `BLOB`.

> ⚙️ **For Perfetto devs.** The table is defined in
> `plugins/video_frame_importer/tables.py` and **owned by the plugin** (not
> `TraceStorage`): the plugin holds the `AndroidVideoFramesTable` + the `au_data`
> `vector<TraceBlobView>` and registers them via `RegisterDataframes` /
> `GetTimestampBounds` / the SQL function — no edits to shared storage files. The
> `au_data` vector lives for the whole TP session (no eviction; it pins the trace
> buffer). `VideoFrameError` is recorded to the **import logs**
> (`RecordCollectionError`) plus a per-reason **kSingle** stat, with `display_id`
> as an import-log arg; the parse-time cap uses `RecordParserError`.

### 3.2 Why field 1000 needs special dispatch

> ⚙️ **For Perfetto devs.** TP's typed proto decoder only pre-parses fields up to
> the message's highest *in-tree* field number, so the normal `decoder.Get(id)`
> can't see a field at 1000. The fix (landing a long-standing TODO) switched the
> two module-dispatch loops to `GetExtensionSlowly(id)`, which fast-paths in-tree
> ids and linear-scans only for the rare high ones (and only for ids that
> actually have a registered module — guarded by `!modules[id].empty()`):
>
> ```cpp
> RegisterForField(FrameworksBaseTracePacket::kVideoFrameFieldNumber);      // 1000
> VideoFrame::Decoder frame(
>   decoder.GetExtensionSlowly<...kVideoFrameFieldNumber>().as_bytes());
> ```

---

## 4. UI — bytes → pixels

> 📘 **Primer: WebCodecs.** The browser's low-level codec API. A stateful
> **`VideoDecoder`** is `configure()`d then fed **`EncodedVideoChunk`s** (each
> tagged `'key'`/`'delta'`); decoded **`VideoFrame`s** arrive on a callback and
> **must be `.close()`d** (they hold GPU memory); `flush()` drains. Two
> consequences drive everything: you can't decode a `'delta'` cold (need its
> GOP's key frame first), and the SPS/PPS is out-of-band so it's **prepended to
> the first chunk** of any decode.

> 📘 **Primer: Perfetto UI plugins.** The UI is built from plugins. A plugin's
> `onTraceLoad(ctx)` queries TP and registers **tracks** (timeline rows),
> **details panels** (the bottom "Current Selection" pane), and
> **area-selection tabs** (shown when you drag-select a time range). Rendering is
> Mithril — read `m(...)` as just "render this".

Stage 3 gave us two surfaces: a metadata table and a bytes-by-id function.
Stage 4 is entirely about *when* to call them and *what to do* with the bytes.

### 4.1 One player, three thin views

All decode/paint/playback state lives in **one `VideoFramePlayer` per display**.
The track, details panel, and selection tab are thin views holding a reference to
it. (This is what lets the canvas survive selection changes without being torn
down — the root cause of every earlier flicker/stop-playback bug, §4.6.)

```
        track ─┐     details panel ─┐     area-selection tab ─┐
               │  (uses)            │ (uses)                  │ (uses)
               └──────────────▶ VideoFramePlayer ◀────────────┘
                                 (one per display_id)
                                 frames[], currentIdx, canvas,
                                 VideoDecoder, token
```

`index.ts` discovers streams and wires it:

```ts
const res = await ctx.engine.query(`
  SELECT display_id AS displayId, MAX(display_name) AS displayName
  FROM __intrinsic_video_frames GROUP BY display_id ORDER BY display_id`);
// MAX(display_name): the name is only on the config row, NULL elsewhere
for (const stream of streams) {
  const player = new VideoFramePlayer(ctx, uri, stream.displayId);   // shared
  ctx.tracks.registerTrack({uri, renderer: createVideoFramesTrack(ctx, uri, id, player)});
  ctx.selection.registerAreaSelectionTab(new VideoFramesSelectionTab(..., player));
}
```

### 4.2 A deliberately byte-free index

The index of frames holds **only metadata, never the compressed bytes** — that's
the concrete embodiment of the §0 thesis:

```ts
export interface FrameInfo { id: number; ts: bigint; frameNumber: number;
                             isKey: boolean; ptsUs: number; }   // no bytes!
```

`ensureFramesLoaded()` runs one query to fill this list (separating the
`is_config` row and remembering `codec_string`). Bytes are fetched on demand, in
batches, via the SQL function, re-ordered to the request (`IN` doesn't preserve
order):

```ts
SELECT id, __intrinsic_video_frame_au_data(id) AS data
FROM __intrinsic_video_frames WHERE id IN (${ids.join(',')})
```

It also reads any per-stream failures to show as "Stream error" rows.

### 4.3 The decode primitive — GOP-aware seeking (`decodeUpTo`)

To show *any* frame, decode from its GOP's key frame up to it with a one-shot
decoder. Frames decoded only to satisfy the GOP dependency but never shown are
**seed frames** (remember this term for playback):

```ts
const k = this.nearestKey(idx);                 // walk back to the IDR
const range = this.frames.slice(k, idx + 1);    // the GOP prefix [k..idx]
const datas = await this.fetchAuData(range.map(f => f.id));
const decoder = new VideoDecoder({output: f => outs.push(f), error: ...});
decoder.configure(decoderConfig(setup));         // {codec, optimizeForLatency:true}
for (let i = 0; i < range.length; i++)
  decoder.decode(chunkFor(setup, range[i], datas[i], i === 0)); // i===0 ⇒ prepend SPS/PPS
await decoder.flush().catch(() => undefined);
return {outs, k};
```

```
frames:  0    1    2    3    4    5    6    7
type:    K    Δ    Δ    K    Δ    Δ    Δ    K
                        └────────┘  show frame 5 ⇒ decode 3,4,5  (3,4 are seed)
```

Cost is O(GOP length) — bounded by `key_frame_interval` (so larger intervals =
smaller traces but slower seeks). `decodeUpTo` is **pure** (no playback state), so
seek and the hover tooltip can both call it concurrently. `chunkFor` is where the
out-of-band config is glued on (legal because Annex-B concatenates):

```ts
new EncodedVideoChunk({ type: frame.isKey ? 'key' : 'delta', timestamp: frame.ptsUs,
                        data: isFirst ? concat(setup.config, bytes) : bytes });
```

And the final byte→pixel step: a decoded `VideoFrame` is blitted to the canvas's
2D context and immediately closed:

```ts
private drawFrame(frame: VideoFrame) {
  if (c.width !== w) c.width = w; if (c.height !== h) c.height = h;  // native res
  c.getContext('2d')?.drawImage(frame, 0, 0);                        // → pixels
}
```

### 4.4 Cancellation — the `token` pattern

Decoding is async; clicks are fast. A single monotonic `token` is a generation
counter; `stop()`/`play()`/`seek()` bump it, and every async op re-checks it after
each `await`, bailing (and closing frames) if it changed:

```ts
this.stop();                       // bumps token, cancels in-flight work
const token = this.token;
const decoded = await this.decodeUpTo(idx);
if (decoded === undefined) return;
const {outs, k} = decoded;
if (token !== this.token) { for (const f of outs) f.close(); return; }   // stale → drop
this.drawFrame(outs[idx - k] ?? outs[outs.length - 1]);
for (const f of outs) f.close();   // free every decoded frame
```

```
click A → decodeUpTo(A) token=5 ─await─┐
click B → stop() token→6, decodeUpTo(B)│
                                        ▼ A resolves: 5≠6 → close A's frames, paint nothing
                                          B resolves: match → paint B
```

### 4.5 Playback — a timestamp-driven virtual clock

> 📘 **Primer: the playback problem.** Frames are timestamped in **trace time**
> (ns since boot), but playback happens in **wall-clock time**. So we keep a
> *virtual clock* in trace time that ticks forward by real elapsed time (scaled by
> the speed setting), and on each animation frame we paint whichever frame is now
> "due" (whose `ts` ≤ the virtual clock). This reproduces the device's own cadence
> — two changes a second apart then three seconds idle play back exactly so.

`play()` runs three cooperating pieces, all gated by `token`:

```
 openPlaySession()    one long-lived VideoDecoder; decoded frames → queue[]
 startPlaybackLoop()  requestAnimationFrame loop; paints the frame "due" now
 feedDecoder()        fetches AU batches and decode()s them, with backpressure
```

The clock is anchored to the first painted frame (so startup decode latency
doesn't skip frames) and advanced by wall-clock delta × `playbackRate` (read live,
so speed changes apply next frame). Only the *latest* due frame is painted; the
rest are dropped, so playback catches up after a stall instead of going slow-mo:

```ts
const now = performance.now();
playbackTs += BigInt(Math.floor((now - lastWallMs) * 1e6 * this.playbackRate));
lastWallMs = now;
while (queue.length && frames[queue[0].idx].ts <= playbackTs) {  // ts is the clock
  if (due) due.frame.close();
  due = queue.shift();
}
```

Press play mid-GOP and it **decodes from the key frame but paints from the
selected frame** — the in-between seed frames are dropped without painting.
*(`pts_us` never enters here; it's only the chunk tag in §4.3. `ts` is the clock.)*

> 📘 **Primer: backpressure** = stop feeding the decoder while its queue is full,
> so memory stays bounded. Here: fetch 32 AUs per round trip, and stall feeding
> while `decoder.decodeQueueSize > 32`.

```
 feedDecoder ─decode()─▶ [VideoDecoder ≤32 in flight] ─output─▶ queue ─▶ paint loop
      ▲                                                            │
      └────────── waits while decodeQueueSize > 32 ◀───────────────┘
```

As it paints, the loop also moves the timeline cursor to the current frame, so the
selection visibly tracks playback (without flicker — next).

### 4.6 No flicker: singleton panel + selection coordination

Two mechanisms keep the canvas alive across selection changes:

1. **One panel instance per track** (`detailsPanel: () => panel` returns the same
   object), so Mithril *patches in place* (reuses the existing DOM node) instead
   of remounting the `<canvas>`.
2. **`load()` skips redundant work**: if we're playing, or `currentIdx` already
   points at the selected event, it no-ops instead of re-decoding. So when the
   player itself moves the selection (next/prev/playback), there's no double
   decode and no flash.

### 4.7 The track, tooltip, and area-selection tab

* **Track** (`SliceTrack`): each frame is a colored block on the timeline that
  extends until the next frame and fades out — like the Screenshots track
  (internally `dur = -1, depth = 0`); `is_config` rows excluded; colored by name.
* **Tooltip**: hovering decodes that one frame to a PNG (same `decodeUpTo`, onto a
  throwaway canvas), cached with a `QuerySlot` that keeps the previous image up
  while the next decodes (no "Loading…" blink while sweeping the cursor).
* **Area-selection tab**: when you drag-select a time range, it queries the frame
  ids in `[start, end]`, keeps its own `idx` over that subset, and drives
  prev/play/next through it — reusing the *same* player and canvas.

### 4.8 Memory hygiene (the rules)

* Encoded bytes: never stored; fetched on demand in batches of 32.
* Decoded `VideoFrame`s: **always** closed — after paint, in `finally` (tooltip),
  when dropped as seed/late frames, and for the whole queue in `stop()`.
* Decoders: one-shot for seek/tooltip; one long-lived for playback, closed in
  `stop()`.

---

## 5. End to end, in one trace

```
 DEVICE                         TRACE                  TRACE_PROCESSOR        UI (pull)
 screen changes                                                              
   │ AUTO_MIRROR → encoder                                                   
   ▼                                                                         
 MediaCodec emits:                                                           
  codec_config ─────────▶ video_frame{config}  ─▶ row is_config=1,  ───────▶ player.setup
                           ext field 1000          bytes in au_data[]         (SPS/PPS + codec_string)
  access unit  ─────────▶ video_frame{au_data} ─▶ row(ts,key,pts),  ───────▶ frames[]  (metadata only)
                           ext field 1000          bytes in au_data[]          │
  (on failure) ─────────▶ video_frame_error    ─▶ import log + stat ───────▶ "Stream error" row
                           ext field 1001                                      │
                                                  __intrinsic_video_           ▼  on hover/seek/play:
                                                  frame_au_data(id) ─BLOB──▶ VideoDecoder → drawImage → <canvas>
```

The UI column is **pull, not push**: rows and bytes sit untouched in TP until a
user hovers, seeks, or plays — that's the §0 "nothing eager" thesis, all the way
through.

**Tracing one byte:** encoder AU → `au_data` proto field (ext 1000) →
`TraceBlobView` + `__intrinsic_video_frame_au_data(id)` → `fetchAuData` →
`EncodedVideoChunk` → `VideoDecoder` → `VideoFrame` → `drawImage` → canvas pixel.

---

## 6. Glossary

* **Access unit (AU):** one compressed frame's bytes.
* **Annex-B:** the start-code-delimited byte format for H.264/HEVC NAL units; lets
  chunks be concatenated without a container.
* **GOP:** a key frame plus the delta frames that depend on it.
* **Key frame / IDR:** a self-contained frame; a decode entry point.
* **Delta frame (P/B):** encoded relative to other frames; needs its GOP's key.
* **SPS/PPS / codec config / csd:** H.264 parameter sets; required before
  decoding; out-of-band here (the `is_config` row).
* **Seed frame:** a frame decoded only to satisfy a GOP dependency, never painted.
* **`ts` vs `pts_us`:** `ts` (boot-time ns) is the timeline + playback clock;
  `pts_us` is the codec clock, used only as the WebCodecs chunk tag.
* **Backpressure:** stop feeding the decoder while its queue is full.
* **WebCodecs:** the browser API (`VideoDecoder`, `EncodedVideoChunk`,
  `VideoFrame`) the UI decodes with.
* **TracePacket extension:** an Android-specific proto field attached to
  `TracePacket` at a reserved high number (1000/1001 here).
* **`__intrinsic_`:** a private trace_processor surface, not public SQL stdlib.
