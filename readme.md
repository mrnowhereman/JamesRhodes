# Andrew James CP

Browser-based Web Audio electric piano and keyboard synth inspired by compact stage piano hardware, featuring six voice profiles (`Wr`, `RdI`, `RdII`, `Clv`, `Toy`, `CP`), `DRIVE`, `TREMOLO / WAH`, `CHORUS / PHASER`, `D.DELAY / A.DELAY`, `REVERB`, adjustable `SUSTAIN`, damper pedal latch, and Web MIDI In/Out.

## Live App
Hosted via GitHub Pages at:
`https://mrnowhereman.github.io/AndrewJames-CP/`

## Files
- `index.html` — Complete synth UI and Web Audio / Web MIDI engine.
- `manifest.json` — Standalone app manifest.
- `sw.js` — Service worker for offline caching.
- `README.md` — Project documentation.

## Usage
1. Open `index.html` in a modern browser (or via GitHub Pages).
2. Tap or drag across the 37-key bed (vertical position influences strike velocity).
3. Drag knobs up/down, tap voice labels or drag the `TYPE` knob, toggle 3-way switches, and slide `VOL` / `OCT` faders.
4. Click **MIDI I/O** in a Web MIDI–capable browser to connect MIDI input/output devices.
