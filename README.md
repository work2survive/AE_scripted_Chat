# AE Scripted Comic Chat Generator (`Scripted_Chat_Generator.jsx` v2.0.0)

[![Live Browser Simulator](https://img.shields.io/badge/Live%20Demo-AE%20ScriptUI%20Simulator-2c8cff?style=for-the-badge&logo=javascript)](https://work2survive.github.io/AE_JS_builder/?jsx=Scripted_Chat_Generator.jsx&autobuild=true)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Adobe After Effects](https://img.shields.io/badge/Adobe%20After%20Effects-CS6%20--%20CC%202026%2B-9999FF?style=for-the-badge&logo=adobeaftereffects)](https://www.adobe.com/products/aftereffects.html)

An Adobe After Effects ScriptUI panel (`.jsx`) rebuilt from the ground up to generate **animated, multi-message comic-balloon chat conversations** with **emoji reactions**, procedural vector comic balloons, automatic timestamps (`24h`/`12h`), independent real vs. fake delays, and automatic vertical overflow scrolling.

---

## Live Demo Screenshots

| Hero Banter (`comic_hero_banter.json`) & `Chat & Timing` | Dark-Mode Wobbly & Whisper (`comic_midnight_mission.json`) & `Balloon` |
| :---: | :---: |
| [![Comic Hero Banter with Explosion, Cloud, Electric & Emoji Reactions](screenshots/demo_comic_hero_banter.png)](https://work2survive.github.io/AE_JS_builder/?jsx=Scripted_Chat_Generator.jsx&autobuild=true) | [![Dark-Mode Wobbly & Dotted Whisper Comic Chat with Emoji Reactions](screenshots/demo_comic_midnight_mission.png)](https://work2survive.github.io/AE_JS_builder/?jsx=Scripted_Chat_Generator.jsx&autobuild=true) |
| *`Electric`, `Explosion / Shout`, `Cloud Shape` + `Thinking Clouds`, and animated emoji reaction pills (`😱`, `💥 2`, `🔥`, `😂 3`).* | *Dark-mode `Wobbly` & `Dotted (Whisper)` comic balloons with `Curved Triangle` tails and emoji reaction pills.* |

---

## Architecture & Companion Ecosystem

Rebuilt from the ground up on top of **[AE-comic-text-bubble](https://github.com/work2survive/AE-comic-text-bubble)** and the `work2survive` After Effects procedural text ecosystem:

- **[AE-comic-text-bubble](https://github.com/work2survive/AE-comic-text-bubble)**: Parametric comic balloon generator supporting **8 geometries** (`Square`, `Rounded Corners`, `Electric`, `Cloud Shape`, `Explosion / Shout`, `Wobbly`, `Bubble Lines`, `Blocky`), universal **Wobbly Outline**, **6 tail styles** (`None`, `Line`, `Triangle Sharp`, `Curved Triangle`, `Lightning Shaped`, `Thinking Clouds`), **4 stroke styles** (`None`, `Solid`, `Variable Thickness`, `Dotted (Whisper)`), **In/Out animations** (`Clementine`, `Bloat`, `Sparse Dotted to Solid`, `Rovi`), and deterministic **Seed**.
- **[AE-text-precomp](https://github.com/work2survive/AE-text-precomp)**: Zero-shift precomposition with symmetric non-clipping exterior bounds that comfortably fit tails, spikes, thick strokes, and emoji reaction badges.
- **[AE-Align-AnchorPoint](https://github.com/work2survive/AE-Align-AnchorPoint)**: Exact horizontal & vertical center anchor alignment without shifting content on screen.
- **[AE-advanced-text-wrap](https://github.com/work2survive/AE-advanced-text-wrap)**: Chat-wide and per-message wrapping modes (`pretty`, `balance`, `auto`, `none`).
- **[AE-replace-color-emojis](https://github.com/work2survive/AE-replace-color-emojis)** & **[AE-Text-Highlight](https://github.com/work2survive/AE-Text-Highlight)**: Unicode emoji font range assignment and compatible precomposed layer hierarchy.

---

## Key Features

1. **Comic-Balloon Chat Bubbles & Per-Message Overrides**
   - Every message bubble uses the `AE-comic-text-bubble` vector engine, with separate **Sent** (right-aligned) and **Received** (left-aligned) colors and automatic directional tails.
   - Any message in `.json` can include a `"balloon"` object to override `geometry`, `tailStyle`, `strokeStyle`, `animStyle`, `fillColor`, `spikeCount`, `cloudPuffs`, `wobblyWaves`, etc. on the fly (for example, switching to `Explosion / Shout` for a shout or `Cloud Shape` + `Thinking Clouds` for a thought!).

2. **Emoji Reactions (`reactions`)**
   - Attach emoji reactions to any message in `.json`:
     ```json
     "reactions": [
       { "emoji": "💥", "count": 2, "delay": 0.45 },
       { "emoji": "🔥", "count": 1, "delay": 0.65 }
     ]
     ```
     (Shorthand strings like `"reactions": ["❤️", "😂"]` are also supported.)
   - Reactions render as comic-outlined pill badges anchored along the bottom corner of the balloon and pop in with a snappy bounce scale animation after `delay` seconds.

3. **Automatic Timestamps & Real vs. Fake Delays**
   - **`initialTimestamp`** & **`timeFormat`** (`24h` / `12h`).
   - **`realDelayBetweenBubbles`** (AE timeline seconds) and per-message **`realDelay`**.
   - **`fakeDelayBetweenBubbles`** (`+HH:MM`) and per-message **`timestamp`** (`+HH:MM` relative or `HH:MM` absolute).

4. **Automatic Vertical Overflow Scrolling & Screen Mask**
   - `Chat_Master_Controller`, `Chat_Scroll_Controller`, and `Chat_Screen_BG` provide live non-destructive Effect Controls for screen size, padding, corner radius, background color, auto-scroll smoothness, and overflow clipping.

5. **6-Tab ScriptUI Panel**
   - **`Chat & Timing`** | **`Balloon`** | **`Style & Colors`** | **`Screen`** | **`Animation`** | **`Help & Tools`**

---

## Repository Structure

```text
AE_scripted_Chat/
├── Scripted_Chat_Generator.jsx          # Main After Effects ScriptUI Panel (v2.0.0)
├── conversation/                        # Scripted Conversation .JSON files
│   ├── conversation_schema.json         # JSON Schema (v2.0) w/ comic balloons & reactions
│   ├── comic_hero_banter.json           # Superhero banter (Explosion, Cloud, Electric, reactions)
│   ├── comic_midnight_mission.json      # Dark-mode stealth studio chat (Wobbly, Dotted, Rovi)
│   ├── rcs_home_invitation.json         # Home check-in demo w/ comic bubbles & reactions
│   ├── ios_lunch_plans.json             # 12h Hand-Drawn Wobbly lunch plans w/ reactions
│   └── whatsapp_project_update.json     # Dark-mode Neon Cyber Comic review w/ reactions
├── message bubble presets/
│   └── presets.json                     # Comic chat presets (Classic, Manga, Wobbly, Neon, Whisper, Bubble Lines)
├── LICENSE
└── README.md
```

---

## Installation & Usage

1. Copy [`Scripted_Chat_Generator.jsx`](./Scripted_Chat_Generator.jsx), [`conversation/`](./conversation), and [`message bubble presets/`](./message%20bubble%20presets) into your After Effects `Scripts/ScriptUI Panels/` folder (or run via **File > Scripts > Run Script File...**).
2. Enable **Edit > Preferences > Scripting & Expressions > Allow Scripts to Write Files and Access Network**.
3. Pick a conversation from the **Script** pull-down and a style from **Preset**, customize any tab, and click **Generate Scripted Comic Chat**.
