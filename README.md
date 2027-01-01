# RIXARA.EXE (RUNNING BARELY) — Source Assets

Source pack for the mini-doc: trimmed clips, music, and web captures.

## Layout

- `rixara_assets/clips/` — 20 trimmed MP4s, H.264 1920x1080@60 + AAC 48 kHz stereo, 0.5 s pad each side
- `rixara_assets/music/` — 3 DDLC OST tracks (MP3 48 kHz stereo)
- `rixara_assets/web/` — 4 web captures, 1920x1080 PNG
- `rixara_assets_SOURCES.md` — source URLs, timestamps, durations

## Clip list

| ID | Source | Timestamp | Duration |
|----|--------|-----------|----------|
| C01 | 264WTOu5i5I | 00:00:10–00:00:21 | 12.0 s |
| C02 | 264WTOu5i5I | 00:02:39–00:02:54 | 16.0 s |
| C03 | 4AGnvSxxj4M | 02:38:49–02:39:06 | 18.0 s |
| C04 | oGGWD61u9rU | 00:02:35–00:02:46 | 12.0 s |
| C05 | M7VdxNZpMmg | 01:55:13–01:55:31 | 19.0 s |
| C06 | M7VdxNZpMmg | 01:17:34–01:17:53 | 20.0 s |
| C07 | CDsC46kYsh8 | 01:08:40–01:09:11 | 32.0 s |
| C07b | CDsC46kYsh8 | 01:16:30–01:16:43 | 14.0 s |
| C08 | dAZcao0uqv4 | 04:10:49–04:11:06 | 18.0 s |
| C09 | xQd2mmR1fGc | 00:30:19–00:30:41 | 23.0 s |
| C10 | I2WIqAggDX4 | 00:03:19–00:03:36 | 18.0 s |
| C11 | 4AGnvSxxj4M | 00:06:49–00:07:13 | 25.0 s |
| C12 | M7VdxNZpMmg | 01:31:29–01:31:49 | 21.0 s |
| C13 | a17dPB9ChaI | 00:25:20–00:25:39 | 20.0 s |
| C14 | M7VdxNZpMmg | 02:03:04–02:03:29 | 26.0 s |
| C15 | 4AGnvSxxj4M | 02:36:29–02:36:51 | 23.0 s |
| C16 | a17dPB9ChaI | 04:34:20–04:34:41 | 22.0 s |
| C17 | 4AGnvSxxj4M | 00:00:00–00:00:09 | 9.5 s |
| C18 | M7VdxNZpMmg | 00:00:00–00:00:08 | 8.5 s |
| C20 | dAZcao0uqv4 | 00:45:27–00:45:43 | 17.0 s |

Notes: C17/C18 start at 00:00:00 so they have no pre-roll (0.5 s shorter). There is no C19 in the source list.

## Addon clips (from the deep-cut guide)

`rixara_assets/clips_addon/` holds 57 extra clips mined from the *Rixara Addon Guide*:
`B01`–`B28` (bonus, lore, tech flexes, comedy, the YouTube-editor roast, heart/community),
`S01`–`S16` (Part 2 emotional/deep-cut material), plus sub-beats the guide lists inside a single
ID (`B05b`, `B07b`, `B07c`, `B10b`–`B10d`, `B15b`, `B15c`, `B18b`, `B28b`, `B28c`, `S12b`, `S15b`, `S16b`).

- Format: H.264 1080p + AAC, same 0.5 s pad each side
- Every file is under 100 MB (GitHub's hard limit); the longest clips are bitrate-capped
- `rixara_assets/clips_addon/manifest.csv` — clip_id, video_id, source_url, start_tc, end_tc, seconds, note

Notes:
- 57 files for 44 guide IDs: the guide packs several distinct moments under one ID, and each was cut
  separately so nothing is lost (e.g. `B05` is the 5.5-min Teto filter demo, `B05b` is the sung
  *Escape from the City* beat inside it).
- `B01` is a YouTube Short, so it is vertical (1080x1920).

## Late-2026 Shorts pack (`rixara_assets/shorts_raw/`)

19 source clips for the Shorts pack, cut from two late-2026 VODs
(`TT3ZstdJSs8` and `7LAzGlwvY1I`) with a ~2 s pad on each side.

- 19 MP4s + `manifest.csv` (filename, duration_s, resolution, size_mb, source, start_tc, end_tc, note)
- H.264 High, 1920x1080, yuv420p, 60 fps; AAC 192k, 48 kHz stereo
- CRF 22; 577 MB total, every file under 80 MB (largest SH04 at 61 MB)

## Shorts pack, Batches 2–5 (`shorts_raw_b2/` … `shorts_raw_b5/`)

74 clips cut from 10 late-2026 VODs with the ±5 s buffered ranges preserved.

| Folder | Clips | Size |
|--------|-------|------|
| `shorts_raw_b2/` | 25 | 601 MB |
| `shorts_raw_b3/` | 22 | 781 MB |
| `shorts_raw_b4/` | 12 | 380 MB |
| `shorts_raw_b5/` | 15 | 517 MB |

## Shorts pack, Batches 7 & 8 (`shorts_raw_b7/`, `shorts_raw_b8/`)

40 more clips from 6 VODs.

| Folder | Clips | Size | Largest |
|--------|-------|------|---------|
| `shorts_raw_b7/` | 18 | 657 MB | 83.2 MB (B7-05a) |
| `shorts_raw_b8/` | 22 | 871 MB | 89.6 MB (B8-10) |

Each shorts folder carries a `manifest.csv` with
`file,url,start,end,raw_start,raw_end,duration_sec,resolution,filesize_bytes`.

## Shorts pack, Batches 9 & 10 (`shorts_raw_b9/`, `shorts_raw_b10/`)

| Folder | Clips | Size | Largest |
|--------|-------|------|---------|
| `shorts_raw_b9/` | 45 | 1.64 GB | 89.5 MB (B9-03_b) |
| `shorts_raw_b10/` | 36 | 1.68 GB | 85.7 MB |

Manifest columns for these two batches: `filename,vod_id,start,end,duration_sec,size_mb`.

**Sensitive source note:** the four clips from VOD `Et2NyY272wk`
(`B9-15_a`, `B9-15_b`, `B9-15_c`, `B9-18_d`) were **re-encoded** (not stream-copied)
so the output contains exactly the requested range and no pre-roll packets.
No requested range in either batch overlaps 02:16:25 or 02:18:20 of that VOD.
