# Fusion Depth Masking — Putting Text Behind Characters & Objects

> Reference examples in `StudyRef.mp4`: `SIGHT` tucked behind Satoris's lower eyelid (`0:03.0`), `FINGERS` occluded by young Lucielle's arm (`0:09.5`), `DOWN / AISLE` behind Satoris's gloved hand (`0:19.5`), `BECOME` behind Lucielle's waving hand (`0:22.5`), and `LITTLE` behind her hat brim (`0:27.0`).

## The Core Principle: The 3-Layer Sandwich
Putting text "behind" a person or object is always the exact same sandwich:
1. **Bottom Layer (Background):** Original video clip (`MediaIn1` / `V1`).
2. **Middle Layer (Typography):** Your `Text+` layer (`Blend = 0.7–1.0`, `Overlay`/`Soft Light` or solid + glow).
3. **Top Layer (Foreground Cutout):** Duplicate of the original clip masked to **only the character/limb/hat that crosses in front of the text**.

---

## Method 1: Single-Clip Fusion Node Tree (Best for Complex Motion)

Open the clip in **Fusion** (`Shift+5` or `Timeline.CreateFusionClip` / clip Fusion comp):

```
                ┌──────────────────────────────────────┐
                │                                      ▼
MediaIn1 ──► Merge_Text (ApplyMode: Overlay) ──► Merge_FG ──► MediaOut1
   │            ▲                                  ▲
   │         Text1 (Styled / Rotated)              │
   │                                               │
   └────────► ColorCorrector/Clean ────────────────┘
                 ▲ (Mask input)
           MagicMask1  (or Polygon1 / BSpline1)
```

### Step-by-Step in Fusion
1. Select `MediaIn1` → add `Merge` (`Merge_Text`).
2. Add `Text+` (`Text1`), style/position/rotate it in negative space or partially behind the character, and connect `Text1` → green foreground input of `Merge_Text`.
   - For transparent blend: set `Merge_Text` → `Apply Mode = Overlay` (or `Soft Light`), `Blend = 0.75`.
3. Add a second `Merge` (`Merge_FG`) after `Merge_Text`.
4. Branch `MediaIn1` again → connect to the **green foreground input** of `Merge_FG`.
5. Isolate the occluding part on `Merge_FG`'s **blue Effect Mask input**:
   - **Fastest AI way (DaVinci Resolve Studio 21.2):** Add `MagicMask` (`Shift+Space` → `MagicMask`), place a stroke over the arm/hat/character in the viewer, click **Track Forward/Back**, and plug `MagicMask` into the blue mask triangle of `Merge_FG` (or pipe `MediaIn1` → `MagicMask` → `Merge_FG` foreground directly!).
   - **Manual frame-accurate way (for tiny things like an eyelid at `0:03.0` or glove edge at `0:19.5`):** Add `Polygon` (`Poly`) or `BSpline`, draw a tight spline around just the eyelid/glove edge where it touches the letters, set `Soft Edge = 0.002` (tiny feather so it doesn't look pasted), and keyframe `Polyline` across the 1–2 seconds the text is visible.

---

## Method 2: Edit Page 3-Track Sandwich (Fastest Visual Workflow)

When you don't want to open complex Fusion node trees across 15 clips:
- **`V1`:** Full clip (color graded).
- **`V2`:** `Text+` clip (`CompositeMode = COMPOSITE_OVERLAY` / `COMPOSITE_NORMAL`).
- **`V3`:** Hold `Alt` and drag `V1` straight up to `V3` (exact duplicate).
  - Switch to **Color Page (`Shift+6`)** on `V3` → open **Magic Mask** palette (or **Power Window** Bezier curve for static eyelid/hat brim).
  - Draw stroke on the character/arm → **Track Forward & Backward** → right-click Node graph → **Add Alpha Output** → connect the blue Alpha triangle from the node to `Alpha Output`.
  - Back on Edit Page: `V3` now renders *only* the masked character on top of `V2` text!

---

## Pro Masking Tips & Scripting Caveats

### Making the Occlusion Look Native (Not "Cut-and-Paste")
- **Match edge softness:** `Soft Edge = 0.001–0.003` in Fusion or `Softness = 1.5–2.5` in Color Power Windows. Hard 0px masks scream fake cutout.
- **Add subtle shadow cast onto the text:** Duplicate `Text1` or add a faint `DropShadow` under the foreground mask edge so the hat brim or sleeve feels like it casts depth onto the letters.
- **Don't over-rotoscope:** If only the letters `GE` of `FINGERS` sit behind an arm, you only need to mask that `150px` section of the arm—not the entire body!

### Automation / MCP Scripting Note (`DaVinci_Resolve` v21.2)
- `run_script` executes on Resolve's main UI thread with a **10s timeout**—heavy node-graph operations (`AddFusionComp`, `CreateFusionClip`, `MagicMask` tracking) inside loops can hang or crash Resolve if stacked across many clips.
- Keep `run_script` focused on timeline assembly, `SetProperty` (`ZoomX`, `Pan`, `RotationAngle`, `CompositeMode`, `RetimeProcess`), `SetCDL`, and `SaveProject()`, and perform interactive **Magic Mask / Polygon tracking** cleanly inside Resolve's UI on the few hero shots that need depth occlusion.
