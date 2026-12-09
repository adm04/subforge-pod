# SUBFORGE Pod

A bass-enhancer plugin and a 3D handheld music player that run in the browser. Both play real audio through the Web Audio API, and every knob, fader and wheel changes the sound live.

**Live site:** https://adm04.github.io/subforge-pod/

| 3D player (`index.html`) | Plugin (`plugin.html`) |
| --- | --- |
| ![SUBFORGE Pod 3D player](docs/pod.jpg) | ![SUBFORGE bass plugin](docs/plugin.jpg) |

## The 3D player

A pocket player built with [Three.js](https://threejs.org/): matte graphite body, gunmetal rim, recessed glass screen and a scroll wheel that works like one big plugin knob.

- **Drag** the background to turn the device. **Scroll** to zoom. **Double-click** empty space to flip it to the engraved back.
- **Centre button**: play / pause.
- **Wheel**: top opens the menu, left and right skip 10 seconds, bottom plays / pauses.
- **Spin the wheel** to change the volume. On the BASS screen it sets the sub bass boost. A glowing ring around the wheel shows the value.
- **Screens** (switch with MENU or by clicking the screen): Spectrum, Now Playing, Bass, Scope.
- **Finishes**: Studio black, Slate, Silver, Violet, Sunset.
- **Keys**: Space play/pause · ↑/↓ volume · ←/→ skip · M next screen.

## The plugin

A working version of the SUBFORGE bass plugin UI.

- **Spectrum display**: the live spectrum (8–520 Hz) with SUB 1 (violet) and SUB 2 (orange) bands. Drag a band's dot to set its frequency and gain; scroll on it for gain or width. Double-click the screen, or press the gear, for the oscilloscope.
- **SUB 1**: gain, attack and decay on a band-passed sub with its own compressor. Click FREQ / NOTE to read the frequency as a musical note.
- **SUB 2**: gain, width (bandwidth) and smooth (low-pass).
- **TONE**: saturation drive, with TUBE, TAPE and FUZZ curves (‹ › arrows).
- **STABILISE**: compression amount.
- **HP / LP**: drag the slopes on the filter display.
- **DRY / WET**, **BYPASS** (or press B), **IN / OUT** faders with live meters, phase invert, solo and power per module.
- **Presets**: five built in; the ↓ button saves your own in the browser.
- **Transport**: play / pause, loop, and a waveform of the whole track to click or drag through.

Knobs: drag up or down, or scroll. Hold Shift for fine moves; double-click resets.

## Your own music

Press **Load song** (or the ↑ button in the plugin header), or drag an audio file onto either page. Files stay in your browser; nothing is uploaded.

## Run it locally

There is no build step. Serve the folder over HTTP so the pages can load `assets/track.mp3`:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening the files straight from disk (`file://`) blocks the track from loading in most browsers.

## Files

```
index.html        3D player (Three.js r128 from cdnjs)
plugin.html       bass plugin UI
assets/track.mp3  demo track
assets/cover.jpg  cover art shown on the player
docs/             screenshots for this README
```

## Deploying

The site is served by GitHub Pages from the `main` branch root. `.nojekyll` makes Pages serve the files as they are. Step-by-step setup, updating and troubleshooting are in [DEPLOYMENT.md](DEPLOYMENT.md).

## Credits

- Demo track: "AKAI (Super Slowed + Reverb)" by UdieNnx. Replace `assets/track.mp3` to ship a different song.
- Fonts: Manrope, Michroma and Share Tech Mono from Google Fonts.
- 3D: Three.js.
