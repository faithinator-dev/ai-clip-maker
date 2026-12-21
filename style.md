# Video & Reel Style Guide (`style.md`)

Derived from quantitative FFmpeg/audio analysis and frame-by-frame inspection of all three reference videos in `style-reference/`:

- **Ref 1 (`40.7 s`, 9:16)** — *"4 photo codes to try in ChatGPT"* → Dark UI Tutorial / Code Showcase
- **Ref 2 (`28.7 s`, 9:16)** — *"Comment ZERO / 70M views"* → Bold Proof / Viral Hook Short
- **Ref 3 (`245.6 s`, 16:9)** — *"Every MacBook Air since the M1 has no fan"* → Dark Technical Explainer

Follow these rules for **every reel** built in this folder using HyperFrames, FFmpeg, Whisper, and `edge-tts`.

---

## 1. Visual Presets (Pick One per Video)

All three references share one craft standard: **zero dead air, continuous motion, dark/high-contrast clarity, single-accent color discipline, synced captions, and `-14.1 LUFS` loudness**. Choose the preset that matches the script:

| Preset | Aspect | Best For | Modeled On |
| --- | --- | --- | --- |
| **A. Dark UI Tutorial** | `9:16` | Step-by-step demos, prompts, tools, AI tricks, numbered tips (`1/4`–`4/4`) | Ref 1 |
| **B. Bold Proof / Hook** | `9:16` | High-energy showcases, results, case studies, fast viral Shorts, CTAs | Ref 2 |
| **C. Dark Explainer** | `16:9` (or `9:16`) | Deep dives, hardware/system breakdowns, history, comparisons, chapters | Ref 3 |

When unspecified for a short-form reel (`≤ 60 s`), default to **Preset A** for tutorials/tools and **Preset B** for stories/results/promos.

---

## 2. Format & Technical Specs

- **Frame rate:** Always `30 fps`.
- **Codec / pixel format:** H.264 (`libx264`), `yuv420p` (guaranteed compatibility across Reels, Shorts, TikTok, and players).
- **Resolution:**
  - Vertical (`9:16`): `1080×1920` final (`720×1280` OK for fast drafts). Reference reels are `720×1280`.
  - Landscape (`16:9`): `1920×1080` final (`1280×720` OK for fast drafts). Reference video is `1280×720`.
- **Audio:** AAC stereo, `48 kHz` (`44.1 kHz` acceptable only if source matches).

---

## 3. Color Palette & Surface System

**One primary accent color per video.** Never mix rainbow gradients or competing accents.

### Preset A — Dark UI Tutorial
- **Canvas background:** Deep warm obsidian `#13110F` → `#1E1814` with subtle low-opacity `+` crosshair dot grid and a soft warm radial spotlight glow behind the top header.
- **Card / window surface:** `#1B1916` with hairline border (`1px solid rgba(255,255,255,0.10)`), rounded corners (`14–18 px`), macOS traffic-light dots.
- **Primary accent:** Warm terracotta / coral `#CD6E58` (used for keywords, slash commands, active step pills, progress segments, checkmarks, send button, and rim glow).
- **Primary text:** Warm off-white `#EFECE6`.

### Preset B — Bold Proof / Hook
- **Background:** Full-bleed colorful motion/3D/B-roll scene. Whenever a hero card or comparison overlay appears, apply heavy **backdrop blur + slight darkening** so foreground cards snap immediately.
- **Primary accent:** Electric yellow `#FED304` (pill badges, active caption words, callout highlights, CTA badge, card border).
- **Light card surface:** Warm cream `#FEF9EF` with dark bold ink `#151313` (e.g., `THEM | DAY 56` vs `YOU | DAY 0`).
- **Dark overlay card (code/UI):** Dark charcoal macOS editor window (`#1A1B1E`) with syntax-colored code + yellow count pill (`559 LINES`).

### Preset C — Dark Technical Explainer
- **Canvas background:** Near-black void `#0D0901` / `#0E0801` with subtle slowly drifting bokeh/dust particles.
- **Primary accent:** Glowing vermilion / signal red `#EF4A3F` (chapter numbers, underlines, heat/warning waves, year badges, bar highlights, crossed-out icons).
- **Hero subjects:** Crisp desaturated/monochrome cutouts (`grayscale` + high contrast) or minimalist white wireframe SVG line-art with soft outer glow.
- **Primary text:** Soft white `#FFFDF4`.

---

