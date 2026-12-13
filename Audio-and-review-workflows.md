[See the workflow from import to export](https://github.com/sev7enITA/AudioEnhancerMAX#workflow), then follow the steps below for Review Desk, timed narration or Content Credentials.

## Studio subtitles and signed handoff

[Follow the 4.2.7 Project Studio workflow](Studio-4.2.7#from-a-cut-to-a-verifiable-handoff) to review cues beside the timeline, run preflight and export the subtitle file with its revision report.

## Choose the right player

Use **Signal** to listen to the original and the processed revision. Use **Studio** to hear the multitrack mix, view timecode and monitor stereo levels. Open **Review Desk** to compare two anonymized takes and prepare a delivery. Companion provides waveform selection and editing where supported.

[Player controls and version evidence](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/capabilities-and-versions.md#player-waveform-and-listening) · [Audio and evidence map](https://github.com/sev7enITA/AudioEnhancerMAX#audio-and-evidence-map)

## Review Desk

1. Import an SRT or WebVTT file and review timing, overlaps and readability flags.
2. Draft chapter headings or choose a range for a WAV and caption excerpt.
3. Audition both versions under anonymous A/B labels before recording a preference.
4. Export the JSON handoff with the selected evidence and its SHA-256 digest. WAV and SRT are separate files.

Studio and Review Desk have adaptive layouts for iPhone Duo, shown in the [simulator previews](https://www.fabriziodegni.com/AudioEnhancerMAX/companion.html).

## Timed Mac narration

Paste a table with tab-separated Time, Scene and Text columns into Text to Speech. Use one start-to-end range per scene. The exported WAV places each spoken line at the corresponding timestamp. The app identifies a line that would need more than twice the selected speed.

## Content Credentials

The Mac app verifies embedded C2PA Content Credentials locally. Inspect integrity and signer trust separately, compare the SHA-256 fingerprint, and export a JSON verification summary. [CAI Ecosystem Explorer](https://contentauthenticity.org/ecosystem-explorer) · [WAV samples and demonstration](https://www.fabriziodegni.com/AudioEnhancerMAX/cai-ecosystem.html)

[Feature guide](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/features.md) · [Music brief assistant](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/music-brief-assistant.md) · [Troubleshooting](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/faq.md)
