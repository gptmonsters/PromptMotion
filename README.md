# PromptMotion

**Create motion graphics directly in your browser.**

PromptMotion is an offline-capable, browser-based motion graphics editor with optional AI-assisted scene generation, timeline editing, audio and voiceover tools.

[Launch the live demo](https://promptmotion-nine.vercel.app/)

## Features

- Manual scene editing with HTML, CSS and Canvas JavaScript.
- AI Studio with configurable providers, models, skills and optional scene review.
- Timeline duration controls, range trimming and undo.
- Local audio and voiceover editing, with optional ElevenLabs narration.
- IndexedDB project storage and offline PWA support.
- Browser-dependent WebM or MP4 export.
- ZIP-based skill import without executing plugin scripts.

## Getting started

No build step or backend is required.

```bash
git clone https://github.com/gptmonsters/PromptMotion.git
cd PromptMotion
python3 -m http.server 8080 --bind 127.0.0.1
```

Open http://localhost:8080 in Chrome or another compatible browser. You can also open index.html directly for manual editing; PWA installation requires HTTPS or localhost.

## How to use

1. Create a blank project from My Projects.
2. Add a scene manually or generate scenes using AI Studio.
3. Select a scene and choose Edit to change its duration or content. Use Edit scene code to test HTML, CSS and Canvas JavaScript.
4. Use Trim to delete a range or keep only a selected range. Choose whether audio should be trimmed too.
5. Import music or voiceover, adjust volume, start time and trim.
6. Preview your work and wait for the green save indicator.
7. Export the video and keep the app open until rendering completes.

## AI configuration

In Settings, choose a provider and model, enter your own API key and save the configuration. Custom providers require a compatible HTTPS OpenAI Chat Completions endpoint. Optional ElevenLabs narration requires a voice ID and API key. AI features require internet access and may incur provider charges. Manual editing does not require keys.

Skills can be imported as ZIP files (up to 5 MB, 250 entries and 32,000 selected characters). Review their contents before enabling them. Scripts and MCP are not executed.

## Privacy and limitations

Projects and audio are stored in IndexedDB in the current browser. There is no cloud sync. Clearing site data removes local projects; JSON exports do not include audio or passwords. Use a single tab. Optional password-protected key storage requires a password of at least eight characters; forgotten passwords cannot be recovered. AI requests send relevant prompts, skills and optional review images or narration to the configured providers. Use restricted keys and trusted projects only. Generation and export require the app to remain open. Export format depends on browser support.

## Project structure

- `index.html` — editor, Canvas rendering and Web Audio.
- `sw.js` — offline caching.
- `manifest.webmanifest` — PWA configuration.
- App icons — installable app assets.

Includes fflate 0.8.2 (MIT) for ZIP handling.

## Screenshots

Verified screenshots are pending. Explore the live demo in the meantime.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and improvements are welcome.

## License

See [LICENSE](LICENSE).