## 4. Cuts & Pacing Rules

Measured directly from the reference reels:

| Metric | Preset A (Tutorial) | Preset B (Proof/Hook) | Preset C (Explainer) |
| --- | --- | --- | --- |
| Hard cuts per minute | `~8–10 / min` | `~20–26 / min` | `~5 / min` |
| Major visual beat change | Every `2.5–3.1 s` (`~18 / min`) | Every `0.5–1.5 s` in montage; `~3–6 s` per card beat | Every `3.3–3.8 s` (`~15 / min`) |
| Max static hold (no motion) | `≤ 4.0 s` | `≤ 2.5 s` | `≤ 4.5 s` |

### Enforceable Pacing Rules
1. **Immediate Hook (`0.0–1.5 s`):** Frame 1 must already contain the visual premise AND headline/badge. Never open with a black screen, logo sting, or "Hey guys".
   - Preset A: Show the input card + crisp top-left hook phrase + creator cutout immediately.
   - Preset B: Show full-bleed motion scene + top yellow proof pill + giant stacked 2-line white/yellow title + active bottom caption at `0.4 s`.
   - Preset C: Show hero object with red schematic overlay + top headline + opening subtitle immediately.
2. **Continuous micro-motion:** Every segment needs live visual progression (typing cursor, scanning wipe line, counter rolling, subtle zoom/pan, glowing pulse, or card slide). Never freeze a static slide.
3. **Rapid proof bursts (Preset B):** During numbers/results hooks (`0 → 70M`), cut every **`0.5–0.8 s`** between distinct background scenes while keeping the hero odometer counter rolling uninterrupted across the cuts.
4. **Chapter resets (Presets A & C):**
   - Preset A: Open every step with a clean chapter number beat (`CODE 02`, `CODE 03`, `CODE 04`) and update a persistent progress pill (`CODE 2/4 ━━──`). Tease the final item before revealing it (`CODE 04 /???? — The best one`).
   - Preset C: Use numbered left-aligned chapter titles with glowing red underline (`1 WHERE HEAT COMES FROM`, `2 THE FIRST TRY`) and circled number markers (`7`).
5. **Crisp CTA end-card (last `3–4 s`):**
   - Preset A: Blurred background grid → sharp profile card + `Following ✓` button toggle + `Notifications on` pill + creator pointing.
   - Preset B: Clean comparison beat (`THEM | DAY 56` vs `YOU | DAY 0`) → full yellow pill CTA (`COMMENT ZERO`) with 3 dark tag pills underneath.
   - Preset C: Bold takeaway recap header (`NO FAN, NO NOISE`) + clean final comparison visual.

---

## 5. Transition Rules

Match the transition to the structural boundary—**do not** use random transitions.

### Allowed Transitions
1. **Pixel-Block / Mosaic Dissolve (`0.40–0.50 s`, Preset A):**
   - Use **between major chapters/steps** (`Code 1 → Code 2 → Code 3 → Code 4`).
   - Fill a square grid with a randomized mix of canvas obsidian (`#13110F`), dark charcoal (`#262220`), primary accent (`#CD6E58`), and lighter peach highlight tiles.
   - Land cleanly onto the new chapter card (`CODE 02`).
2. **Instant Hard Cut + Persistent HUD (`0 frames`, Preset B):**
   - Cut background scenes cleanly on spoken beats or proof montage ticks (`0.5–0.8 s`).
   - Keep foreground counters/titles **anchored** so the eye never loses context.
   - Crossfade/blur caption swaps over `~0.15–0.20 s` so old and new lines never collide harshly.
3. **Directional Camera Pan / Slide (`0.35–0.50 s`, Preset C):**
   - Treat the whole video as one continuous dark canvas: slide the outgoing visual off-left (scaling down slightly `1.0 → 0.88`) while the incoming visual glides in from the right.
   - Optional subtle 3D perspective settle (`rotateY`/tilt flattening to `0deg`) when landing macOS browser/media cards.
4. **Vertical Motion-Blur Polaroid Slide-Up (`0.30–0.40 s`, Preset C):**
   - Reveal archival photos/evidence as cream-bordered Polaroid cards sliding up from bottom with vertical motion-blur trail and slight tilt (`±1–2°`), while the year badge (`2020`) stays locked.

### Forbidden Transitions
- No cheesy wipes (star, clock, checkerboard, page curl, cube spin, barn door).
- No slow cross-dissolves longer than `0.5 s` between unrelated scenes.
- No flash-to-white transitions that blow out dark compositions.

