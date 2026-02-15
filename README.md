# Nirvana's Studio

Modern, earthy-toned DAW inspired by FL Studio, built with Electron + React.

## Features (MVP)
- Create a project
- Import audio clips (WAV/AIFF/MP3)
- Multitrack timeline with clip positioning
- Basic MIDI piano roll (double-click to add notes)
- Play/stop transport
- Export WAV mixdown

## Run
```bash
npm i
npm run dev
```

## Export
Use the `Export WAV` button in the top bar.

## Notes
- Audio engine uses Web Audio for the MVP.
- The UI and engine interface are structured to allow a native audio engine and plugin host later.
- See docs/PLUGIN_ARCH.md for the expansion plan.
