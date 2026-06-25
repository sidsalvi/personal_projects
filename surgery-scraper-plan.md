# Plan: Surgery Video Scraper → Transcribe → Google Drive

## Context
The goal is a tool that (1) discovers surgery videos on **YouTube**, (2) gets a
transcript — **using the video's existing captions when available, and only falling back
to a cloud transcription API (OpenAI Whisper) when no captions exist** — and (3) saves the
**transcripts, metadata, and the source media** to **Google Drive**. Scope is a
**one-off batch** run driven by a config of search terms / channels — not a scheduled
service. Greenfield project, built from scratch.

Intended outcome: run one command with a config file, and end up with a Drive folder
containing, per video, the media file, a transcript (txt + srt), and a metadata JSON.

## Stack
- **Python 3.11+** (best ecosystem for yt-dlp + Whisper + Google APIs)
- **yt-dlp** — YouTube search, metadata, and audio/video download
- **ffmpeg** — audio extraction + chunking (system dependency)
- **openai** SDK — Whisper transcription (`whisper-1`)
- **google-api-python-client** + **google-auth** — Drive upload (OAuth user creds or service account)
- **pydantic** + a YAML config — typed config & per-video manifest

## Project layout
```
surgery_scraper/
  config.yaml              # search queries / channel URLs, limits, output options
  requirements.txt
  .env.example             # OPENAI_API_KEY, GOOGLE creds path / Drive folder id
  src/
    main.py                # CLI entrypoint / orchestrator
    discover.py            # yt-dlp search & enumeration -> list of video records
    captions.py            # detect + fetch existing YouTube captions (manual > auto), -> txt+srt
    download.py            # download audio (+ optional video), extract/normalize audio
    chunk.py               # split audio to <25MB / ~10-min pieces for the API limit
    transcribe.py          # OpenAI Whisper FALLBACK: stitch chunks w/ time offsets -> txt+srt
    drive.py               # auth + create folders + upload files
    state.py               # processed-ids ledger (JSON) to skip re-work on rerun
    models.py              # pydantic models: VideoRecord, Manifest
  output/                  # local staging before upload (gitignored)
  state.json               # dedupe ledger (gitignored)
```

## Pipeline (orchestrated in `main.py`)
For each query/channel in `config.yaml`:
1. **Discover** (`discover.py`): use yt-dlp in `--flat-playlist`/search mode
   (`ytsearchN:<query>` and channel/playlist URLs) to collect video IDs + metadata
   (title, url, channel, duration, upload date). Apply filters (max duration, max count
   per query). Skip IDs already in `state.json`.
2. **Captions-first** (`captions.py`): probe the video for existing captions via yt-dlp
   (`--list-subs`). Prefer human/manual subtitles, then fall back to YouTube
   auto-generated captions. If found, download them (prefer `en`, configurable) and
   convert to `transcript.txt` + `transcript.srt`, recording `transcript_source: captions`
   (and whether manual vs auto). **Skip steps 3–5 (download/chunk/Whisper) for this video.**
   Only if no captions exist do we proceed to the transcription fallback below.
3. **Download** (`download.py`, fallback only): yt-dlp downloads bestaudio (and best video
   if media-archiving is enabled). Extract/normalize audio to 16kHz mono mp3 via ffmpeg.
   (Note: media-archiving may still require a download even when captions were used —
   handled independently from transcription.)
4. **Chunk** (`chunk.py`, fallback only): Whisper API caps uploads at **25MB**. Split long
   audio into ~10-minute segments on silence/time boundaries, tracking each chunk's offset.
5. **Transcribe** (`transcribe.py`, fallback only): send each chunk to `whisper-1`
   (`response_format=verbose_json` for timestamps). Shift segment timestamps by the
   chunk offset, concatenate, emit `transcript.txt` + `transcript.srt`, and record
   `transcript_source: whisper`.
6. **Persist + Upload** (`drive.py`): build `metadata.json` (source url, channel,
   duration, upload date, video id, **transcript_source** [captions-manual / captions-auto /
   whisper], model if whisper, run date) and create a per-video Drive subfolder under a
   configured parent folder; upload media (if enabled), `transcript.txt`, `transcript.srt`,
   `metadata.json`.
7. **Record** (`state.py`): append the video id to `state.json` so reruns are idempotent.

## Key implementation notes
- **Captions-first is the default** and the primary cost saver: most videos with captions
  never hit the Whisper API, so no download/chunk/upload of audio for those. Config flag
  `caption_preference: [manual, auto]` controls which caption types are acceptable;
  `language: en`. Whisper is strictly the fallback when no acceptable captions exist.
- **Whisper 25MB limit** is the main correctness trap on the fallback path → chunking +
  timestamp stitching is mandatory for full-length surgical videos (often 30–90 min).
- **Resilience:** retry with backoff on download/API failures; process videos
  independently so one failure doesn't abort the batch; log a per-video status summary.
- **Drive auth:** default to OAuth user credentials (`credentials.json` → token cache)
  writing into a configurable parent folder id; support a service account as an
  alternative.
- **Legal/ToS:** add a README note that this is intended for educational/research use;
  respect YouTube ToS and copyright; media-archiving is opt-in.

## Files to create
All new (greenfield): the layout above, plus `README.md` and `.gitignore`
(ignoring `output/`, `state.json`, `.env`, creds/token files).

## Verification
1. `pip install -r requirements.txt`; ensure `ffmpeg` and `yt-dlp` are available.
2. **Dry run discovery:** run with `--dry-run` on a few queries (e.g.
   `ytsearch3:laparoscopic cholecystectomy`, `ytsearch3:laparoscopic appendectomy`,
   `ytsearch3:splenectomy`) and confirm each lists 3 video records with metadata, no downloads.
3. **Captions path (default):** point config at a video that has captions; confirm
   `output/<id>/` gets `transcript.txt`/`transcript.srt` with `transcript_source:
   captions-*` in `metadata.json`, and that **no audio download / Whisper call** occurred.
4. **Whisper fallback path:** point config at a video with captions disabled/absent;
   confirm it downloads audio and produces a Whisper transcript with
   `transcript_source: whisper`.
5. **Chunking (fallback):** run the fallback on one long (>25MB audio) video; confirm
   multiple chunks are created and the stitched SRT timestamps are continuous across
   boundaries.
6. **Drive upload:** confirm a per-video subfolder appears in the target Drive folder with
   all expected files; re-run and confirm the video is skipped via `state.json`.