---

## 6. Animation & Motion Rules

Build all animations deterministically in HyperFrames (CSS/GSAP/SVG) with snappy ease-out curves (`cubic-bezier(0.22, 1, 0.36, 1)` or GSAP `power3.out` / `power4.out`).

### Signature Reusable Animations
- **Kinetic Blur-In Captions (Preset A):** Words enter left-to-right from `filter: blur(8px); opacity: 0` → sharp `blur(0); opacity: 1` synced strictly to speech timing.
- **Typing Command Bar (Preset A):** Type slash commands/prompts character-by-character with a blinking vertical caret (`|`), then glow the input border + activate the circular accent send arrow.
- **Before / After Swipe Reveal (Preset A):** Vertical bright white divider line sweeps across a rounded image card (`BEFORE` pill top-left, `AFTER` pill top-right), sharpening/brightening/cleaning the image in real time.
- **Live Odometer Counter Roll-Up (Preset B):** Animate numbers rapidly with tabular numerals (`font-variant-numeric: tabular-nums`) and commas (`1,479,194 → 70,000,000+`), ticking pill counters (`DAY 27 → DAY 39`) synced to cuts.
- **Progress Bar / Scoreboard Chart (Presets A & C):** Percentage readout (`0% → 100%`) filling a thin rounded accent bar; or animated bar charts / speed gauges with numeric callouts (`2,310`, `145` vs `165` s).
- **SVG Stroke-Draw & Heat Waves (Preset C):** Draw schematic outlines (chips, fans, arrows, callout pointer lines) via `stroke-dashoffset`; animate gentle glowing sine waves above hot components.
- **Flip-Calendar Counter (Preset C):** Flip individual year digits inside a rounded calendar frame (`2015`, `2019`) with a clean vertical roll.
- **Creator Cutout Presence (Preset A):** Optional cutout host anchored bottom-right with a soft accent rim glow; swap pose/expression per beat (neutral/thinking → thumbs up → pointing at CTA).
- **Depth-of-Field Overlay Entry (Preset B):** Dim and blur background footage smoothly (`filter: blur(12px) brightness(0.65)`) whenever presenting code snippets, charts, or `THEM vs YOU` comparison cards.

---

## 7. Typography & Caption Rules

Always sync captions to **word-level timestamps** from Whisper (never uniform guesses).

### Font Choice
- Clean geometric / neo-grotesque sans-serif with heavy weights available: **`Inter`**, **`Plus Jakarta Sans`**, **`Montserrat`** (for Preset B uppercase punch), or **`Geist`** / **`SF Pro Display`**.
- Code/UI labels: **`JetBrains Mono`** or **`Fira Code`** (`tabular-nums` for all counters).

### Caption Style per Preset

| Property | Preset A (Tutorial) | Preset B (Proof/Hook) | Preset C (Explainer) |
| --- | --- | --- | --- |
| **Position** | Top-left (`~8–11%` from top, `8%` left margin) | Bottom-center (`~20–24%` from bottom — above Shorts/Reels UI) | Bottom-center (`~8–10%` from bottom) |
| **Alignment** | Left-aligned | Center-aligned | Center-aligned |
| **Casing** | Sentence case | **ALL CAPS**, extra-bold/black | Sentence case |
| **Words per chunk** | `2–5 words` (max 2 lines) | `2–4 words` (max 2 lines) | `4–7 words` (1 line preferred) |
| **Highlight rule** | Key 1–2 words in coral `#CD6E58` | **Active spoken word(s)** in yellow `#FED304`, rest white | Clean white `#FFFDF4` (no karaoke jumping) |
| **Readability treatment** | Clean text directly on dark canvas (no box needed) | Thick dark stroke + tight drop shadow | Soft dark rounded translucent pill (`rgba(0,0,0,0.65)`) |
| **Line animation** | Blur-in word reveal | Pop / highlight swap per word; blur fade between chunks | Clean instant phrase swap or subtle fade |

### Safe-Zone Rules (`9:16` Vertical Reels/Shorts)
- **Top `120 px` (at 1080×1920) / `80 px` (at 720×1280):** Avoid critical text (status/title bar).
- **Bottom `320 px` (at 1080×1920) / `215 px` (at 720×1280):** Avoid captions (covered by description, handle, audio marquee, progress bar).
- **Right `130 px` (at 1080×1920) / `85 px` (at 720×1280):** Keep clear of Like/Comment/Share icon stack.

