# CatHub Podcast - AGENTS.md

## What
YouTube channel producing animated cat podcast episodes. Simba and Meow characters discuss cat life in a podcast format.

## Tech Stack
- Python 3.11+
- edge-tts >= 7.2.0 (voice generation (plain text; pauses via split + silence join))
- Groq API (llama-3.1-70b-versatile for script generation)
- moviepy (video assembly)
- Pollinations.ai (background images)
- YouTube Data API v3 (upload via OAuth2)
- Kaggle GPU (free XTTS, VibeVoice, SadTalker - 30hr/week per account)

## Key Files
- automation/generate_short.py - Shorts generator (1080x1920 vertical, 6 topics)
- automation/generate_episode.py - Long episode generator (1920x1080 horizontal)
- automation/youtube_upload.py - YouTube OAuth2 upload
- automation/youtube_token.pickle - NEVER COMMIT
- automation/client_secret.json - NEVER COMMIT
- automation/downloaded_images/ - Pre-cached 11 podcast studio backgrounds
- automation/kaggle_gpu/ - Kaggle GPU module (multi-account, budget tracking, retry)
- automation/kaggle_integration.py - Kaggle wrapper (VibeVoice, SadTalker, SDXL)
- automation/fallback_generator.py - Audio/video with Kaggle -> Colab -> EdgeTTS fallback

## How to Deploy
1. Push to master branch
2. GitHub Actions triggers daily_shorts.yml (Mon-Fri 10AM UTC) or weekly_long.yml (Monday 10AM UTC)
3. Workflow runs generate_short.py or generate_episode.py
4. Video uploaded to YouTube as private, then published

## How to Run Locally
```
cd automation
pip install edge-tts>=7.2.0 groq moviepy requests
export GROQ_API_KEY=your_key_here
python generate_short.py
```

## Known Issues
1. EOFError on youtube_token.pickle: Fix applied in all 3 files (catches EOFError and pickle.UnpicklingError)
2. edge-tts version: MUST be >= 7.2.0 for SSML support. Older versions fail silently.
3. Groq model: Must be llama-3.1-70b-versatile. Other models return 404.
4. Picsum backgrounds fail sometimes: 11 images pre-cached in downloaded_images/

## Environment
- GROQ_API_KEY: Required for script generation (set in GitHub Actions secrets)
- YouTube OAuth: client_secret.json + youtube_token.pickle in automation/
- Kaggle GPU: Credentials hardcoded in kaggle_gpu/accounts.py (no env setup needed)

## YouTube Schedule
- Shorts: Mon-Fri 10AM UTC (vertical 1080x1920, 6 topics per day)
- Long-form: Monday 10AM UTC (horizontal 1920x1080)

## .gitignore
automation/youtube_token.pickle
automation/client_secret.json
automation/__pycache__/
output/
automation/downloaded_images/

## Pipeline Update (2026-12-18)

All items below are pushed to master and verified (episode E2E 24/24 checks, shorts smoke all-pass).

### generate_episode.py
- `sanitize_spoken_text()` strips URLs/emails before TTS AND subtitles - nothing URL-like is spoken or shown on screen.
- Pauses: written pauses (..., --) become real silence; inter-line gap `GAP_SECONDS = 0.22`; exact segment times recorded in `timeline.json` (read first by `get_segment_times`).
- Multi-camera: `plan_shots()` cuts like a real podcast - the base scene is the two-cat podcast-desk wide (`cam_wide_duo_72.jpg`: Simba + Meow at the desk), and every Speaker 1/2 line gets a closeup of whichever cat is talking (Speaker 1 -> simba, Speaker 2 -> meow). Wide only for the first/last line and non-cat speakers (Imti/Zulfi/unknown) - no more laugh/streak wide forcing. Sources in `automation/camera_images/`; `CAMERA_POOLS` prefers `cam_wide_duo_*`, then legacy `cam_wide_*` fallback, then closeups; bottom 8% crop removes image-watermarks.
- Subtitles burned in `create_video` via `add_subtitles(video_with_subs ...)` BEFORE intro/outro concat (SRT cue times are audio-based; intro +4s is prepended after).
- Encode: 1080p libx264 `-preset medium -crf 19`.

### generate_short.py
- Plain-text edge-tts (no SSML), sanitized spoken text, watermark crop `iw:ih*0.92`, it-based zoompan push-in, `-preset medium -crf 19` (was ultrafast/crf28).

### Quick checks before pushing
- `py -m py_compile automation/generate_episode.py automation/generate_short.py`
- Dev-machine E2E helpers (not in repo): full episode pipeline + shorts smoke test - both all-pass as of 2026-12-18 (re-verified 2026-12-19 after the speaker-focused shot rework).

### Camera images
`automation/camera_images/` holds the static camera sources used by the multi-camera renderer: the two-cat podcast-desk wide `cam_wide_duo_72.jpg` (preferred for every wide shot), legacy `cam_wide_*` fallbacks, and the Simba/Meow closeups. Keep filenames stable - `CAMERA_POOLS` matches prefixes in order: `cam_wide_duo_`, `cam_wide`, `cam_closeup_simba`, `cam_closeup_meow`.
