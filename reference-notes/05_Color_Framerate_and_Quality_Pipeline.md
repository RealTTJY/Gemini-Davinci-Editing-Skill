# Color Grading, Framerate & Zero-Pixelation Export Pipeline

> Verified hands-on in DaVinci Resolve Studio 21.2 + `ffmpeg` / `yt-dlp` on `TiktokAnna`, `Anna` (`4K60`), and `Lucielle` (`4K60`).

---

## 1. Why Quality Degrades (and How to Keep Zero Pixelation)

| Problem | Root Cause | Solution Verified Here |
| :--- | :--- | :--- |
| Blurry/soft character faces | Zooming a `16:9` clip `3.16×` up to fill `9:16` vertical | Use **4K vertical (`2160×3840`)** with **Centered Widescreen (`Scale to Fit`)**. A `3840×2160` source downscales `1.78×` to `2160×1215` (supersampling!). |
| Muddy gradients / macroblocking in dark scenes | Low bitrate YouTube `1080p` re-uploads + heavy post-grade | Pull **true `4K 60fps`** streams (`yt-dlp` format `628` m3u8 / `315` VP9 / `401` AV1), or native `2340×1080` Kuro renders. |
| Choppy motion when mixing `30 fps` official trailers into `60 fps` | Frame duplication (`Nearest`) | Enable **Optical Flow** (`item.SetProperty("RetimeProcess", resolve.RETIME_OPTICAL_FLOW)` + `MOTION_EST_ENHANCED_BETTER`) on all `<50 fps` clips. |
| Resolve Deliver crashes / OOM on `4K60 VP9` | Decoding multiple `3840×2160 60fps` VP9/AV1 cuts inside `2160×3840` Deliver RAM | Render cuts/composite via `ffmpeg` (`libx264` CRF 12 intermediates → `concat` with `fps=60,setsar=1`) or pre-transcode VP9 to H.264/ProRes before Resolve Deliver. |

---

## 2. Color Grading Without Crushing Detail (`StudyRef.mp4` Look)

`@emiyaavfx`'s warm amber/crimson cinematic look keeps skin luminous and shadows clean:
1. **Lift / Offset (Shadows):** Pull shadows down just enough for rich black contrast (`Offset: -0.02, -0.022, -0.018`), never crushing hair/coat detail into pure `0,0,0`.
2. **Gain / Slope (Highlights):** Slightly boost warmth on sunset/amber scenes (`Slope: 1.05, 1.01, 0.98`) or crimson-gold contrast (`Slope: 1.06, 1.00, 1.02` for Anna).
3. **Gamma / Power (Midtone Pop):** Push midtone contrast subtly (`Power: 1.04, 1.05, 1.07`) + `Saturation: 1.12–1.14`.
4. **In DaVinci Resolve Python API (`SetCDL`):**
   ```python
   item.SetCDL({
       "NodeIndex": "1",
       "Slope": "1.05 1.01 0.98",
       "Offset": "-0.02 -0.022 -0.018",
       "Power": "1.04 1.05 1.07",
       "Saturation": "1.12",
   })
   ```
5. **Subtle Highlight Halation / Soft Glow (AE Feel):**
   - In Fusion/Color: apply a subtle **Soft Glow** or **Halation** (`Gain ~0.15–0.25`) targeting only the brightest highlights (sunsets, eyes, sword slashes) *before* final Rec.709 output—gives that silky After Effects bloom without blurring midtones.

---

## 3. Clean `ffmpeg` 4K60 Master & TikTok Export Recipes

### A. Concatenating Mixed `59.94 fps` / `60 fps` Segments Safely
Always normalize SAR and framerate per input before `concat` so timestamps never stall or drift:
```powershell
# Inside filter_complex for each segment i:
[$i`:v]fps=60,setsar=1,setpts=PTS-STARTPTS[v$i];
```

### B. 4K Vertical Master (`2160×3840 @ 60fps` SDR)
Best for local archive and desktop TikTok tests where maximum sharpness matters:
```powershell
ffmpeg -y -i input.mp4 -c:v libx264 -preset medium -crf 15 -pix_fmt yuv420p -colorspace bt709 -c:a aac -b:a 256k -ar 48000 -movflags +faststart out_4k60.mp4
```

### C. TikTok-Tuned `1080p60` (`1080×1920 @ 60fps` — Prevents Harsh Server Re-Encode)
TikTok caps playback at `1080×1920 @ 60fps`; feeding a clean `10–15 Mbps` High@L4.2 BT.709 `.mp4` avoids aggressive re-compression artifacts:
```powershell
ffmpeg -y -i master.mp4 -vf "scale=1080:1920:flags=lanczos" -c:v libx264 -preset slow -profile:v high -level:v 4.2 -crf 17 -maxrate 15M -bufsize 30M -pix_fmt yuv420p -colorspace bt709 -c:a aac -b:a 192k -ar 48000 -dn -movflags +faststart tiktok_1080p60.mp4
```

### D. HDR10 (`10-bit HEVC`) vs Dolby Vision
- **SDR game captures (`8-bit Rec.709`)** cannot magically gain native Dolby Vision dynamic highlights (`dovi` RPU requires native 10/12-bit HDR mastering + `.rpu` metadata or a Dolby Vision license).
- Maximum open HDR from SDR via `ffmpeg` is **10-bit HDR10 (`BT.2020 PQ`, `yuv420p10le`, `-tag:v hvc1`)**, best saved for HDR screens—use **8-bit Rec.709 `.mp4`** for consistent colors across all TikTok mobile/desktop viewers.