---

## 8. Sound Design & Audio Rules

Measured directly from all three reference files:

| Metric | Ref 1 | Ref 2 | Ref 3 | Target Rule |
| --- | --- | --- | --- | --- |
| Integrated Loudness | `-14.1 LUFS` | `-14.2 LUFS` | `-14.1 LUFS` | **`-14.0 ± 0.5 LUFS`** |
| True Peak | `-1.0 dBFS` | `-1.8 dBFS` | `-2.3 dBFS` | **`≤ -1.0 dBFS`** |
| Loudness Range (LRA) | `3.1 LU` | `2.1 LU` | `1.9 LU` | **`1.8–3.5 LU`** (consistent, compressed) |
| Silence (`< -35 dB` for `> 0.25 s`) | `0.0%` | `3.1%` | `0.4%` | **`< 3.5%`** (trim dead air!) |
| Sharp transient cues / min | `79.6 / min` | `50.2 / min` | `43.0 / min` | Sync subtle SFX to visual beats |
| Low / Mid balance | Deep sub (`43%`) | Punchy low-mid + crisp high (`6.7%`) | Warm low (`48%`) | Clean warm VO, subtle bed |

### Enforceable Sound Rules
1. **Zero dead air:** Trim leading/trailing silence and cut pauses longer than `0.25–0.30 s` between phrases unless intentionally placed for dramatic reveal (`≤ 0.9 s` max once per reel).
2. **Loudness normalization (mandatory final pass):** Always finish audio mastering with FFmpeg `loudnorm`:
   ```powershell
   ffmpeg -i input.mp4 -c:v copy -af "loudnorm=I=-14:TP=-1.0:LRA=3" -ar 48000 -c:a aac -b:a 192k output.mp4
   ```
3. **Subtle music bed:** Keep an understated atmospheric/lo-fi/electronic bed running underneath voiceover (`-18` to `-24 dB` below VO) so silences never drop to dead zero. Keep **Preset C** clean and near-mono centered (zero distracting panning); **Presets A & B** may use mild stereo width (`side/mid ≈ 0.10–0.14`) on music/SFX only while keeping voiceover dead center.
4. **Tactile SFX synced to visual events:**
   - **Preset A (`~60–80 cues/min`):** Soft mechanical typing clicks on slash commands, subtle pop/tick on checkmarks & pills, crisp swoosh/glitch crunch on mosaic chapter transitions, soft whoosh on `BEFORE/AFTER` swipe.
   - **Preset B (`~40–55 cues/min`):** Fast tick/click pulses under rolling counters, clean punch/bass thump on hard-cut proof reveals & `DAY` badge jumps, riser into the final CTA pill.
   - **Preset C (`~35–45 cues/min`):** Soft low whoosh on horizontal camera pans, gentle paper slide on Polaroid entries, crisp UI click on callouts/bars, subtle warm low pulse on chapter headers.
5. **Voiceover (`edge-tts`) tuning:** Keep delivery energetic and tight with clear articulation; process through gentle high-pass (`80 Hz`), compression, and `loudnorm` so it matches the dense `1.9–3.1 LU` dynamic consistency of the references.

---

## 9. Mandatory Pre-Export Checklist

Before finishing any reel, verify every item:

- [ ] Matches the selected preset (`A`, `B`, or `C`) and uses **exactly one** primary accent color.
- [ ] `30 fps`, H.264 `yuv420p`, AAC `48 kHz` stereo.
- [ ] Hook visual + headline visible on **frame 1 (`< 0.5 s`)**.
- [ ] No static dead holds longer than the preset limit (`≤ 4.0 s` A / `≤ 2.5 s` B / `≤ 4.5 s` C).
- [ ] Transitions strictly match preset rules (mosaic dissolve A / hard cut + counter B / directional pan & Polaroid slide C) — zero cheesy wipes.
- [ ] Captions synced to **Whisper word-level timestamps**, inside platform safe zones, matching casing/highlight style.
- [ ] Audio mastered to **`-14.0 ± 0.5 LUFS`**, true peak **`≤ -1.0 dBFS`**, LRA **`≤ 3.5 LU`**, silence **`< 3.5%`**.
- [ ] Subtle SFX land precisely on key cuts, typing bursts, pills, and transitions.
- [ ] Ends with a clean visual CTA / recap card (`3–4 s`).
