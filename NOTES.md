# Notes

## User preferences (session 1)
- The user (Arabic-speaking) requested a **reference page for new Muslims**: bilingual English + Arabic, covering how to pray in an innovative educational way, plus educational pronunciation of verses. Creativity was explicitly invited ("وأنت ابتكر من عندك").
- User communicates in Saudi/Arabic. The page itself is English-primary with Arabic translations, but I should keep talking with the user in Arabic where natural.
- Treat this as a **reference document** (not a single short lesson) per the user's framing — a companion a new Muslim returns to. Accuracy of Qurʾān/ḥadīth text is the highest priority.
- **Audio quality matters a lot to this user.** Browser TTS was rejected as "سيء جدا". Use real reciter audio (Quran.com CDN) for Qurʾān, and `edge-tts` `ar-SA-HamedNeural` for non-Qurʾānic phrases. Never use `speechSynthesis`.

## Working directory note
- opencode was started from `/`. The teaching workspace was created at `/Users/wafaalfaifi/Documents/islam-for-new-muslims` (a sensible, persistent home for an ongoing teaching relationship).
