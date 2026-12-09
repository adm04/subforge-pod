<div align="center">

# 🎛️ SUBFORGE Pod

**A 3D music player and a skeuomorphic bass plugin that play real audio in the browser.**
Spin the wheel, turn the knobs, drag the bass bands.

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-adm04.github.io-7c3aed?style=for-the-badge)](https://adm04.github.io/subforge-pod/)
[![Plugin](https://img.shields.io/badge/🎚️_Open_Plugin-plugin.html-f97316?style=for-the-badge)](https://adm04.github.io/subforge-pod/plugin.html)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-r128-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Web Audio API](https://img.shields.io/badge/Web_Audio_API-live_DSP-8b5cf6?style=flat-square)
![No build step](https://img.shields.io/badge/build-none_needed-22c55e?style=flat-square)

[![GitHub Pages](https://img.shields.io/github/deployments/adm04/subforge-pod/github-pages?label=pages&style=flat-square&logo=github)](https://adm04.github.io/subforge-pod/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/adm04/subforge-pod?style=flat-square)](https://github.com/adm04/subforge-pod/commits/main)
[![Repo size](https://img.shields.io/github/repo-size/adm04/subforge-pod?style=flat-square)](https://github.com/adm04/subforge-pod)
[![Stars](https://img.shields.io/github/stars/adm04/subforge-pod?style=flat-square)](https://github.com/adm04/subforge-pod/stargazers)

</div>

---

## 📸 Preview

| 🎧 3D player · `index.html` | 🎚️ Bass plugin · `plugin.html` |
| :---: | :---: |
| ![SUBFORGE Pod 3D player](docs/pod.jpg) | ![SUBFORGE bass plugin](docs/plugin.jpg) |

## ✨ Highlights

- 🔊 **Real audio, not a mockup.** Every knob, fader and wheel changes the sound live through the Web Audio API.
- 🎧 **3D handheld player** built in Three.js, with a scroll wheel that works like one big plugin knob.
- 🎚️ **Full bass plugin UI**: two sub bands, saturation, compression, filters, presets and meters.
- 📂 **Load your own song.** Files stay in your browser; nothing is uploaded.
- ⚡ **Zero build.** Plain HTML, CSS and JS. Serve the folder and it runs.

## 🎧 The 3D player

A pocket player with a matte graphite body, gunmetal rim, recessed glass screen and a working scroll wheel.

| Action | What it does |
| --- | --- |
| **Drag** background | Turn the device |
| **Scroll** | Zoom |
| **Double-click** empty space | Flip to the engraved back |
| **Centre button** | Play / pause |
| **Wheel** top · left/right · bottom | Menu · skip 10 s · play/pause |
| **Spin the wheel** | Volume (sub bass boost on the BASS screen) |

- **Screens:** Spectrum, Now Playing, Bass, Scope (switch with MENU or click the screen).
- **Finishes:** Studio black, Slate, Silver, Violet, Sunset.

**Keys:** <kbd>Space</kbd> play/pause · <kbd>↑</kbd>/<kbd>↓</kbd> volume · <kbd>←</kbd>/<kbd>→</kbd> skip · <kbd>M</kbd> next screen

## 🎚️ The plugin

| Module | Controls |
| --- | --- |
| **Spectrum display** | Live 8–520 Hz spectrum with SUB 1 (violet) and SUB 2 (orange). Drag a band's dot for freq + gain, scroll for gain or width. Double-click or ⚙ for the oscilloscope. |
| **SUB 1** | Gain, attack, decay on a band-passed sub with its own compressor. Click FREQ / NOTE to read it as a musical note. |
| **SUB 2** | Gain, width (bandwidth), smooth (low-pass) |
| **TONE** | Saturation drive with TUBE, TAPE and FUZZ curves (‹ › arrows) |
| **STABILISE** | Compression amount |
| **HP / LP** | Drag the slopes on the filter display |
| **Output** | DRY / WET, BYPASS (<kbd>B</kbd>), IN / OUT faders with meters, phase invert, solo, power per module |
| **Presets** | Five built in; ↓ saves your own in the browser |
| **Transport** | Play / pause, loop, and a clickable waveform of the whole track |

> 💡 **Knobs:** drag up/down or scroll. Hold <kbd>Shift</kbd> for fine moves. Double-click to reset.

## 🎵 Use your own music

Press **Load song** (or ↑ in the plugin header), or drag an audio file onto either page.

## 🚀 Run it locally

No build step. Serve the folder over HTTP so the pages can load `assets/track.mp3`:

```bash
git clone https://github.com/adm04/subforge-pod.git
cd subforge-pod
python3 -m http.server 8000
```

Open http://localhost:8000. Opening the files straight from disk (`file://`) blocks the track in most browsers.

## 🗂️ Project structure

```
subforge-pod/
├── index.html        # 3D player (Three.js r128 from cdnjs)
├── plugin.html       # bass plugin UI
├── assets/
│   ├── track.mp3     # demo track
│   └── cover.jpg     # cover art on the player
├── docs/             # README screenshots
├── DEPLOYMENT.md     # hosting guide
└── LICENSE
```

## 🌐 Deploying

Served by GitHub Pages from the `main` branch root. `.nojekyll` makes Pages serve files as they are. Setup, updating and troubleshooting are in [DEPLOYMENT.md](DEPLOYMENT.md).

## 🙌 Credits

- **Demo track:** "AKAI (Super Slowed + Reverb)" by UdieNnx. Replace `assets/track.mp3` to ship a different song.
- **Fonts:** Manrope, Michroma and Share Tech Mono from Google Fonts.
- **3D:** [Three.js](https://threejs.org/).

## 📄 License

Code is released under the [MIT License](LICENSE). The demo track and fonts belong to their owners and are not covered by it.

<div align="center">

---

Made by **[Arkadeb Mondal](https://www.linkedin.com/in/arkadeb-mondal-147a441b7)** ·
[Portfolio](https://admuxportfolio.vercel.app) ·
[Behance](https://www.behance.net/arkadebmondal)

⭐ Star the repo if you liked it

</div>
