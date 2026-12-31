# 🎉 New Year 2027 Party Games 3D

Single-file HTML5 / CSS3 / Vanilla JS / Three.js web app combining two interactive 3D party games for New Year 2027 celebrations — runs instantly in any modern browser (Desktop, TV, iPad, Mobile) with zero installation required.

## ✨ Features

### 🌐 Global System & UI
- **Single-file delivery (`index.html`)** — open directly in any browser or deploy to GitHub Pages.
- **Dark Mode Neon-Gold Glassmorphism** (Cyan, Magenta, Champagne Gold).
- **Persistent Top Navigation Bar**:
  - Instant switcher between **3D Lucky Wheel** and **3D Curved Rabbit Race**.
  - Real-time glowing digital countdown to **January 1, 2027 00:00:00** (switches to celebratory **Happy New Year 2027!** animation automatically).
  - Audio mute + volume slider, Fullscreen button, and collapsible Settings/Participants panel.
- **Unlimited Shared Data + `localStorage`**:
  - Paste hundreds or thousands of participant names once and use across both games.
  - Auto-save participants, rules/prizes, settings, and **Winner Log**.
  - Optional **Auto-Remove Winner** with 1-click restore.
- **Self-Contained Web Audio API Synthesizer** (no external MP3s, automatic iOS Safari audio unlock).

### 🎡 Game 1: 3D Neon Lucky Wheel (Party Rules Wheel)
- Tilted 3D wheel with thick metallic gold rim, 40 chasing LED bulbs, physical pegs, and spring-physics 3D top pointer.
- Preloaded with **10 classic party/drinking rules** (หมดแก้ว!, ให้คนทางซ้ายกิน!, ให้คนทางขวากิน!, กินทั้งคู่!, รอดตัว! ฯลฯ) with unlimited custom rule additions & bulk paste.
- Supports **Party Rules Mode** (default) and optional **2-Step Combo Mode** (Spin Player → 3D flip to Rules wheel).
- **Near-Miss Zoom Spotlight**: Camera smoothly zooms into the 12 o'clock pointer with enlarged spotlight readout & locked-in highlight before popping up the Result Card + 3D Fireworks + Confetti.

### 🐇 Game 2: 3D Curved Rabbit Race
- Winding S-curve & hairpin circuit built with `THREE.CatmullRomCurve3`, glowing Cyan/Magenta rails, neon corner chevrons, and glowing **2027 Finish Arch**.
- Cute low-poly 3D rabbits with New Year party hats, floating nameplates, and spinning 3D Gold Crown over #1.
- **Pre-Race Target Rank Selector**: Pick who gets the treat/prize before starting (`#1`, `#2`, `#3`, `Last Place`, or any custom rank `#N` + custom message). Triggers an **immediate fullscreen Mega Spotlight** the instant that rank crosses the finish line!
- **3-Phase Drama (~25s)**: Launch & S-bend → Hairpin chaos events (Turbo Boost, Wide Drift, Stumble with dizzy stars, Arctic Tailwind rubber-band) → Final sprint with **Photo Finish Slow-Motion**.
- **3D Winner Podium + Full Ranked Leaderboard** (`#1 → #2 → ... → Last Place`) with exact finish times, gaps, search, and copy-results button.

## 🚀 Quick Start
Open `index.html` directly in any browser, or serve locally:

```bash
python3 -m http.server 8000
```
