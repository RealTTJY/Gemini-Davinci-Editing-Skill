---
name: shortform-kinetic-typography-edit
description: >-
  Self-contained editing and Fusion workflow for After Effects-style short-form
  kinetic typography, transparent/blend-mode text, same-word font morphing,
  3-layer character depth masking, anatomy-aligned negative-space placement, and
  zero-pixelation 4K60 vertical/centered-widescreen delivery in DaVinci Resolve
  Studio and ffmpeg. Use when creating TikTok/Reels/Shorts anime, game, or
  character edits even without a reference video.
---

# Short-Form Kinetic Typography & Depth-Masked Edit (AE-Style in Resolve)

> **Context & Instructions Only:** This skill guides AI agent editing workflows in DaVinci Resolve Studio, Fusion, and `ffmpeg`. It is not an MCP server or Resolve plugin.

---

## 1. Visual Philosophy (Why High-End Edits Look "Expensive")
1. **Never block the subject's eyes, nose, or mouth.** Place text in negative space, body-line pockets, or split left/right tunnels.
2. **Text lives at a real Z-depth.** Tuck parts of words behind eyelids, gloved hands, hair, hats, or capes using a 3-layer sandwich.
3. **Text inherits scene lighting.** Use `Overlay`, `Soft Light`, or `Multiply` blend modes instead of flat opaque white.
4. **Font changes carry emotional pacing.** Pair contrasting weights (`Wide Bold All-Caps` + `Editorial Serif` + `Handwritten Script`), or morph the *same word* across fonts on consecutive beats.
5. **Preserve sharpness & framerate.** Never upscale `16:9` 3× to blur faces—use `2160×3840 @ 60fps` centered-widescreen supersampling + Optical Flow.

---

## 2. Transparent Text & Blend Modes
Avoid muddy low-opacity white. Use contrast-preserving `CompositeMode` + subtle drop shadow:

| Effect | Blend Mode | Resolve Constant | Typical Opacity |
| :--- | :--- | :--- | :--- |
| Sky/sand texture bleeding through white text | Soft Light / Overlay | `resolve.COMPOSITE_SOFTLIGHT` / `COMPOSITE_OVERLAY` | `65%–85%` |
| Warm gold text fused onto metal/coat/skin | Overlay (`#F5C76B`) | `resolve.COMPOSITE_OVERLAY` | `75%–90%` + `SoftGlow` |
| Dark crimson shadow text on red fabric | Multiply (`#A81820`) | `resolve.COMPOSITE_MULTIPLY` | `80%–100%` |
| Neon cursive / glowing titles | Screen / Add | `resolve.COMPOSITE_SCREEN` / `COMPOSITE_ADD` | `100%` (black bg vanishes) |

---

## 3. Font Switching & Kinetic Patterns
- **Same-Word Beat Morph:** Hold exact `(X, Y)` coordinates in open sky/background across 3 beat sub-clips (`~0.55s + 0.55s + 0.90s`): `ALL-CAPS SERIF` → *`Italic Serif`* → `Handwritten Script` → gentle fade-out.
- **Mixed-Font Phrase Pairing:** Setup words in clean `Serif` / thin tracked sans; emotional punch word in `Wide Bold Caps` or colored `Script` (`#E05678` coral-pink or `#E6243A` crimson).
- **Floor Perspective Reflection:** Duplicate `Text+` → `DVE` (`FlipVertical`, `X Rotation ~65°`) → `Blur (3.5)` → `Merge (Multiply, Blend 0.45)` under kneeling/standing subjects.

---

## 4. Character Anatomy & Negative-Space Placement
- **Body-Angle Alignment:** When a character lies diagonally or raises an arm/weapon, set `RotationAngle` (`~-32°` to `+32°`) parallel to the limb/shoulder line with `20–40px` breathing room.
- **Five Safe Pockets:**
  1. **Empty Corner / Sky Pocket:** Stacked 2–3 word blocks in dark/open corners.
  2. **Two-Character Gap:** Single glowing word in the corridor between two facing characters.
  3. **Split-Frame Tunnel:** Left/right (`MY` ... `LIFE`) or top/bottom (`PLEASE` / `LET ME MOVE ON`) framing a small central silhouette.
  4. **Limb / Gesture Enclosure:** Small tracked serif tucked between pointing fingers or between standing boots.
  5. **Horizon / Cliff Sky:** Centered typography in empty upper sky above a wide sunset silhouette.
- **Hiding Baked-In Subtitles (Centered Widescreen):** In `2160×3840` (`Scale to Fit`), place solid black matte bars (`Normal` blend, never `Screen`) over top (`y = 0..1470`) and bottom (`y = 2370..3840`) to mask game subtitles cleanly.

---

## 5. Depth Masking — Putting Text Behind Characters (3-Layer Sandwich)
- **Edit Page (`V1 / V2 / V3`):**
  - `V1`: Graded background clip.
  - `V2`: Text layer (`Overlay` / `Soft Light` / `Screen`).
  - `V3`: Duplicate of `V1` → Color Page **Magic Mask** (or Bezier **Power Window** for an eyelid/glove/hat brim) → **Add Alpha Output** → connect node Alpha to `Alpha Output`.
- **Fusion Page:** `MediaIn1` → `Merge_Text` (`Text+`, `ApplyMode = Overlay`) → `Merge_FG` (green FG = `MediaIn1`, blue mask = `MagicMask` or keyframed `Polygon` with `Soft Edge = 0.001–0.003`).
- **Resolve MCP Scripting Safety:** `run_script` runs on Resolve's main UI thread with a `10s` timeout. Batch `SetProperty` / `SetCDL` in small groups (`≤10` items), always call `SaveProject()`, and do heavy interactive `Magic Mask` / `Polygon` tracking in Resolve's UI rather than inside MCP loops.

---

## 6. Color, Framerate & Zero-Pixelation Export
- **4K60 Supersampling:** `2160×3840 @ 60fps` with `inputScaling = "1"` (`Scale entire image to fit`). A `3840×2160` source downscales `1.78×` into `2160×1215` (sharper lines, zero blur). Mix `21:9` (`2340×1080`) clips using `ZoomX = ZoomY = 1.22` to keep border height uniform.
- **Optical Flow:** Set `RetimeProcess = resolve.RETIME_OPTICAL_FLOW` on `<50 fps` clips.
- **CDL Grade (`SetCDL`):** Deepen shadows slightly without crushing (`Offset: -0.02, -0.022, -0.018`), warm/crimson highlights (`Slope: 1.05, 1.01, 0.98`), midtone pop (`Power: 1.04, 1.05, 1.07`), `Saturation: 1.12`.
- **`ffmpeg` Concat & TikTok Delivery:** Always normalize per-input `[i:v]fps=60,setsar=1,setpts=PTS-STARTPTS[v_i]` before `concat`. For TikTok-tuned `1080p60`, encode `libx264 -preset slow -profile:v high -level:v 4.2 -crf 17 -maxrate 15M -bufsize 30M -pix_fmt yuv420p -colorspace bt709 -c:a aac -b:a 192k -movflags +faststart`.
