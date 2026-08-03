# Audio strategy (supersedes LR-0002): real reciter audio everywhere

LR-0002 settled on edge-tts (`ar-SA-HamedNeural`) for non-Qurʾānic prayer phrases. The user still found the pronunciation lacking. Neural TTS has a ceiling; the goal is **human reciter audio for every phrase**.

**Final approach:**
- **7 phrases** — downloaded real reciter audio from the Hisn al-Muslim dataset (`sheikhhanif/Hisnul_Muslim_Database`, `audio/Nhm.mp3`). Mapped via `hisnul_database.csv`:
  - thana=28hm · ruku=33hm (×3) · sujud=41hm (×3) · qawmah "Samiʿa Allāh..."=38hm · jalsa "Rabbi-ghfir lī"=48hm · tashahhud=52hm · durud (Salat Ibrahimiyyah)=53hm
- **takbir & salām** — not standalone in Hisn, so built from real **Mishary Alafasy** word audio (Quran.com CDN `audio.qurancdn.com/wbw/...`) via ffmpeg concat (normalized to 44.1k stereo, 0.13s gap between words):
  - takbir = Allāhu (2:255 w1) + Akbar (29:45 w17)
  - salām = as-salāmu (59:23 w10) + ʿalaykum (6:54 w8) + raḥmatu (11:73 w6) + llāhi (11:73 w7)
- Qurʾān verses still use Quran.com reciter audio (word + ayah).

**Implication:** zero TTS remains in the workspace. For any future phrase, prefer Hisn al-Muslim audio first; otherwise build from Mishary word audio with ffmpeg. `Status: active` (supersedes LR-0002).
