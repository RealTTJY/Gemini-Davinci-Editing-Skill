# Text Transparency, Blend Modes & Same-Word Font Switching

> Goal: Stop rendering flat opaque white subtitles. Make text feel optically fused into lighting, dust, coats, and skies—and use beat-synced font switches to carry emotional shifts.

---

## 1. Making Text Transparent Like After Effects (`StudyRef.mp4`)

### A. Blend Modes Instead of Just Lowering Opacity
Simply dropping opacity to `50%` makes white text look muddy gray. True AE transparent text uses **contrast-preserving blend modes** with a soft shadow behind it so letters stay readable:

| Look Observed in `StudyRef.mp4` | Best Blend Mode | DaVinci Resolve API Constant | Typical Opacity / Notes |
| :--- | :--- | :--- | :--- |
| Bright sand / sky bleeding through white text (`AT` at `0:02`) | **Soft Light** or **Overlay** | `resolve.COMPOSITE_SOFTLIGHT` / `resolve.COMPOSITE_OVERLAY` | `65%–85%` opacity + dark drop shadow behind |
| Gold/warm text melted onto coat & metal (`WHEN`, `DOWN`, `LITTLE`) | **Overlay** (warm `#F5C76B` fill) | `resolve.COMPOSITE_OVERLAY` | Add subtle `Soft Glow` (Fusion) before `Merge` |
| Deep crimson shadow text over red coat (`YOU CHANGED` at `0:07`) | **Multiply** or **Overlay** (dark red `#A81820`) | `resolve.COMPOSITE_MULTIPLY` | Works best over bright or red surfaces |
| Neon cursive / ethereal glow (`love`, `lights`, `YOU TWO`) | **Screen** or **Add** | `resolve.COMPOSITE_SCREEN` / `resolve.COMPOSITE_ADD` | Pure black background vanishes completely |

### B. DaVinci Resolve Edit Page Recipe (Fast & Script-Friendly)
1. Put text clip (`Text+` or pre-rendered black-bg MP4) on `V2`.
2. Set `CompositeMode`:
   ```python
   item.SetProperty("CompositeMode", resolve.COMPOSITE_OVERLAY)
   item.SetProperty("Opacity", 80.0)
   ```
3. To keep edges legible over busy backgrounds, duplicate text *underneath* (`V1.5`) as a subtle dark soft shadow (`#000000`, `Opacity 35%`, slight blur) OR add the drop shadow directly inside Fusion `Text+` (`Shading` Elements 1 = Fill, 2/3 = Soft Shadow).

### C. DaVinci Resolve Fusion Node Recipe (Maximum Control)
```
MediaIn1 ──► Merge1 (ApplyMode = "Overlay" / "Soft Light", Blend = 0.78) ──► MediaOut1
                ▲
             Text1 (Shading1: Warm Gold/White) ──► SoftGlow1 (Gain=0.35, GlowSize=8)
```

---

## 2. Switching Fonts Inside the Same Word or Phrase

In `StudyRef.mp4` (`00:27.5–00:29.5`) and `Ref.mp4` (`00:21–00:25`), font contrast drives pacing:

### Pattern A: Same-Word Beat Morph (`GIRL` → *`Girl`* → cursive `Girl`)
Best used on the emotional climax or outro line while holding a wide static/slow-pan shot:
1. Lock the **exact anchor point (`Pos X, Y`)** in the center of negative space (e.g., open sky above Satoris).
2. Split the `2.0s` lyric duration into **3 beat-synced sub-clips** (e.g., `0.55s` + `0.55s` + `0.90s`):
   - Beat 1: **All-Caps Serif** (`Georgia` / `Cinzel` / `Times New Roman`, `Tracking = 0.08`, white `#FFFFFF`).
   - Beat 2: **Italic Serif** (`Georgia Italic`, scale `1.03×`, slightly softer tracking).
   - Beat 3: **Handwritten Script** (`Segoe Script` / `Brush Script` / `Dancing Script`), gentle fade-out (`fad(0, 600)`).
3. Why it works: Your eye locks onto the fixed coordinates while the sudden typographic shift feels like an instant emotional exhale on beat.

### Pattern B: Mixed-Font Same-Phrase Pairing
Pair **2–3 contrasting weights** inside a single screen appearance:
- **Setup Word** = Clean Serif or thin tracked Sans (`IN This`, `I stop`, `most days I'm just...`)
- **Punch / Emotion Word** = **Wide Bold All-Caps** (`PRIS[ON]`, `TURN`, `OF HOW I FEEL`) OR **Pink/Crimson Handwritten Cursive** (`tight`, `day`, `sleepwalkin`)

### How to Implement in DaVinci Resolve Fusion (`Text+`)
- **Multi-clip method (fastest & most reliable):** Separate `Text+` nodes (or separate timeline items) for the Serif half and Bold/Script half, merged with independent `Center` positions so each word can animate (e.g., pop-in scale, tracking expand, or angle tilt) independently.
- **Single `Text+` method (UI):** Right-click in the `Styled Text` box → **Character Level Styling** → select only the target letters/word → change Font, Size, Color, and Tracking under the `Modifiers` tab (`CharacterLevelStyling` modifier).

---

## 3. Floor / Perspective Text Reflection (`Ref.mp4` `00:11.0`)
1. Create your main `Text+` (`SENSE OF VISION`) → pipe into `Transform1` (center over ground).
2. Branch `Text+` → `DVE1` (or `Transform2` + `CornerPositioner`):
   - `FlipVertical` (`Y Size = -0.65`)
   - Tilt `X Rotation = 65°` in `DVE` so it lies flat on the ground plane
   - Pipe through `Blur1` (`BlurSize = 3.5`) → `Merge` with `ApplyMode = Multiply`, `Blend = 0.45`.
