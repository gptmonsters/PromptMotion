<div align="center">
  <img src="192.png" width="72" height="72" alt="">
  <h1>PromptMotion</h1>
  <p><strong>Make motion graphics in your browser, one editable scene at a time.</strong></p>
  <p><a href="https://promptmotion-nine.vercel.app/"><strong>Open the editor</strong></a> · <a href="https://raw.githubusercontent.com/gptmonsters/PromptMotion/main/docs/media/walkthrough.mp4">Watch the 20-second demo</a> · <a href="docs/GUIDE.md">User guide</a> · <a href="LICENSE">MIT license</a></p>
</div>

![PromptMotion on desktop showing the First Light title, scene controls and three clips on a twelve-second timeline](docs/media/editor.jpg)

PromptMotion turns text, shapes and audio into short animated videos. Start with the built-in effects, write your own HTML, CSS and Canvas JavaScript, or ask an AI model to draft a scene. You can inspect and edit the result before exporting.

**No account or API key is required to edit, preview or export.** The editor runs on your device. After the first successful online load and cache setup, you can work offline. AI generation and model lookup require a connection to a provider you choose.

## Make your first video

Try the same project shown above. It has three four-second scenes, no external assets and no custom JavaScript.

1. [Download First Light](https://raw.githubusercontent.com/gptmonsters/PromptMotion/main/examples/first-light.json). If your browser displays the JSON, save the file with a `.json` extension.
2. [Open PromptMotion](https://promptmotion-nine.vercel.app/), select the **folder** icon and expand **Import or export JSON**. Choose the downloaded file.
3. Select **First Light** on the timeline, open **Edit**, change the title to **Morning Light** and choose **Apply changes**.
4. Press **Play**. Open **Trim**, enter **5** and **6** seconds, then choose **Delete range**. The project now runs for 11 seconds. Use **Undo** to bring it back to 12.
5. Choose **Export** and select a video format offered by your browser. Keep the tab visible until the download finishes.

[Download the silent walkthrough (MP4)](docs/media/walkthrough.mp4) · [Read the walkthrough transcript](docs/GUIDE.md#walkthrough-transcript)

## Explore the editor

| Tool | What you can do |
| --- | --- |
| **Scenes** | Combine waves, orbits, tunnels, gradients and typography. Change order, duration, color and animation. |
| **Timeline** | Scrub, zoom, split, duplicate, delete, keep a range or trim audio along with the video. |
| **Audio & Voice** | Import music and recorded narration, adjust their starting positions and levels, or synthesize speech with ElevenLabs. |
| **AI Studio** | Generate a full project or revise one selected scene. Set **Seconds** (1–180) or type a duration in your prompt. Choose visual or code review. |
| **Skills** | Choose a style or **No skill**. Store full plugin ZIPs and share only selected text with AI. |
| **My projects** | Keep separate projects and audio in this browser, set a local password and save scene JSON. |

<p align="center">
  <img src="docs/media/mobile.jpg" width="23%" alt="Portrait preview of Blue Hour in the phone layout">
  &nbsp;
  <img src="docs/media/trim.jpg" width="72%" alt="Desktop Trim timeline dialog with start and end controls">
</p>

Choose **16:9** for a landscape video, **9:16** for a vertical clip, or **1:1** or **4:5** for a feed post. Check the text layout again after changing ratios.

## Install or run locally

On Android or desktop, open the [live app](https://promptmotion-nine.vercel.app/) in a compatible browser and select **Install app** from its menu. On iPhone, open the site in Safari and use **Share → Add to Home Screen**.

To run a copy you can inspect yourself, use Git and Python 3. There is no package installation or build step.

```sh
git clone https://github.com/gptmonsters/PromptMotion.git
cd PromptMotion
python3 -m http.server 8080 --bind 127.0.0.1
```

Open [http://localhost:8080](http://localhost:8080). On Windows, use `py -3` in place of `python3`. For a hosted copy, serve the static files over HTTPS. [Installation and offline checks](docs/GUIDE.md#installation-and-offline-use)

## Optional AI workflow

![AI Studio with a sample prompt, twelve-second duration and automatic review selected beside the manually built First Light project](docs/media/studio.jpg)

The screenshot shows a prompt ready to submit alongside the manual example. Actual generated scenes depend on your model.

> Create a 12-second title sequence about dawn. Use three four-second scenes. Start with violet waves, move into slow blue orbits and finish with a warm sunrise. Keep each title under four words. Use continuous motion and a clean background.

Use **Settings → Motion provider** to configure a model. Gemini, Claude, OpenAI, Grok, OpenRouter, DeepSeek, Groq, Mistral and Together AI have presets. The **Custom** and **Cursor** entries require a compatible HTTPS Chat Completions endpoint. A subscription to a chat app does not guarantee API access.

Select a timeline clip and drag either edge to trim it. The ruler keeps the same scale after a cut.

Keys stay in memory by default. Open **Settings → API key storage → Forget after…** to set a timer in minutes, hours or days. Saving again restarts the timer for all motion and voice keys.

**Before entering a key**, read [what leaves your browser](SECURITY.md#data-flow). The provider receives your request directly. Browser code can access keys while in use. Use a restricted key, set a budget where supported and leave key storage disabled on shared devices.

## Storage and export

- Projects and audio live in IndexedDB for the current browser profile and site address. The hosted app and a localhost copy have separate workspaces.
- A project JSON file contains scenes and their source code. **Keep your original audio files separately.** Clearing site data can erase the workspace. There is no password recovery.
- Video recording runs in real time. WebM and MP4 options depend on the browser. You can also save an individual frame as PNG.

## Documentation and community

- [Step-by-step guide](docs/GUIDE.md) covers audio, AI, plugins, scene code, saving, export and troubleshooting.
- [Hausa quick guide](docs/HAUSA.md) · [First Light project](examples/first-light.json)
- [Contribute](CONTRIBUTING.md) · [Report a bug or request a feature](https://github.com/gptmonsters/PromptMotion/issues/new/choose) · [Security and privacy](SECURITY.md)
- [Version history](CHANGELOG.md) · [Community guidelines](CODE_OF_CONDUCT.md)

## License

PromptMotion is available under the [MIT License](LICENSE). The bundled fflate 0.8.2 library retains its [original MIT notice](THIRD_PARTY_NOTICES.md).
