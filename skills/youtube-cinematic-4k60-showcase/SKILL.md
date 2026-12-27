---
name: youtube-cinematic-4k60-showcase
description: >-
  Workflow for YouTube 4K 60fps horizontal (3840x2160) travel, trip, and
  cinematic showcase videos in DaVinci Resolve Studio, yt-dlp, and ffmpeg.
  Covers locked 60fps timeline creation, targeted 4K60 B-roll extraction,
  story-to-beat-drop pacing, and high-bitrate YouTube 4K60 export.
---

# YouTube Cinematic 4K 60fps Horizontal Showcase

> **Context & Instructions Only:** This skill guides AI agent workflows in DaVinci Resolve Studio, `yt-dlp`, and `ffmpeg`. It is not an MCP server or Resolve plugin.

---

## 1. Timeline Setup (DaVinci Resolve Locks FPS at Creation)
Always set `60` fps **before** creating the timeline (Resolve cannot change timeline FPS after creation):
- `timelineResolutionWidth = "3840"`, `timelineResolutionHeight = "2160"` (`16:9` 4K UHD)
- `timelineFrameRate = "60"`, `timelinePlaybackFrameRate = "60"`
- Enable `useCustomSettings = "1"` on the timeline and call `SaveProject()`.

---

## 2. Targeted 4K 60fps B-Roll Sourcing (`yt-dlp` + Pexels)
- Verify true `3840×2160 @ 60fps` streams first (`yt-dlp -F`)—many titles claiming `4K 60fps` only serve `2160p30`. Prefer `315` (VP9), `401` (AV1), or `628` (`m3u8` avoids occasional `403 Forbidden` on `https`).
- Extract only needed `15–40s` segments instead of multi-GB full videos:
  ```powershell
  yt-dlp --ffmpeg-location <ffDir> -f "628+140/315+140/401+140" --download-sections "*15:00-15:35" --force-keyframes-at-cuts --merge-output-format mp4 -o "<name>.%(ext)s" "<url>"
  ```
- For copyright-free YouTube uploads, pair with **Pexels** 4K stock (use `RETIME_OPTICAL_FLOW` in Resolve if stock is `24/30 fps`).

---

## 3. Story-to-Drop Pacing Structure
- **0–40s (Story / Travel Setup):** User's personal journey clips (arrival, transit, voiceover/ambient) building anticipation.
- **Drop (`~40s+`) + Location Title Reveal:** Hard beat-drop cut into sweeping 4K aerial/hyperlapse skyline + bold tracked title (`Screen` blend or `Text+`) → rhythmic landmark showcase (`60 fps` smooth motion, warm/natural Rec.709 grade).

---

## 4. High-Bitrate YouTube 4K60 Export
- **Resolve Deliver:** `H.264` or `H.265` at `3840×2160 @ 60fps` (`45–80 Mbps` for YouTube 4K60 SDR).
- **`ffmpeg` Fallback (avoids Resolve VP9 OOM crashes):** Normalize `fps=60,setsar=1`, `libx264 -preset medium -crf 15 -pix_fmt yuv420p -colorspace bt709 -c:a aac -b:a 320k -ar 48000 -movflags +faststart`.
