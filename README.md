# 🎵 Harmonia — Music Theory Trainer

> An interactive web application for musicians to practice harmony and music theory on piano.

![HTML](https://img.shields.io/badge/HTML-Single%20File-c8a96e?style=flat-square)
![Tone.js](https://img.shields.io/badge/Audio-Tone.js-4ecb82?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-5a9ef0?style=flat-square)

---

## ✨ Features

### 🎼 Training Modules

| Module | Description |
|--------|-------------|
| **Scale Degree Trainer** | Identify degrees (I–vii°), build chords, recognize secondary dominants (V/V, V/ii…) |
| **Cadence Recognition** | Authentic, Plagal, Half, Deceptive — study mode and ear training quiz |
| **Harmonic Analysis** | Roman numeral analysis of real progressions with step-by-step explanations |
| **Chord Voicing Trainer** | Root position, inversions, closed/open, drop-2 and drop-3 voicings |
| **Progression Trainer** | ii–V–I, I–V–vi–IV, circle of fifths and 8 common progressions |
| **Free Piano** | Click or use keyboard — real-time chord and scale detection |
| **Theory Reference** | Diatonic chords for all 12 keys, interval table, chord formulas, secondary dominants |

### 🎮 Gamification
- XP points and level progression
- Daily streak tracking
- Per-module accuracy stats
- Weekly activity chart

### 🎹 Interactive Piano
- Clickable on-screen keyboard (2 octaves)
- Computer keyboard support (`A S D F G H J` for white keys, `W E T Y U` for black keys)
- Real-time chord and scale detection from played notes
- Octave shift with `Z` / `X`

---

## 🚀 Getting Started

No installation required. This is a **single HTML file** with zero dependencies to install locally.

### Option 1 — Open directly in browser

```bash
# Windows
start C:\workspace\harmonia\index.html

# macOS / Linux
open harmonia/index.html
```

### Option 2 — Serve locally (recommended for MIDI/audio)

```bash
# With Python
cd C:\workspace\harmonia
python -m http.server 8080

# With Node.js
npx serve .
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

---

## 🗂️ Project Structure

```
harmonia/
├── index.html      # Full application — all-in-one
└── README.md       # This file
```

---

## 🛠️ Technologies

- **[Tone.js](https://tonejs.github.io/)** `v14.8.49` — Web audio synthesis and playback
- **[Google Fonts](https://fonts.google.com/)** — Syne, Cormorant Garamond, JetBrains Mono
- **Vanilla JavaScript** — No framework, no build step
- **CSS Custom Properties** — Full dark/light theme system
- **Web Storage API** — Progress and XP saved locally in the browser

---

## 🎓 Target Users

- Piano students learning tonal harmony
- Jazz musicians working on chord progressions
- Composers studying harmonic analysis
- Music theory learners at any level

---

## 🔢 Difficulty Levels

| Level | Content |
|-------|---------|
| **Beginner** | Triads, major/minor keys, basic cadences |
| **Intermediate** | Seventh chords, secondary dominants, all cadence types |
| **Advanced** | Modal interchange, altered dominants, modulations |

---

## ⌨️ Keyboard Shortcuts (Free Piano)

| Keys | Notes |
|------|-------|
| `A S D F G H J` | C D E F G A B (octave 4) |
| `W E T Y U` | C# Eb F# Ab Bb (octave 4) |
| `K L` | C D (octave 5) |
| `Z` | Octave down |
| `X` | Octave up |

---

## 📦 Deployment

### GitHub Pages

```bash
cd C:\workspace\harmonia
git init
git add .
git commit -m "feat: initial release of Harmonia"
git branch -M main
git remote add origin https://github.com/USERNAME/harmonia.git
git push -u origin main
```

Then enable **GitHub Pages** in your repository Settings → Pages → Source: `main` branch.

### Netlify / Vercel

Just drag and drop the `harmonia/` folder onto [netlify.com/drop](https://app.netlify.com/drop) for instant deployment.

---

## 📄 License

MIT — free to use, modify, and distribute.

---

*Built with ♪ and a love for harmony.*