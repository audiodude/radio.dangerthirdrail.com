# 📻 Danger Third Rail Radio

**Original music around the clock, over generative visuals no camera ever saw, as a YouTube Station.**

👉 **[radio.dangerthirdrail.com](https://radio.dangerthirdrail.com)** 👈 &nbsp;·&nbsp; 24/7

A [YouTube Station](https://streampush.co/blog/youtube-stations-explained/) is a "live"
stream that YouTube itself plays, 24/7, from one playlist of ordinary videos. Nothing
streams from here. Once a week a box in a Hetzner datacenter bakes a fresh **set**: every
song from [songs.travisbriggs.com](https://songs.travisbriggs.com) exactly once, in a new
order, cut into ~67 short videos, each opening with a station ident and playing two or
three songs over GPU-rendered [vxstory](https://github.com/audiodude/vxstory) pieces
(supernovae, fluid swirls, peg cascades, cities rising from nothing). It uploads them,
and on Friday morning swaps them into the station's playlist. The station loops that
set, about 6.5 hours long, all week.

**One URL, forever.** `radio.dangerthirdrail.com` is a 302 to the station's live video,
repointed automatically by the hourly job whenever the station's video ID changes.

---

## 🗓️ A week on air (Pacific time)

| When | What happens |
|---|---|
| **Wed 03:00** | `radio-station-bake.timer`: sync music + `catalog.json` from S3, plan the set for Friday, fetch only the mp4s it plays, encode every VOD at 1440p60 (~18–28 h), validate, publish to S3, hand it to the station job |
| **hourly** | `radio-station.timer`: upload VODs (unlisted), check YouTube's processing, swap, delete, health-check, repoint the domain's redirect, alert |
| **Thu 18:00** | Telegram alert if the new set isn't fully uploaded and processed |
| **Fri 06:00** | **Swap**: the new VODs are appended to the playlist in order, then last week's are removed. Not ready? Last week's set keeps playing and the swap happens as soon as it is |
| **Sat** | Last week's videos are deleted |
| **daily** | Health check: the playlist is exactly the live set, in order, every video processed and unlisted |

## 🏗️ How it fits together

```mermaid
flowchart LR
  subgraph gpu["Render host (GPU)"]
    vx["vxstory models<br/>Godot / Hydra"] --> rc["scripts/render/"]
  end
  site["songs.travisbriggs.com"] -->|"scripts/library/sync_site.py<br/>trim + loudnorm"| s3m[("S3 music")]
  rc -->|"upload_catalog.sh"| s3c[("S3 catalog")]
  subgraph box["Hetzner box: radio-playout"]
    bake["radio-station-bake (Wed)<br/>plan → assemble → validate"] --> sets[("/data/station/set-‹seed›")]
    sets --> job["radio-station (hourly)<br/>station.py run"]
  end
  s3m --> bake
  s3c --> bake
  job -->|"upload, playlist edits<br/>YouTube Data API"| yt["YouTube Station<br/>(one playlist)"]
  job --> tg["Telegram alerts"]
  redir["radio.dangerthirdrail.com"] -->|"302"| yt
```

| Piece | Where | Job |
|---|---|---|
| **Render** | [`scripts/render/`](scripts/render/) on a GPU machine | Turn vxstory model + preset + seed into 1080p60 mp4s + `catalog.json` |
| **Library** | [`scripts/library/`](scripts/library/README.md) | Mirror the songs site into S3, trimmed and normalized to −21 LUFS |
| **Bake** | [`scripts/bake/`](scripts/bake/) on the box | Plan and encode the week's set into `/data/station/set-<seed>/` |
| **Station** | [`scripts/station/`](scripts/station/) on the box | Uploads, the Friday swap, deletion, health checks, alerts |

## 🎨 Content: rendering the video catalog

Pieces come from the [vxstory](https://github.com/audiodude/vxstory) models
(`supernova_orbit`, `fluid_swirl`, `peg_cascade`, `chromatic_cascade`, `matter_cycle`,
`radial_burst`, `metro_rise`, `hydra`, …), rendered by composable helpers on a machine
with a GPU and a vxstory checkout (`VXSTORY_DIR`, default `../vxstory`):

```bash
# one piece: model, preset, seed, duration, out dir (+ optional --kind ident, --title "Credit")
scripts/render/render_piece.sh supernova_orbit odyssey 101 600 ./catalog_1080
# a whole catalog from a committable spec (the on-air one is station-1080.json)
scripts/render/render_catalog.sh scripts/render/specs/station-1080.json ./catalog_1080
# push to S3: mp4s first, manifest last, so the manifest never references missing files
scripts/render/upload_catalog.sh ./catalog_1080 s3://bucket/catalog/
```

- Pieces render at the models' native **1920×1080@60** (Movie Maker captures the project
  viewport, so shrinking it would crop rather than scale). `RENDER_RES` downscales in the
  encode if you ever want smaller files.
- Each mp4 gets a sidecar JSON; `make_manifest.py` collects them into
  `catalog.json`: `{"pieces": [{id, kind: piece|ident, model, preset, seed, duration_sec, file, rendered_at}]}`.
  An optional `title` is the piece's on-screen credit (default: the model in Title Case,
  `Supernova Orbit`); set it per entry in the spec (`"title": "Hydra Glass"`) or with
  `render_piece.sh --title`. How often pieces air is set in
  [`scripts/bake/weights.json`](scripts/bake/weights.json), not the sidecars (see
  **Rotation** below).
- Renders are serialized (one GPU), idempotent (existing mp4s are skipped, writes are
  atomic), and run about **6× realtime on a 3080 Ti** (~29 min per 300 s piece, encode included).
- **Hydra** (original Hydra sketches, ten presets from `babylon_tile` to `tiger`) is audio-reactive, so
  it airs only as song renders (below), never as fixed-length pieces. It
  renders through vxstory's own `hydra/render.mjs` in headless GPU Chromium instead of
  Godot. `render_piece.sh` picks it whenever the model dir has a `render.mjs`, runs Node
  from the model dir (so asdf resolves that dir's version) and refuses Node < 24. One-time
  setup in the vxstory checkout: `cd hydra && npm ci && npx playwright install chromium-headless-shell`.

The next weekly bake picks new pieces up automatically.

### 🎶 Song renders (Hydra, synced to one song)

A **song render** is a Hydra piece made from one song's audio (`render.mjs --audio`), so
it reacts to that song and only makes sense over it. `render_songs.sh` makes
`SONG_VERSIONS` (default **3**) per library song, each a different sketch (the bake's
denylist excepted), into the same catalog dir as the pieces:

```bash
aws s3 sync "$S3_MUSIC_BUCKET" ./music --exclude "*" --include "*.mp3"   # the aired files
scripts/render/render_songs.sh ./music ./catalog_1080   # then upload_catalog.sh as usual
scripts/render/render_songs.sh ./music ./catalog_1080 --dry-run   # list missing/stale only
scripts/render/render_songs.sh ./music ./catalog_1080 --jobs 4 --only todo.txt
# one by hand: duration `song` = the whole song (a number cuts a proof)
scripts/render/render_piece.sh hydra glass 4242 song ./catalog_1080 --audio ./music/x.mp3
```

- A song's sketches are the `SONG_VERSIONS` presets (`SONG_PRESETS`, default all ten) that
  rank highest by a hash of song + preset, and each seed comes from the same hash. New songs
  never reshuffle old ones, and adding a sketch only moves the songs that now rank it in
  their top 3. The bake's preset bag picks one version each time the song lands in a hydra
  stretch. Credit: `Hydra Glass`, `Hydra Hex Tunnel` etc.
- Renders are CRF 18 with **no bitrate cap**, so size varies 60× by sketch (20 s samples:
  organ_pipes 2.8, slices 5, third_eye 10, halftone 15, hex_tunnel/glass 31, tiger 41,
  mandala 53, fold 86, babylon_tile 183 Mbps; ~46 average). Three versions of the ~6.5 h
  library come to roughly **400 GB on S3** (~$9/month); the box only fetches a week's.
- The sidecar is `kind: "song"` with `song` (file name) and `song_sha256`. Renders must come
  from the **S3 library copy**: trimming moves a song's start, so any other file drifts.
  A re-run redoes a render whose song has changed and skips the rest.
- `--dry-run` prints the songs whose render is missing or stale (no mp4, or the sidecar's
  `song_sha256` isn't the mp3's) and renders nothing. `--only FILE` limits a run to the file
  names listed in FILE (one per line). `--jobs K` runs K renders at once (logs interleave);
  a failed song doesn't stop the others, and the run exits 1 listing it.
- Throughput is the same as any Hydra render, roughly 4–5× the song's length. A render is
  bound by per-frame readback, not the GPU, so `--jobs` scales almost linearly (4 at once
  ≈ 3.7×). Each render parks a ~1 GB/min AVI next to the output until it's encoded.

**On RunPod.** `runpod_songs.py` renders whatever is missing on rented community GPUs (RTX
3090 first) and **uploads straight from the pods** to the S3 catalog:

```bash
. ~/.secrets   # RUNPOD_API_KEY, S3_CATALOG_URI (or --s3); local AWS creds of an IAM user
scripts/render/runpod_songs.py --music-dir ./music --pods 8 --jobs 4 --vxstory ../vxstory
```

- Pending songs are `render_songs.sh --dry-run` against the song sidecars already on S3 (a
  sidecar is only uploaded after its mp4). Nothing pending: no pod. Otherwise the songs are
  split by duration over `--pods` pods (`radio-songs-<n>`, one thread each). A pod gets
  Node 24, the AWS CLI, the Vulkan ICD fix (the host's GLX ICD fails headless; without the
  fix `render.mjs` refuses SwiftShader), the **local** vxstory `hydra/` (so it renders
  exactly your sketches), `scripts/render/`, the denylist and only its own mp3s, then runs
  `render_songs.sh --jobs K --only <its songs>`. An uploader on the pod pushes finished mp4s,
  then their sidecars, to S3 every 2 minutes while it renders, so a dead pod or an empty
  RunPod balance loses only the renders in flight; a rerun picks up the rest.
- **Credentials:** pods are third-party machines, so they never get your AWS keys. Each run
  mints an STS federation token (36 h) allowed only to list and put objects under the catalog
  prefix, and deletes its local copy at the end.
- At the end `catalog.json` on S3 is rebuilt: its pieces and idents plus every song sidecar
  on S3. No `upload_catalog.sh` step.
- Every pod it creates is deleted by id on success, error, Ctrl-C, SIGTERM or SIGHUP, and the
  delete is confirmed (GET → 404). `--keep-on-failure` keeps a failed shard's pod for
  inspection and prints its id; delete it yourself.
- Cost: ~7.6 fps per render on a 3090, ~28 fps per pod at `--jobs 4`, so one version of the
  library is roughly **14 pod-hours at $0.22/h (~$3)**, three ~42 (~$9), plus each pod's
  setup (apt, npm, Chromium). The summary prints songs, pod-hours and approximate cost per
  pod. Pod disk is sized to `--jobs` AVIs of the longest song plus the shard's mp4s at
  `SONG_VERSIONS` versions (`--disk-gb` overrides).

### 🪧 Idents

Idents are the station-ID bumpers that open every VOD. They can be rendered
(`--kind ident`) or **hand-made**: drop an mp4 in the catalog dir with a sidecar (`model`
can be anything, e.g. `handmade`). Optional sidecar fields steer the bake:

| Field | Effect |
|---|---|
| `weight` | Marbles in the ident bag, a whole number (default `1`) |
| `filler: true` | May open two VODs in a row (`text_ident_plz_ignore_s1` is the filler, weight 6) |

An ident **with audio** is pre-roll: it plays with its own sound, then the first song
starts. A **silent** ident plays over the start of the first song.

## 🎵 Music library

The S3 library mirrors [songs.travisbriggs.com](https://songs.travisbriggs.com)'s public
`songs.json`. Every upload is trimmed of mastered-in silence and **loudness-normalized,
gain only**, to the on-air level of **−21 LUFS / ≤ −1 dBTP**. The bake plays files as-is.

```bash
python3 scripts/library/sync_site.py           # dry run: + uploads, ~ re-processing, - removals
python3 scripts/library/sync_site.py --apply   # actually change S3
```

`scripts/bake/song_denylist.txt` keeps songs (covers, a few long tracks) off air even when
they're in the library. Full details, including why −21 and not −14:
[`scripts/library/README.md`](scripts/library/README.md).

## 🍞 The bake: how a set gets planned

`scripts/bake/bake.sh` runs **target → plan → assemble → validate → publish → register**.
The plan is deterministic: the seed is the date of the Friday the set goes on air, so a
week's set can always be re-derived.

- **Media**: the catalog lives on S3. The box downloads `catalog.json` and the idents, plans
  from the catalog's `duration_sec` (so piece and song-render mp4s needn't be local), then
  deletes the mp4s this plan doesn't play and fetches the ones it does
  (`scripts/bake/media.py`), checking each against its catalog duration. Disk on the box
  scales with one week's set, not with the catalog, so S3 can hold any number of song-render
  versions.
- **Target**: the coming Friday. Skipped if a set is already waiting, or if the live set
  went on air less than 4 days before that Friday (so a mid-week launch gets a full first
  week). `bake.sh --now` bakes a launch set that swaps in as soon as it's uploaded.
- **Songs**: the whole library in a seeded shuffle, each song **exactly once**, cut into
  **stretches of 2 or 3 songs**, one VOD each.
- **Marble bags**: idents and pieces are drawn from shuffled *marble bags*: an item with
  weight 3 puts 3 marbles in the bag, draws don't put them back, and an empty bag refills.
  So shares are exact per bag and nothing streaks the way independent dice rolls do.
- **Idents**: one per VOD from the ident bag, never the same one on two VODs in a row (the
  filler excepted), including from the last VOD back to the first.
- **Uncut vs cut**: each stretch is drawn **uncut** (75%, `UNCUT_SHARE` in
  `scripts/bake/plan.py`), one piece under every song, which is what the 600 s pieces are
  for, or **cut**: a hard cut to a new piece at each song boundary. Uncut needs a piece
  long enough; otherwise it's cut.
- **10-minute cap**: no piece stays on screen longer than `MAX_SEG` (600 s). A longer
  stretch is always cut, and a song that would still outrun the cap cuts mid-song.
- **Visuals**: each stretch first draws a **class** from the class bag in
  [`scripts/bake/weights.json`](scripts/bake/weights.json), then fills it from that
  class's own nested bags, **model → preset → item**:

  ```json
  {"hydra": {"weight": 1, "models": {"hydra": {"weight": 1, "presets": {"glass": 1, "fold": 1}}}},
   "godot": {"weight": 2, "default": true, "models": {"metro_rise": {"weight": 2}}}}
  ```

  Here a stretch is hydra 1 time in 3 and godot 2, and metro_rise gets 2 of godot's model
  marbles to every other model's 1. Weights are whole numbers; anything left out is `1`, `0`
  takes it off air. Models not listed go to the `default` class. A class holds either
  pieces or song renders, never both.
  - **Piece class (godot)**: uncut/cut as above. A slot only draws a piece long enough for
    it (the rest stay in the bag), never the same piece twice in a row, even across VODs
    and the loop seam. Each segment starts at a random in-point.
  - **Song-render class (hydra)**: each song with a render gets one of its renders (drawn
    by preset) under the whole song, from its first frame (a silent ident covers the
    opening), with no cap and no random in-point. Songs in the stretch without a render get
    pieces from the `default` class. A stretch with no rendered song can't draw hydra; the
    marble stays in the bag for a later stretch, so hydra keeps near its share while only
    part of the library is rendered. A render whose song's sha256 no longer matches the
    library, or that is shorter than the song, is dropped with a log line.
  - `plan.py --weights` overrides the file.
- **Titles**: each song's name is burned in as a `♪ Song Title` ASS subtitle that fades in
  and out. The VOD's YouTube title is `Song A / Song B (Render, Render)` (≤ 100 chars:
  every song kept, renders truncated with `...`); the description is the station blurb
  (`/etc/radio-blurb.txt`), the songs with links, and the render credits.
- **Encode**: per VOD, x264 `slow` CRF 18 with a 20 Mbps peak cap (`BAKE_PRESET`,
  `BAKE_CRF`, `BAKE_MAXRATE`), GOP 30, AAC 384 kbps 48 kHz, `+faststart` MP4. The cap keeps
  a set under ~58 GB. VODs are written atomically and skipped on a re-run, so a crashed
  bake resumes (unless the plan changed, which discards them).

Output: `/data/station/set-<seed>/` with `plan.json` + `vod-000.mp4…`, copied to
`$S3_SHOWS_URI/set-<seed>/`. At each swap, every set other than the live one and the one
waiting is pruned, locally and in S3.

## 🛰️ The station job

`scripts/station/station.py run`, hourly, idempotent and resumable at every step. State
lives in `/data/station/state.json` (atomic writes, `flock`).

- **Playlist**: created by the first run (public, `Danger Third Rail radio // Shocking
  Visuals!`, blurb as description) and announced on Telegram; the station is bound to it
  once in Studio. The box owns it: at each swap, anything that isn't the new set goes.
- **Uploads**: resumable, unlisted, category Music, not made for kids, no subscriber
  notification. The session URL is saved before any bytes go out, so a crash resumes
  instead of duplicating. YouTube's per-channel upload cap (`uploadLimitExceeded`) pauses
  uploads for 24 h; failed or rejected processing re-uploads.
- **Thumbnail**: once a VOD is processed it gets the station thumbnail
  ([`assets/station-thumbnail.jpg`](assets/station-thumbnail.jpg), installed on the box as
  `/etc/radio-thumbnail.jpg`; 50 quota units each). A rejected thumbnail alerts once and
  isn't retried.
- **Swap**: append the new set in order, then remove the old items, so the playlist is
  never empty. A swap interrupted halfway finishes on the next run; a playlist found out
  of order is left alone and alerted.
- **Redirect**: each run finds the station's live video (the channel's active broadcast
  with no bound ingest stream, via `liveBroadcasts.list`) and, when its ID differs from
  the last one set, rewrites the `radio.dangerthirdrail.com` bucket's 302 to
  `watch?v=<id>` and invalidates CloudFront (`RADIO_BUCKET`, `RADIO_CF_DISTRIBUTION_ID`
  override the defaults). No live station leaves the redirect as is.
- **Quota**: a swap is ~6,700 of the 10,000 daily units and deleting a set ~3,350, hence
  Friday + Saturday. `quotaExceeded` pauses everything until Pacific midnight.
- **Alerts** (Telegram, each once per incident): bake failure, not ready Thursday evening,
  swap overdue, upload cap, quota, repeated upload/processing failure, health check
  failed/recovered, redirect update failed, unexpected errors, one message per swap,
  and one per redirect change.

## 🛠️ Operating it

The [**runbook**](docs/go-live-runbook.md) is the source of truth for deploys and
first-time setup. The greatest hits:

```bash
# what's live, what's waiting, upload/processing progress
ssh radio-playout 'sudo python3 /opt/radio/scripts/station/station.py status'

# run the station job now (uploads, swap if due) and watch it
ssh radio-playout 'sudo systemctl start radio-station.service; journalctl -u radio-station -f'

# bake by hand (normally Wednesday's timer does it)
ssh radio-playout 'sudo systemctl start radio-station-bake.service'
ssh radio-playout 'journalctl -u radio-station-bake -f'
```

**Deploys.** The box runs a checkout of the `release` branch in `/opt/radio`: merge `main`
→ `release` (a regular merge, never a squash), push, then `git pull` there. Ship bake
changes before Wednesday 03:00 PT.

**Disk.** `/data/catalog` is its own 100 GB Hetzner volume (`radio-catalog`, mounted by
UUID in `/etc/fstab`, `nofail`); it holds only the current plan's mp4s (see **Media**).
Sets and music stay on the 150 GB root disk, where the bake needs `BAKE_MIN_FREE_GB` (70)
free. Grow the volume with `hcloud volume resize`, then `resize2fs` on the box.

## 🧪 Tests

Decoded-media fixtures and an in-memory YouTube exercise the planner, the encode and the
station job without touching YouTube:

```bash
uv run --with pytest python -m pytest scripts/bake/tests scripts/station/tests -q
```

## 🩹 Scar tissue

Things this station learned the hard way, and the design they left behind:

- **2:17 of dead air.** One "mp3" was actually AIFF/PCM; the concat demuxer can't switch
  decoders mid-stream and decoded it to nothing. Every song is now decoded to identical
  PCM and clamped to its planned slot before concat.
- **YouTube's playlist reads lag its writes.** Right after a swap, `playlistItems.list`
  still returned half the new set. The health check waits 30 minutes after a swap.
- **A set is big.** Uncapped CRF 18 put one 1080p60 render at 39 Mbps; two weeks of that
  doesn't fit on the box. Hence the 20 Mbps peak cap (YouTube re-encodes to far less).
- **YouTube starves 1080p.** A 1080p60 upload at 18 Mbps came back as 5 Mbps AV1/6 Mbps
  H.264, and the particle renders turned to mush. The same clip upscaled to 1440p got
  VP9 at 11–14 Mbps and kept its detail, so the bake upscales the 1080p catalog to 1440p.
- **No 301s, ever.** Browsers cache 301s forever; the redirect is a 302.

## 📚 More docs

- [Runbook](docs/go-live-runbook.md): content, first-time setup, deploys, kill switch
- [Music library tools](scripts/library/README.md): sync, normalization, silence cleanup
- [Design specs and plans](docs/superpowers/): the station design and its predecessors
- [TODO.md](TODO.md): content and infrastructure roadmap

---

## 🦴 Fossil record

<details>
<summary>📡 The daily live broadcast (June → November 2026)</summary>

Before the station, the box streamed a pre-baked six-hour show to YouTube Live every day,
12:00–18:00 PT, and a Railway monitor owned the broadcast. Every night a 03:00 bake
planned a ~6.3 h show and stream-copied it over RTMP; at 11:45 a 16-minute countdown went
up, and the monitor created the day's broadcast, released the music only once YouTube
reported it `live` with an active stream, and flipped `radio.dangerthirdrail.com` between
an offline title card and that day's new video ID (a reconciled S3 routing rule + a
CloudFront invalidation). Its lessons: never let the encoder starve ("the stream dies
after ~30 s"); bind broadcasts by stream key with pinned metadata, not cloned from the
newest broadcast (a test key once hijacked production); create broadcasts with
`enableMonitorStream` off (403 `invalidTransition`); give scripted clients a real user
agent behind Cloudflare. Its code (`scripts/broadcast/`, `scripts/bake/opening.py`, `monitor/`) was removed at
the station cutover; it lives in git history.

</details>

Before vxstory, this station was a **Godot Galton board** (a bean machine raining balls
into a bell curve, with live chat reactions) streamed 24/7 from Railway. Its code is still
here; its Railway `galton-stream` service and volume were deleted on 2026-10-18.

<details>
<summary>🎲 Galton board simulator (Godot 4.4+)</summary>

Balls spawn from a funnel, bounce through 12 rows of pegs between concave walls, and
collect in bins that blend the colors of every ball they catch (2–3 random colors per
round). A histogram overlay tracks the curve, pegs flash when touched, and the board
resets after 472–512 balls.

```bash
godot --path . --main-scene main.tscn   # ESC quits
```

**Chat IPC.** A Python chat service writes a JSON array of events to `/tmp/chat_events.json`
(`CHAT_EVENTS_FILE`) atomically (write `.tmp`, rename); Godot reads and deletes it every
second.

```json
[
  {"type": "join", "name": "UserName", "time": 1712345678.9},
  {"type": "message", "name": "UserName", "text": "hello!", "time": 1712345678.9},
  {"type": "gift", "name": "UserName", "amount": "$10", "time": 1712345678.9}
]
```

```bash
python3 scripts/mock_youtube.py [--joins-only|--gifts-only] [--interval 3] [--burst 5]
YOUTUBE_API_KEY=... YOUTUBE_VIDEO_ID=... python3 scripts/chat_poller.py
```

**Music.** `start.sh` synced MP3s from `S3_MUSIC_BUCKET` to `/data/mp3`;
`scripts/music_player.py` decoded a shuffled loop to raw PCM in `/tmp/audio_pipe` for
FFmpeg and wrote the title to `/tmp/current_song.txt`, which `scripts/song_display.gd`
showed as "♪ Song Title" (full opacity 5 s, fading to 0.4 over 10 s).

**Container.**

```bash
docker build -t galton-stream .
docker run -e YOUTUBE_STREAM_KEY=... -e S3_MUSIC_BUCKET=s3://bucket/path/ \
           -e AWS_ACCESS_KEY_ID=... -e AWS_SECRET_ACCESS_KEY=... galton-stream
```

Godot ran headless under Xvfb, captured by FFmpeg at 720p30 with audio.

**Recovery escalation.** The old monitor polled galton-stream's `/health` every 120 s:
1 fail → fallback image stream, 5 → container restart, 6 → Railway redeploy, 7 → alert.

</details>

<details>
<summary>🎞️ Raw-pipe video player (scripts/playout/), the pre-bake prototype</summary>

The first vxstory playout mirrored the music architecture: `video_player.py` decoded
catalog pieces to raw frames in `/tmp/video_pipe`, and `playout.sh` ran a master ffmpeg
muxing video pipe + audio pipe + a `drawtext` song title to FLV (a file, or RTMP when
`YOUTUBE_STREAM_KEY` is set).

Its key idea was the **pacer**: one wall-clock thread owns every write to the video pipe,
emitting the latest decoded frame at a 60 fps ceiling from an always-full slot, so the
master ffmpeg never starves (the fix for "stream dies after ~30 s"). Cuts happened at the
first song boundary after `DWELL_SEC`, through a random ident.

```bash
DWELL_SEC=900 CATALOG_DIR=./catalog OUTPUT=./playout_test.mp4 scripts/playout/run_local.sh
```

| Variable | Default | Description |
|---|---|---|
| `CATALOG_DIR` | `./catalog` | Dir containing mp4s + `catalog.json` |
| `VIDEO_PIPE` / `AUDIO_PIPE` | `/tmp/video_pipe` / `/tmp/audio_pipe` | Named pipes into the master ffmpeg |
| `SONG_FILE` | `/tmp/current_song.txt` | Song-boundary detection + drawtext overlay |
| `DWELL_SEC` | `900` | Minimum piece play time before a boundary can cut it |
| `OUTPUT` | `./playout_test.flv` | File path, or RTMP URL (auto when `YOUTUBE_STREAM_KEY` set) |

Start pipe writers first and the master ffmpeg last: pipe opens block until both ends exist.

</details>
