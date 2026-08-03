# Audio strategy: real neural voice, never browser TTS

Status: **superseded by LR-0003** (real reciter audio everywhere). Kept for history.

The first version used the browser's `speechSynthesis` API for the prayer-posture phrase buttons (takbīr, thana, rukūʿ/sujūd dhikr, etc.). This sounded bad — on macOS with no Arabic voice installed it fell back to reading the Latin transliteration in a robotic English accent. The user rightly called the pronunciation "سيء جدا".

**Fix:** generated every phrase as a local `.mp3` with Microsoft's neural TTS via `edge-tts` (Python), using the **`ar-SA-HamedNeural`** voice (Saudi male, prayer-appropriate), rate −8%, with full Arabic diacritics for clean pronunciation. Files live in `assets/audio/`. The page now plays these local files; browser TTS was removed entirely.

**Implication for future lessons:** for any Arabic phrase that is NOT a verbatim Qurʾān word/ayah (so it can't reuse the Quran.com CDN), generate it with `edge-tts` + `ar-SA-HamedNeural` and store it in `assets/audio/`. Qurʾān text should still use the Quran.com reciter audio (`audio.qurancdn.com/wbw/...` for words, `.../Alafasy/mp3/...` for ayahs) — that is real-reciter quality and authoritative.
