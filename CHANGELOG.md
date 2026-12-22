# Changelog

## v2.0.0 — Initial Public Preview
- **Physical Book Emulation**: Realistic 2-page open book spread on foldables/tablets, dynamic 3D stacked page edges, hinge-aware center spine shadow, and interactive finger-tracking 3D page curl.
- **Outer Cover Screen Display**: Dual-screen book jacket projection with 4 cover styles and seamless Inner ↔ Cover screen handoff during reading and Follow-Along playback.
- **Offline Word-by-Word Audiobook Follow-Along**:
  - Supports single-file 20+ hour `.m4b` audiobooks and multi-file `.mp3` folders via Jetpack Media3 ExoPlayer.
  - 100% on-device speech alignment using offline **Vosk** (`40 MB Lite` or `128 MB Pro`) + optional **Wav2Vec2 ONNX CTC** (±50 ms word-level accuracy) with rolling 45-second lookahead.
  - Smooth 120 FPS word-to-word highlight gliding, Play-from-Page seeking, and Bluetooth latency compensation.
- **Minimal 120 Hz Reader HUD**:
  - Unified `[ Pages | Chapters | Audio ]` scrub bar with live scene previews and haptic chapter ticks.
  - Compact centered floating dock on unfolded landscape screens.
  - Full-text in-book Search, 1-tap Audio Quote Clips, and lock-screen / Bluetooth / Galaxy Buds media controls.
- **Home Screen Widgets**: Floating Wooden Bookshelf widget (most recent 4 books with live reading progress bars) and companion "Now Reading & Listening" quick-resume widget.
- **Open-Source Typography**: Bundled Adobe **Source Sans 3** (SIL OFL) alongside EPUB Publisher Style, Literary Serif, Classic Roman, Modern Sans, and Manuscript Mono.
