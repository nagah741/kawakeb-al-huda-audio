# kawakeb-al-huda-audio
Audio narration files for Kawakeb Al-Huda stories, one MP3 per chapter, served free via Cloudflare Pages.

Layout:
- Egyptian-dialect (ammiya) narration, TTS-generated with Microsoft Edge text-to-speech (not human-recorded), voice `ar-EG-ShakirNeural`: `<slug>/ch-N.mp3`
- Modern Standard Arabic (fusha) narration, TTS-generated (Microsoft Edge `ar-SA-HamedNeural` voice): `<slug>/fusha/ch-N.mp3`
- `audio-manifest.json`: per-story hosted-chapter counts used by the site player to pick the hosted recording before falling back to device text-to-speech.

Chapter N is the Nth `## ` section of the story text. Each recording announces its chapter title first, and the salawat symbol (ﷺ) is spoken in full as "صلى الله عليه وسلم".

`_headers` sets CORS (`Access-Control-Allow-Origin: *`) so the main site (kawakeb-al-huda.pages.dev) can stream the files.

Change log:
- 2026-12-04: ammiya now covers every chapter of all 53 stories (ar-EG-ShakirNeural). This batch added 284 missing chapters and re-generated 100 truncated ones (384 files), and re-generated 57 truncated fusha chapters with `ar-SA-HamedNeural`. Each file was checked against the expected duration from its text length.
- 2026-12-04 (later): the story player now always plays the fusha narration (`ar-SA-HamedNeural`) in both ammiya and fusha modes; the ammiya files are kept but unused. 742 fusha chapters were re-generated from the current text after a duration audit (letters spoken per second) found them shorter than their text. Each segment and each chapter was checked against the expected duration, not file size.
- 2026-12-04 (evening): the fusha narration no longer reads the evidence boxes (Quran verses and hadith quotes shown in the page's evidence blocks); they stay on the page as text. 888 fusha chapters that had evidence blocks were re-generated; each was duration-checked.
