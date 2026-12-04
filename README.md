# kawakeb-al-huda-audio
Audio narration files for Kawakeb Al-Huda stories, one MP3 per chapter, served free via Cloudflare Pages.

Layout:
- Egyptian-dialect (ammiya) narration, TTS-generated with Microsoft Edge text-to-speech (not human-recorded): `<slug>/ch-N.mp3`
- Modern Standard Arabic (fusha) narration, TTS-generated (Microsoft Edge `ar-SA-HamedNeural` voice): `<slug>/fusha/ch-N.mp3`
- `audio-manifest.json`: per-story hosted-chapter counts used by the site player to pick the hosted recording before falling back to device text-to-speech.

Chapter N is the Nth `## ` section of the story text. Each recording announces its chapter title first, and the salawat symbol (ﷺ) is spoken in full as "صلى الله عليه وسلم".

`_headers` sets CORS (`Access-Control-Allow-Origin: *`) so the main site (kawakeb-al-huda.pages.dev) can stream the files.

