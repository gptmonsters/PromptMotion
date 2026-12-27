# Security and privacy

## Try it without credentials

Manual editing, the [sample project](examples/first-light.json), importing your own recordings and local export do not require API keys. If you do not trust a hosted build, inspect the source and run a local copy at a revision you have reviewed.

## Data flow

| Action | Destination and content |
| --- | --- |
| Load the editor | The hosting service receives ordinary web requests for the app files. The service worker caches app files for offline use. |
| Edit or record a video manually | The browser renders locally. Project state and audio are stored in IndexedDB. |
| Find models | The selected service receives the API credential and a model-list request. For built-in providers this lookup can begin as you enter a key. |
| Generate or revise | The selected provider receives the key in a request header, your prompt, active skill, checked text from enabled plugins, generation settings and any selected scene supplied for revision. |
| Review a draft | The model provider receives the draft, rendering diagnostics and, in visual review only, sampled preview images, which may contain visible text or sensitive details. |
| Generate speech | ElevenLabs receives the narration text, voice and model selection and its own API credential. |

PromptMotion has no application backend for proxying AI calls. A custom endpoint receives the key you supply to it. Check its domain before making a request. Providers apply their own billing and retention policies.

## Keys and local storage

- A key used by a browser app is accessible to running code. An altered hosted build, malicious browser extension or compromised device can expose it. Open source alone does not guarantee that a hosted copy matches a particular commit.
- Use a separate restricted key, low spending limits and a trusted browser profile. Never enter your chat account password as an API key.
- Keys are held in memory by default. A local password enables timed or indefinite storage for all motion and voice keys. Saving provider settings restarts any timer. Expiry uses the device clock. When the app is closed, expired keys are skipped on unlock and removed on the next successful workspace save. Expiry does not revoke a provider key. **Clear all keys** forgets the configured credentials. Revoke a suspected leak in the provider dashboard as well.
- The app uses AES-GCM for workspace records. Without a password, the local key is stored alongside the data. With a password, PBKDF2 derives a key that protects the workspace key. The lock is local and does not protect an unlocked session. Close other tabs before changing the password.
- Original plugin uploads stay in browser storage, including unchecked files. Review preselected manifests and skill text before enabling. The **Original** download includes every file.
- Project JSON is unencrypted and may contain executable scene JavaScript. Import only trusted projects. Plugin text can influence the code an AI provider returns.

## Report a vulnerability

Use [GitHub private vulnerability reporting](https://github.com/gptmonsters/PromptMotion/security/advisories/new) if available. Otherwise ask the [maintainer](https://github.com/gptmonsters) for a private channel without posting exploit details. Include the affected revision, browser, impact and a minimal reproduction with fictional data. Never include real tokens, recordings, unlocked project databases or private prompts.
