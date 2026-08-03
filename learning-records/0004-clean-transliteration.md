# Transliteration must be learner-clean, not raw-API

The Quran.com API returns word transliteration with tokenization artifacts that look like pronunciation errors to a learner: e.g. `l-lahi` (for ٱللَّهِ), `l-raḥmāni`, `ih'dinā`, `l-mus'taqīma`, `walā`, `l-ḍālīna`. The user flagged verse 1 of Al-Fātiḥah as having "خطأ بالنطق" — the cause was these broken-looking romanisations, not the audio (audio is Mishary wbw, verified correct).

**Rule:** never display raw API transliteration. Clean it before it reaches a learner:
- expand the article: `l-lahi` → `Allāhi`, `l-dīni` → `ad-dīni`
- apply sun-letter assimilation explicitly: `l-raḥmāni` → `ar-raḥmāni`, `l-ṣirāṭa` → `aṣ-ṣirāṭa`, `l-ḍālīna` → `aḍ-ḍālīna`
- drop hamza-separator apostrophes: `ih'dinā` → `ihdinā`, `mus'taqīma` → `mustaqīma`
- keep the ʿayn (ʿ) and emphatic/macron diacritics — those aid pronunciation

Applied across Al-Fātiḥah (word-by-word) and the short surahs (Al-Ikhlāṣ, Al-ʿAṣr, Al-Kawthar).
