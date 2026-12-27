# Character Anatomy Placement, Body-Angle Matching & Negative Space

> Golden Rule from `StudyRef.mp4`: **Never let typography touch the character's eyes, nose, or mouth.** Place text where the viewer's eye naturally rests *around* the pose.

---

## 1. Matching Text Angle to Character Body Curves (`00:03.5`)
When a character's body, weapon, cape, or arm creates a strong diagonal line:
- **Anti-pattern:** Horizontal text straight across the middle cuts through their face or fights the camera angle.
- **Pro pattern (`HOSPITAL` at `00:03.5`):**
  1. Find the dominant anatomical line (e.g., reclining shoulder/forearm line running at `-32°`).
  2. Rotate the `Text+` (`RotationAngle = -32.0` on Edit page or `Z Rotation` in Fusion `Text+` Layout tab) so the baseline runs **parallel** to the arm/shoulder with `~20–40px` breathing room.
  3. Keep tracking slightly tight (`Tracking = -0.02` to `0.02`) and use a bold sans-serif (`Arial Black` / `Montserrat ExtraBold`) so the rotated silhouette reads instantly in <0.5s.

---

## 2. Five Negative-Space "Pockets" Used in `StudyRef.mp4`

| Pocket Type | Reference Shot | Placement Rule |
| :--- | :--- | :--- |
| **1. Empty Corner / Sky Pocket** | `FIVE LITTLE` (`0:09.5`), `TO THE DAY THAT I` (`0:16.5`), `TAKE CARE` (`0:17.5`) | Left-align or right-align stacked 2–3 word blocks in dark/open corners far from the subject's face. |
| **2. Two-Character Gap** | `love` (`0:01.5`), `LOVE` (`0:14.5`), `YOU TWO` (`0:18.5`) | Place a single glowing word in the dead-center corridor between two characters looking at each other. |
| **3. Split Frame Tunnel** | `MY   LIFE` (`0:08.0`), `PLEASE ... LET ME MOVE ON` (`Ref.mp4` `0:37`) | Put word 1 on the far left and word 2 on the far right (or top/bottom) so a small central subject sits framed inside the gap. |
| **4. Gesture / Limb Enclosure** | `THEY'LL SEE THE` (`0:21.5`), `MY` (`0:25.0`) | Shrink font size and place small tracked serif directly between pointing fingers (`0:21.5`) or between standing legs (`0:25.0`). The character's limbs act as a natural pointer! |
| **5. Horizon / Cliff Sky** | `GIRL` (`0:27.5–0:29.5`) | On wide emotional endings (character sitting on mountain/cliff edge at sunset), place centered typography in the empty upper-center sky well above the silhouette. |

---

## 3. Hiding Game Subtitles & Uniform Widescreen Framing (Vertical TikTok)

When editing `16:9` / `21:9` game cutscenes into **4K Vertical (`2160×3840 @ 60fps`)** centered widescreen:
1. **Preserve resolution with `Scale to Fit`:**
   - Setting `inputScaling = "1"` (`Scale entire image to fit`) fits `3840×2160` into `2160×1215` centered (`1.78×` supersampling downscale instead of blurry upscaling!).
   - If mixing `21:9` (`2340×1080`) and `16:9` (`3840×2160`) clips in the same edit, set `ZoomX = ZoomY = 1.22` on the `21:9` clips (or crop `16:9` to `21:9`) so every cut holds the exact same top/bottom frame border with zero vertical jumping.
2. **Solid Black Matte to Hide Baked-In Game Subtitles:**
   - WuWa cutscenes bake subtitles into the bottom black letterbox bar (`y = 2370..3840` on a `2160×3840` centered canvas, and `y = 0..1470` top bar).
   - Overlay **solid black matte rectangles** (`Normal` blend mode—NOT `Screen`, since black becomes invisible in `Screen`!):
     - Top Matte: `0..2160` × `0..1470`
     - Bottom Matte: `0..2160` × `2370..3840`
   - Result: A razor-clean `2160×900` (`21:9` cinema) window with **zero game subtitles**, while custom AE lyrics sit either subtly inside the negative space of the scene or cleanly in the black bands below.
