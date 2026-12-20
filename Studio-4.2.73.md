# Studio 4.2.73 · macOS release candidate

**Build 4.2.75, Apple Silicon.** The [frozen source preview](https://github.com/sev7enITA/AudioEnhancerMAX/releases/tag/v4.2.73-rc.1) accompanies the candidate. The signed installer is awaiting Apple notarization. Check [Downloads and platforms](Downloads-and-platforms) for the current Stable and store releases.

![Input and output selection on the Mac](https://www.fabriziodegni.com/AudioEnhancerMAX/img/releases/4.2.73/audio-devices.webp)

## Record and route audio

1. Open a project, choose **Record…**, and select an available input. **Enable Device Names** requests access when the device list is restricted by WebKit.
2. In **Audio Devices**, select **System default** or choose playback destinations for the same timeline and streamed mix. With macOS Audio MIDI Setup you can also configure a Multi-Output Device, then select that route where macOS exposes it.
3. Start recording and play the timeline if you need to listen while capturing. Studio saves the take on its own track at the recording start and records the edit in the project history.
4. If an explicit output becomes unavailable, playback stops and recording can continue. Switching away from Studio ends active capture. If importing a take fails, the Record controls offer a local download of the buffered take.

Native QA on an Apple M3 Max selected the built-in speakers and BlackHole 2ch and measured 4.073 s of loopback at 48 kHz. The measurement covered the virtual loopback leg. Streamed mix estimates with explicit routes leave hardware output latency unmeasured.

## Control the workspace and timeline

- Studio changes its AppKit toolbar as you move between Record, Edit, Mix and Export. Liquid Glass is available on compatible macOS versions.
- **File → New Project** or **⌘N** opens a blank project. **View → Reset View** restores layout and zoom without changing project history. **Edit → Reset Timeline** confirms a single undoable edit to clips, markers and subtitles.
- Studio provides numeric editing, marker notes and progressive Undo and Redo. Switch among the Timeline, Index and Analysis workspaces. Analysis records selection measurements against the project revision.
- Review CSV or JSON edits before applying them. Confirm the regional number and date formats for spreadsheet exchange. If a sheet belongs to an older revision, review conflicting values before applying edits. The edit audit records field-level activity.
- Academy is included in the app. Home offers Resume Studio, a Workflow Launcher and the forensic Evidence Desk. Project previews can be hidden.

[Visual guide](https://www.fabriziodegni.com/AudioEnhancerMAX/whats-new-4-2-73.html) · [Technical changelog](https://github.com/sev7enITA/AudioEnhancerMAX/blob/v4.2.73-rc.1/CHANGELOG.md) · [Experimental Labs assessment](Experimental-Labs-Assessment-2026-12-18)
