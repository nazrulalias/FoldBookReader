# FoldBookReader

**A physical-feeling Android ebook & word-synced audiobook reader crafted for foldables (especially Samsung Galaxy Z Fold 8) and standard Android phones.**

[![Download Latest APK](https://img.shields.io/badge/Download-Latest%20APK%20(v2.0.0)-2ea44f?style=for-the-badge&logo=android)](../../releases/latest)
[![Support on SociaBuzz](https://img.shields.io/badge/Support%20Developer-SociaBuzz-ff6b35?style=for-the-badge&logo=heart)](https://sociabuzz.com/yoealias/support)
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android)

> **Free Public Preview** — FoldBookReader is free to try with no ads and no tracking. If you enjoy using it and want to support ongoing development, you can leave a tip on **[SociaBuzz](https://sociabuzz.com/yoealias/support)**!

---

## Highlights

### Real Hardcover Book Feel
- **Two-Page Open Book Spread** on unfolded foldables & tablets (and crisp single-page mode on cover screens and phones), with dynamic 3D page-edge thickness and a hinge-aware center spine shadow.
- **Interactive 3D Page Curl** that tracks your finger at any drag angle, plus tap-zone and Volume-key page turns.
- **Outer Cover Screen Book Jacket**: Displays your book's cover on the outer display when unfolded, with 4 styles and seamless Inner ↔ Cover handoff without losing your page or Follow-Along playback.
- **5 Paper Themes & Clean Typography**: Classic Cream, Vintage Parchment, Crisp Ivory, Botanical Sage, and Midnight Vellum, paired with bundled open-source **Source Sans 3**, EPUB Publisher Style, Serif, Roman, Sans, and Mono fonts.

### 100% Offline Word-by-Word Audiobook Follow-Along
- Pair any `.epub` / `.txt` book with your own `.m4b` (including 20+ hour audiobooks) or multi-file `.mp3` audiobook folder.
- **On-Device Forced Alignment**: Uses offline **Vosk** speech recognition + optional **Wav2Vec2 ONNX CTC** forced alignment to highlight each spoken word in real time with smooth 120 FPS gliding — completely offline, private, and free.
- **Play From Page**: Flip ahead or back to any page and jump playback directly to the sentence you're looking at.
- **Audio Mode & Controls**: Dedicated Audiobook Player with fixed-height live transcript box, 1-tap **Audio Quote Clips**, lock-screen / Bluetooth / Galaxy Buds controls (`-15s` / `+30s` / scrub bar).

### Streamlined Reader Tools & Widgets
- **Unified 120 Hz Scrubber**: Switch cleanly between **Pages**, **Chapters**, and **Audio** timelines with live previews and haptic chapter ticks.
- **In-Book Full-Text Search**: Fast keyword search with highlighted snippets and jump-to-page results.
- **Home Screen Widgets**: Floating Wooden Bookshelf widget (4 most recent books with live progress bars) and a companion *Now Reading & Listening* widget.

---

## How to Install (Sideload APK)

1. Open the **[Releases](../../releases/latest)** page on your Android phone and download **`FoldBookReader-v2.0.0-release.apk`**.
2. Tap the downloaded APK file.
3. If Android prompts you, tap **Settings** and enable **Allow from this source** ("Install unknown apps") for your browser or file manager.
4. Tap **Install** and open **FoldBookReader**.

> **Tip**: All official releases are signed with the same release key, so future updates install cleanly right over your existing version without losing your library or bookmarks.

---

## First-Time Audiobook Follow-Along Setup

1. Import your `.epub` book from the Bookshelf (`+` button).
2. Open the book, switch to **Follow-Along** or **Audio**, and attach your `.m4b` file or `.mp3` audiobook folder.
3. Open **Settings → Storage** and download the free offline speech model:
   - **Vosk 128 MB Pro** *(recommended for best accuracy)* or **40 MB Lite**
   - Optional: enable **Ultra-Precision CTC Aligner (~95 MB)** for ±50 ms word-by-word highlighting
4. Press **Play** — rolling 45-second lookahead automatically aligns words ahead of where you're listening!

---

## Privacy & Offline-First
- **No ads, no analytics, no accounts required.**
- All books, audiobooks, bookmarks, and Vosk / ONNX speech models stay 100% on your device.
- *(Optional cloud AI TTS only activates if you explicitly enter your own Gemini API key in Settings.)*

---

## Feedback & Bug Reports
Found a bug or have an idea? Open an issue in **[Issues](../../issues)** — please include your device model, Android version, and book/audio format so I can reproduce and fix it quickly.

## Support Development
FoldBookReader is an independent project built out of a love for reading and audiobooks. If it makes your reading experience better, you can support future updates here:

👉 **[Support on SociaBuzz](https://sociabuzz.com/yoealias/support)**

---

## Open-Source Credits
FoldBookReader gratefully uses these open-source libraries and assets:
- [Jetpack Compose & AndroidX](https://developer.android.com/jetpack/compose) (Apache-2.0)
- [AndroidX Media3 ExoPlayer](https://github.com/androidx/media) (Apache-2.0)
- [Vosk Offline Speech Recognition](https://alphacephei.com/vosk/) (Apache-2.0)
- [ONNX Runtime Mobile](https://onnxruntime.ai/) (MIT)
- [Adobe Source Sans 3](https://github.com/adobe-fonts/source-sans) (SIL Open Font License 1.1)
