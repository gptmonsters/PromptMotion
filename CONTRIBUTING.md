# Contributing to PromptMotion

Good first contributions include reproducing a browser-specific problem, improving a Hausa translation, documenting a confusing control or adding a small example that works without credentials.

## Start a change

1. Search [existing issues](https://github.com/gptmonsters/PromptMotion/issues). For a significant feature, describe the workflow first. For vulnerabilities, use the [security policy](SECURITY.md).
2. Fork the repository and clone your fork. Replace `YOUR-USERNAME` below.
3. Create a branch and serve the static app.

```sh
git clone https://github.com/YOUR-USERNAME/PromptMotion.git
cd PromptMotion
git switch -c fix/short-description
python3 -m http.server 8080 --bind 127.0.0.1
```

Visit [localhost:8080](http://localhost:8080). Use a separate browser profile for testing so you do not overwrite personal projects.

## Where to work

| File | Responsibility |
| --- | --- |
| `index.html` | UI, playback, scene sandbox, provider requests, IndexedDB storage and media export |
| `sw.js` | Offline cache and update lifecycle. Change the cache version when updating cached assets. |
| `manifest.webmanifest`, `192.png`, `512.png` | Installation metadata and icons |
| `vercel.json` | Hosting headers |
| `examples/`, `docs/` | Reproducible projects, user guides and screenshots |

Keep manual editing usable offline. Preserve the sandbox, provider separation and opt-in key persistence. Avoid changing the embedded fflate distribution when editing nearby code. Retain third-party notices.

## Check your work

Run the checks relevant to your change and report what you tested.

- Import [First Light](examples/first-light.json). Confirm three scenes and 12 seconds. Delete seconds 5–6, check for 11 seconds and undo.
- Try a phone-sized viewport and desktop. Check keyboard focus, labels and access to the bottom tools.
- Import a short recording, wait for the saved indicator, reload offline and confirm playback. Use disposable data for password tests.
- For rendering changes, test the [custom scene example](docs/GUIDE.md#edit-scene-code) and export a short clip. Check the download in another player.
- For provider changes, use mock responses. Cover a missing key, a rejected request and a malformed result. Never commit credentials or real user data.

## Submit

Commit only the intended files, push your branch to your fork and open a pull request against `main`. Describe the user-visible change and any limitations. Include screenshots for UI changes and credit assets you have permission to share. Follow the [community guidelines](CODE_OF_CONDUCT.md). Contributions are distributed under the [MIT License](LICENSE).
