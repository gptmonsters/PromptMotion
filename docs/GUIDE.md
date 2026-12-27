# PromptMotion user guide

[Editor](https://promptmotion-nine.vercel.app/) · [Overview](../README.md) · [Hausa](HAUSA.md) · [Security](../SECURITY.md)

This guide uses version 0.6. Start with the manual workflow if you want to try the editor without sending a request to an AI service.

## Installation and offline use

1. Open the [live editor](https://promptmotion-nine.vercel.app/) in a normal browser window. Let the first load finish while online.
2. On Android or desktop, select the download-shaped **Install app** button in the header. If your browser offers installation in its menu, you can use that instead. On iPhone, open the URL in Safari and use **Share → Add to Home Screen**.
3. Reopen the same address. For a quick offline check, disconnect from the network, reload, add a scene and press **Play**. If the editor does not load, reconnect and check that the browser permits site storage and service workers.
4. Reconnect before listing models, generating scenes or requesting speech. Keep the editor visible during generation and export.

**For local development**, follow the [local server instructions](../README.md#install-or-run-locally). Run the server from the project directory. Opening a file directly does not register the offline worker. On a phone, localhost refers to the phone itself.

## Create a project

1. Open the folder icon in the top bar. In **My projects**, choose **New blank project**. Existing projects remain in the list.
2. Open the folder again, enter a project name and choose **Rename**.
3. Select the ratio button above the preview. Try **16:9** for the example or **9:16** for vertical video. A ratio change affects the whole project.
4. Choose **+ Scene**. On a phone the editing tools open in a bottom sheet. Close it with **×** to return to the preview.
5. Set **Eyebrow** to `01 / DAWN`, **Title** to `First Light`, **Subtitle** to `A study in color and motion`, **Background** to **Waves**, **Animation** to **Rise** and **Duration** to **4** seconds.
6. Choose **Apply changes**. Move the playhead to the beginning and press **Play**. On a keyboard you can also press Space outside a text field.
7. Duplicate the clip twice. Use **Scenes** to select each copy. Change the second to **Blue Hour** with **Orbit** and **Zoom**, then the third to **After Glow** with **Sunrise** and **Slide**. Apply each edit. The timeline should now total 12 seconds.

To skip the setup, download [first-light.json](https://raw.githubusercontent.com/gptmonsters/PromptMotion/main/examples/first-light.json). Open **My projects → Import or export JSON** and select it. The sample uses built-in effects. It contains no audio or executable scene code.

![Desktop editor with the title and animation controls open](media/editor.jpg)

## Trim and arrange clips

The white playhead marks the current time. Tap the ruler to jump to a position. Use the minus and plus buttons around the zoom slider to adjust timeline precision.

| Goal | Steps |
| --- | --- |
| Split one clip | Place the playhead at least 0.25 seconds from both edges. Press the scissors icon. |
| Shorten a scene | Select the clip and drag its left or right handle inward. The ruler keeps its scale. This edits video only. |
| Remove a section | Select **Trim**, set **From** and **To** in seconds, then choose **Delete range**. Later clips move left. |
| Keep an excerpt | Select **Trim**, enter the two times and choose **Keep only range**. |
| Shorten one end | Position the playhead inside the clip. Choose **Trim left** to drop the beginning or **Trim right** to drop the end. |
| Change speed of a built-in scene | Change its **Duration** in **Edit** and apply. The animation now plays across the new duration. |
| Reorder | In **Edit**, use **Earlier** or **Later**. Check narration timing again. |
| Undo a cut | Press **Undo** in the toolbar or use Ctrl+Z outside a text input. Undo history is local to the current editing session. |

When an audio track is present, **Trim music and voice with video** is checked by default. Clear it to edit only the visuals. If a cut would leave a fragment shorter than 0.25 seconds, move the boundary or remove the entire clip.

![Trim dialog showing a range from 1.50 to 2.50 seconds](media/trim.jpg)

## Add audio and narration

1. Select **Audio** and choose an audio file you have permission to use. Use **Voice** to import a separate recording. Each lane holds one track. Importing a replacement changes that lane.
2. **Timeline start** delays playback within the project. **Trim from beginning** skips part of the source file. To skip a two-second count-in and start the remaining sound at video time 1.5 seconds, enter **2** for trim and **1.5** for start.
3. Lower the music level under speech and preview both lanes. The speaker control mutes preview only. Set a track's volume to zero or remove it to silence it in the export.
4. For generated speech, expand **Voice-over · ElevenLabs** in Settings. Enter your key, choose a speech model or enter its ID, provide a voice ID and save. Open **Voice**, review the script and choose **Generate with ElevenLabs**.

A short voice-over leaves the remaining visuals intact. Audio past the end of the video is cut during export. Extend a scene or shorten the narration if the last sentence is missing.

## Generate scenes with AI

![AI Studio with its prompt, project length, skill and review settings](media/studio.jpg)

### Connect a model

1. Read [what the app sends](../SECURITY.md#data-flow). Use an API key you control, never an account password.
2. Open the gear icon and choose **Motion provider**. The built-in providers attempt to list models after you enter a key. For **Custom** or **Cursor**, verify the HTTPS base URL first, then enter the key and select **Find models**. Use the base URL including the API version, without the final `/chat/completions` path.
3. Select a model or type the **Model ID**. Pick one that can produce structured text and code. A listed model may still reject image input or require separate access.
4. Choose **This tab only**, **Forget after…** (1 minute to 365 days) or **Remember until I clear keys**. The last two require a local password. The choice covers all providers and voice. Choose **Save & use provider** to apply it and restart any timer. Switch providers from the menu at the top of AI Studio. If model discovery is unavailable, check the ID in the provider's own dashboard.
5. For an initial test, turn off **Auto-review preview** and **Generate voice-over**. This keeps the first request simple.

### Generate and revise

1. In **AI Studio**, use **Full project** for a new sequence. This replaces the current scenes. Save a JSON copy first if you want to keep both versions.
2. Set **Seconds** to **12**. A duration in English or Hausa can fill this field automatically. A manual value takes priority until you select **Use prompt time**. Choose 1–180 seconds. Choose a skill and enter a prompt that describes the subject, timing, language and layout.

   > Create a 12-second Hausa introduction to a photography course. Use three scenes of four seconds each. Open with “Koyi ɗaukar hoto”, animate an aperture diagram, then end with “Fara yau”. Keep the titles large and leave space around the edges.

3. Choose **Generate motion** and keep the tab open. Preview each scene. Check spelling, contrast, timing and the safe area around the title.
4. To revise one scene, select its clip, choose **Edit with AI**, verify **Selected scene** and set the desired duration. For example, ask the model to slow the aperture animation and retain the title.
5. Enable **Auto-review preview** for one extra correction pass. Choose **Code review** for text models or **Visual review** to send samples to an image-capable model. The app samples frames at 15%, 55% and 90% of each working scene. This can increase provider charges. A failed review can leave the original draft in place.

## Edit scene code

Select a scene, open **Edit**, then **Write custom code** or **Edit scene code**. Canvas is the background. The HTML layer sits above it. Use the three fields separately.

**HTML**

```html
<div class="headline">{{title}}</div>
```

**CSS**

```css
.headline {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  color: white;
  font: bold 68px sans-serif;
  opacity: var(--reveal);
}
```

**JavaScript**

```js
ctx.fillStyle = "#100a24";
ctx.fillRect(0, 0, w, h);
ctx.fillStyle = "#6942ec";
ctx.beginPath();
ctx.arc(w * (0.2 + 0.6 * p), h / 2, 0.24 * Math.min(w, h), 0, 2 * Math.PI);
ctx.fill();
return { "--reveal": Math.min(1, p * 5) };
```

Choose **Test & apply**, then scrub the timeline. The purple circle moves from left to right as the title fades in.

The JS field is a synchronous function body. It receives `ctx`, `w`, `h`, elapsed seconds `t`, normalized progress `p`, `duration` and `scene`. Each frame starts from a reset canvas. Compute motion from time rather than keeping a separate animation loop. Use simple markup, no external resources and no DOM calls. The title, subtitle and eyebrow are available as `{{title}}`, `{{sub}}` and `{{tag}}`.

## Reuse a style

- **Skill.** Open **Skills**, edit the instructions or import a Markdown or text file. Give it a new name and choose **Save & activate**. Select it under **Active skill** in AI Studio.
- **No skill.** Choose **No skill** in AI Studio or Skills to omit style instructions. This is the default for new workspaces. Plugins have their own switches. Turn those off too for a prompt without plugin instructions.
- **Plugin.** In **Skills**, choose **Import plugin ZIP or file**. You can install an entire ZIP without a manifest or import a single file. Search by filename, expand a row to inspect text and tick only the files you want to send. Check the manifest and SKILL.md selections before pressing **Install & enable**. A matching name offers **Replace & enable**.
- **Manage files.** Click the file count to change selections. **Original** downloads the complete original upload, including unchecked files. Reimport older plugins once to restore files that earlier versions skipped.

The browser keeps the original regardless of file type or entry count, subject to available memory, storage and ZIP compatibility. Text preview supports UTF-8 entries up to 8 MiB each. Binary assets, unsupported entries and larger files stay in the original. There is no fixed combined character limit in the editor. Your provider may charge more or reject oversized prompts. Scripts and MCP servers do not run.

## Save, protect and export

1. Wait for the green dot beside the folder icon or **Saved locally**. Reopen the same website in the same browser profile to return to your work.
2. For a local lock, open **My projects → Create browser password**, enter at least eight characters and confirm. **Lock now** reloads the current tab. There is no password recovery.
3. Use **Import or export JSON → Save JSON** for a portable scene copy. Audio, keys, installed plugins and browser passwords are separate. Keep your original recordings. A JSON copy is readable by anyone who has it.
4. Press **Export**. Choose a listed video format or **Save frame PNG**. Keep the editor in the foreground during real-time recording. The canvas uses a 1280-pixel long edge and recording targets 30 fps. Actual performance depends on your device.
5. Play the downloaded video outside the editor. Check the first and last frames, audio levels and total duration.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Empty workspace after changing sites | Return to the original site and browser profile. Export JSON there and reimport it at the new address. Reattach audio separately. |
| Model list fails | Verify the provider, base URL and permissions. Try the exact model ID. Some services block requests directly from browsers. |
| Scene generation fails | Reduce the number of scenes and shorten the prompt. Turn off visual review if the model accepts text only. |
| Export offers only WebM | The current browser did not advertise an available MP4 recording format. Use WebM or try a different browser. |
| Save fails | Keep the tab open, download a JSON copy, check disk space and close competing tabs. Avoid clearing the site's storage. |
| Old version after an update | Reconnect, close old tabs and reopen the app. Back up projects before changing any site data. |

## Walkthrough transcript

[Watch the silent screen recording](https://raw.githubusercontent.com/gptmonsters/PromptMotion/main/docs/media/walkthrough.mp4). The recording advances through selected moments on the timeline.

| Time | Action |
| --- | --- |
| 0–3 s | Rename First Light to Morning Light and apply the change. |
| 3–9 s | Preview the violet waves and move into the blue orbit scene. |
| 9–12 s | Open Trim, cut the interval from second 5 to second 6 and undo. |
| 12–18 s | Move through the second scene into the orange sunrise. |
| 18–20 s | Open Export to see the browser's available recording format and PNG option. |
