<div align="center">

# Rob Run Gameplay enhancement — Game Enhancement Windows 10/11

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://mobilelegendsak47-sketch.github.io/rob-run-cheat/)

[![rating](https://img.shields.io/badge/Rating-4.9%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/Downloads-570-84cc16?style=for-the-badge&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-5.1%2B-a3e635?style=for-the-badge&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Win_11-65a30d?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Buy me a coffee</h3>
<p><strong>BTC</strong>:&nbsp;<code>1JMh8a135obVpCgvwvQnrUu5bSzis6BW1m</code> | <strong>ETH</strong>:&nbsp;<code>0xA1e6E0165f7Fd7749916EF08b502fd08f628fD26</code></p>
</div>

</div>

---

Rob Run Gameplay enhancement delivers clean, real-time gameplay assistance and information overlays built for players who want an edge without the clutter. It surfaces the stats, cues, and on-screen intel that matter during a run, keeping every readout tight, responsive, and out of your way. Everything is focused on assistance and information—no unrelated overhauls, no bloat, just the tools you actually use mid-run. Built to stay fast and reliable, it slots into your sessions and keeps the data flowing from the first second to the last.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Real-time player info overlays** — See names, distances, and positions rendered directly over the game view so you always know who's near and where they're headed.
- **Movement assistance** — Tuned speed and jump modifiers that stay within playable bounds, letting you traverse maps faster without breaking the core loop.
- **Objective and item highlights** — Key pickups, exits, and objectives get clear visual markers, cutting down on wandering and dead time.
- **Configurable INFORMATION OVERLAY toggles** — Flip individual overlay elements on or off on the fly so the screen stays readable during intense runs.
- **Distance and direction indicators** — Compact readouts point you toward the next objective or threat without cluttering the HUD.
- **Lightweight and non-invasive** — Runs alongside the game with minimal overhead; assistance and information only, no unrelated overhauls to core mechanics.
- **Hotkey-driven controls** — Bind your own keys for every feature so adjustments happen mid-run without menu diving.
- **Persistent settings** — Your configuration is saved between sessions, so your setup is ready the moment you launch.

## How it works

Rob Run Gameplay enhancement runs alongside your game session and hooks into the live process, reading state that the game already exposes and presenting it in a clean, readable layer on top of your screen. No memory surgery, no engine swaps — just targeted observation and real-time feedback.

Under the hood, the tool polls gameplay state at a fixed interval, parses the relevant values, and pushes them straight to lightweight overlays rendered independently of the game's own UI. That separation means overlays stay smooth and responsive even when the game stutters, and nothing you see on screen interferes with native input or rendering.

The assistance layer operates on the same data. Trigger logic watches for the conditions you've configured and fires the corresponding action the moment they're met — no manual timing, no frame-perfect input required. Everything runs locally and in-process, so response is immediate and latency stays effectively zero.

Configuration is read once at startup and applied live, so tweaking thresholds or toggling overlays doesn't demand a restart. What you enable is what you get — the tool assists and informs, and leaves the rest of the game untouched.

## Modules and Settings

### Movement Speed Module
Controls the character's running pace through adjustable speed settings so travel across the map feels noticeably different from the default.
- Speed slider for gradual tuning between slower and faster running
- Target speed field for entering a specific desired pace
- Apply toggle that activates the chosen speed on the current character while the tool is enabled
- Reset control that returns movement to the default rate

### Jump Control Module
Manages jump strength and behavior so vertical reach and obstacle traversal can be adjusted to the user's preference.
- Jump strength setting for modifying how high the character rises
- Repeated jump toggle for continuous jumping while input is held
- Input response option for how jumps react to key presses
- Restore-default action that returns all jump values to their original behavior

### Auto-Run Module
Handles automatic forward movement so the character keeps traveling without the user holding movement keys.
- Start and stop control for beginning or ending auto-run at any time
- Direction selector for choosing the heading the character follows
- Target point option for directing movement toward a chosen location
- Speed linkage that lets auto-run follow the active speed setting

### Presets and Profiles Module
Stores complete movement configurations as named presets so different play styles can be switched without re-entering values.
- Save current settings as a named preset
- Preset list showing all stored configurations for quick selection
- Apply action that loads a preset's speed, jump and auto-run values into the session
- Active preset indicator confirming which values are currently in effect

### Keybind and Overlay Module
Combines input customization with the on-screen status display so features can be toggled and monitored without leaving the game.
- Key and button assignment for enabling, disabling and adjusting features
- Binding list that reflects current assignments and helps avoid control conflicts
- Overlay content options for choosing which values appear on screen
- Overlay position setting for placing the display where it stays readable

### Settings Management Module
Connects the other modules by keeping configurations portable and changes traceable across sessions.
- Session history showing speed changes, preset switches and toggles with their timing
- Revert action for restoring a previous configuration from the log
- Export function for backing up settings and presets
- Import function with a review step before imported values are applied

### Additional Settings
- Interface visibility option for hiding or showing the tool's panels during play
- Confirmation prompts before applying imported or reverted configurations
- Save-on-exit option keeping the latest session values for the next launch
- Preset ordering control for arranging frequently used profiles first
- Notification toggle for brief messages when a setting changes or a preset is applied

## Usage Scenarios

### Tuning Speed for Long Map Traversals
**Goal:** Cross a large map quickly without losing control during precise sections.
**Steps:**
1. Open the Movement Speed Module and drag the speed slider to a moderately raised pace.
2. Fine-tune with the target speed field until the running rate matches the desired travel time.
3. Enable the Apply toggle so the chosen speed takes effect on the current character.
4. Assign a key in the Keybind and Overlay Module for toggling the enhancement on and off around tricky areas.
5. Check the on-screen overlay to confirm the active speed value before continuing.
**Expected result:** The character travels noticeably faster than the default pace across open terrain, and the user can drop back to normal behavior with the bound key whenever precision is needed, with the overlay confirming the current state.

### Switching Play Styles with Presets
**Goal:** Move between a relaxed exploration setup and a faster movement setup without re-entering values each time.
**Steps:**
1. Configure speed, jump strength and auto-run settings for the first play style.
2. In the Presets and Profiles Module, save the current settings as a named preset.
3. Adjust the speed and jump values again for a second play style and save it as another named preset.
4. Use the preset ordering control to place the frequently used profile first in the list.
5. Select a preset from the list and use the Apply action when changing activities.
**Expected result:** The preset list shows both stored configurations, the active preset indicator names the one in effect, and switching presets immediately loads its speed, jump and auto-run values into the session.

### Automating Travel with Auto-Run and Status Monitoring
**Goal:** Cover long distances automatically while keeping track of which settings are active and reviewing changes afterward.
**Steps:**
1. Set a target speed in the Movement Speed Module and enable the Apply toggle.
2. Turn on speed linkage in the Auto-Run Module so automatic movement follows the active speed setting.
3. Use the direction selector or target point option to choose where the character should head.
4. Start auto-run and adjust the overlay content options to display the active preset and speed value.
5. After the session, open the session history in the Settings Management Module to review speed changes, preset switches and toggles.
**Expected result:** The character moves forward automatically without held movement keys while the overlay displays the current speed and preset, and the session history lists the adjustments made, with the revert action available if an earlier configuration is preferred.

## Configuration

Tune it once, then forget it. Every assist in Rob Run Gameplay enhancement is exposed through a single config file, so you're never digging through source to get the setup you want.

**Where the config lives**
The config sits at `config/rob-run-cheat.json` in the project root. First launch generates it with sane defaults; edit it, save, and relaunch — no rebuilds, no fuss.

**Core toggles**
- `assists.enabled` — master switch for all gameplay assistance.
- `assists.speedBoost` — movement multiplier, clamped between `1.0` and `2.0`.
- `assists.jumpHeight` — vertical hop multiplier, `1.0` to `1.5`.
- `assists.autoRecover` — snaps you back to safe footing after a stumble.

**Information overlays**
- `overlay.enabled` — global on/off for the heads-up layer.
- `overlay.showVelocity` — live speed readout.
- `overlay.showCheckpoints` — distance-to-next-checkpoint markers.
- `overlay.opacity` — `0.2` to `1.0`; keep it light if your screen real estate is tight.
- `overlay.position` — `top-left`, `top-right`, `bottom-left`, or `bottom-right`.

**Timing and feedback**
- `timing.assistDelayMs` — how fast assists kick in, `0` to `500`.
- `feedback.toasts` — `true`/`false` for on-screen confirmations when a toggle changes state.

**Rules of thumb**
- Changes take effect on the next launch; the file is re-read once at startup by design.
- Out-of-range values fall back to defaults instead of breaking the run — you'll see a single toast on load if that happens.
- Overlay opacity below `0.4` is the sweet spot for readability without washing out the action.

Set it, save it, run it. If a number feels off, it probably is — the ranges above are the working envelope, not suggestions.

## FAQ

**Is this a full game overhaul?**  
No. Rob Run Gameplay enhancement is a focused gameplay assistance and information overlay layer. It doesn't rewrite core mechanics, replace assets, or alter the game's design. It gives you cleaner reads and faster reactions—nothing more, nothing less.

**What does the overlay actually show?**  
Real-time positional and state information drawn from the game's own data stream: player locations, movement indicators, and event cues rendered on top of your view. It's information you could theoretically track by eye, presented instantly and legibly.

**Does it change how the game plays for others?**  
It changes what *you* can perceive and react to. That's the point. It's an assist layer, not a matchmaking rewrite. Use it where you're allowed to; that's on you.

**Will it tank my framerate?**  
The overlay is lightweight and runs alongside the game, not inside its render pipeline. Expect negligible impact on modern hardware. If you're already GPU-bound, drop overlay opacity or disable non-critical panels in Configuration.

**Can I tune what's displayed?**  
Yes. Every panel—positional markers, movement indicators, event cues—can be toggled and adjusted in Configuration. Run lean or run full; the choice is yours.

**Does it work with my setup?**  
It targets the standard PC build of the game. Windowed, borderless, and fullscreen are all supported. If something looks off, check Configuration first—most issues are a toggle or a scale setting.

**Is this detectable or bannable?**  
It's an external assistance and overlay tool. Whether it's permitted depends entirely on the game's terms and the context you use it in. Read the Disclaimer. You own that decision.

**How often is it updated?**  
Updates track game patches and overlay compatibility. When the game shifts, Rob Run Gameplay enhancement shifts with it. Check the version notes before you assume something's broken.

**What it is not:**  
Not a mod loader. Not a texture pack. Not a gameplay rebalance. Not a substitute for learning the game. It's a read-and-react advantage—clean, configurable, and to the point.

## Disclaimer

Rob Run Gameplay enhancement is a gameplay assistance and information overlay tool built for Rob Run. It surfaces live gameplay info and on-screen overlays so you can read the run faster and play smarter. Nothing here rewrites the game's core systems or turns it into something else — the focus stays on assistance and clarity, not on unrelated overhauls.

Use it at your own discretion. You are responsible for how you run it and where you run it. The project ships as-is, with no guarantees about fitness for a particular purpose, and no liability for outcomes tied to its use. Everything the tool does is visible in the overlay: gameplay assistance and information display, nothing hidden, nothing beyond scope. If that's the kind of edge you want, you already know what to do.