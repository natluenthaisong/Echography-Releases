# Echography

**Record a meeting on your Mac, transcribe Thai and English, and click a word to hear it again.** · [ภาษาไทย](README.md)

[**Download Echography 3.1.0 for Mac (.dmg)**](https://github.com/natluenthaisong/Echography-Releases/releases/download/v3.1.0-32/Echography-3.1.0.dmg) · [ZIP and release notes](https://github.com/natluenthaisong/Echography-Releases/releases/tag/v3.1.0-32) · [Latest release](https://github.com/natluenthaisong/Echography-Releases/releases/latest)

Requires **Apple silicon** and **macOS 14.2 or later**. Apple notarized both the app and the disk image.

[![Echography 3.1 records in Mini, replays Project Blue with Highlighter and compares three transcripts](media/demo-3.1.gif)](https://raw.githubusercontent.com/natluenthaisong/Echography-Releases/main/media/Echography-3.1-TH.mp4)

[Download the 30-second demo with sound · Thai · MP4](https://raw.githubusercontent.com/natluenthaisong/Echography-Releases/main/media/Echography-3.1-TH.mp4)

## Did they say Project Blue or Project Glue?

In this sample meeting, two models hear **Blue** and one hears **Glue**. Listen to the original passage before deciding which spelling to keep.

1. **Record both sides.** Choose **Mic + System** to keep your microphone and Mac audio on separate tracks. Toggle **Live Transcript** during recording. **Stop & Save** transcribes the entire recording, even when the preview was off.
2. **Replay a word.** Turn on **Highlighter** with ⌘L. Click a timed word to listen or correct it. You can save a recurring name in your local dictionary. Paxa word times are approximate.
3. **Compare the same passage.** Open **Transcript Actions → Cross-check**, choose your models and select **Differences only**. Click a timestamp to listen, then choose and edit a reading before saving.

Saving corrections keeps the previous transcript in History and clears generated text and the meeting checklist. If a comparison is read-only, transcribe again with Paxa to get editable timed passages.

## Pick a workspace

Switch from the toolbar or **View → Interface mode**.

| Mode | Use it to |
| --- | --- |
| **Mini** | Record, watch the timer, pause and bookmark from a floating panel. |
| **Simple** | Play a recording, read its transcript and review a summary. |
| **Advanced** | Format the transcript, translate into Thai and use recording presets. |

**Closing Mini leaves an active recording running.** Choose **Stop & Save** to finish.

## Work offline

**Paxa** comes with the app. Transcribe saved Thai and English audio without an account, an API key or a separate download. To compare results, add **Typhoon Edge** in Cross-check (a one-time download of about 133 MB), install **Whisper** in Settings, or do both. Once installed, all three models can compare passages offline on your Mac.

For local processing, leave automatic Codex review off and use an on-device transcription engine. Optional Codex review sends transcript text to OpenAI. Selecting OpenAI API transcription uploads audio.

For offline summaries, choose **Local extractive** in **Settings → Summary & Translation**. It selects key sentences from the transcript. **Auto** can send text to a configured cloud provider if local summarization fails.

## Useful shortcuts

| During the meeting | Default shortcut |
| --- | --- |
| Start, pause or resume | ⌃⌥⌘R |
| Bookmark a moment | ⌃⌥⌘B |
| Stop and save | ⌃⌥⌘S |

These shortcuts work across apps while Echography is running. Change them in **Settings → Shortcuts**. After the meeting, press ⇧⌘F in Echography to search across recordings.

## Install and update

1. Open the DMG, drag **Echography** into **Applications**, then launch it from that folder.
2. Grant access to the microphone or system audio when prompted. Try a short practice recording and check both meters before your meeting.
3. Already installed? Choose **Echography → Check for Updates…**. Manage automatic updates in **Settings → Updates**. Versions 1.2.1 and earlier need one manual installation to enable the updater.
