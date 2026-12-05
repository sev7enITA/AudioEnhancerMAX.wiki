# AudioEnhancerMAX

AudioEnhancerMAX is an open-source audio workstation for local cleanup, editing and review. The desktop app and Companion share the Review Desk for checking captions, creating chapters, cutting excerpts, comparing two versions and exporting a publishing handoff.

## Downloads and platform status

| Platform | Current channel |
| --- | --- |
| Apple Silicon Mac, macOS 13+ | [Mac App Store 4.1.18, build 4.1.22](https://apps.apple.com/app/audioenhancermax/id6791591803). Direct [4.1.17 BETA, build 4.1.21](https://github.com/sev7enITA/AudioEnhancerMAX/releases/tag/v4.1.17-beta.1), signed and notarized. [Stable direct download 3.9.0](https://github.com/sev7enITA/AudioEnhancerMAX/releases/tag/v3.9.0). |
| Android | [Companion 4.1.10 BETA, build 24](https://github.com/sev7enITA/AudioEnhancerMAX/releases/tag/v4.1.10-mobile-beta.1), signed APK. |
| iOS / iPadOS 17+ | [Companion 1.0 on the App Store](https://apps.apple.com/app/audioenhancermax-companion/id6839935301). Local audio editing, C2PA verification and Review Desk. |
| Linux | [Desktop feasibility](https://www.fabriziodegni.com/AudioEnhancerMAX/roadmap.html#linux-desktop). The proposed first target is CPU processing on Ubuntu LTS x86-64. |

Studio and Review Desk have adaptive layouts for iPhone Duo, shown in the [simulator previews](https://www.fabriziodegni.com/AudioEnhancerMAX/companion.html).

[Official downloads and checksums](https://www.fabriziodegni.com/AudioEnhancerMAX/download.html) · [SourceForge mirror](https://sourceforge.net/projects/audioenhancermax/files/) · [Companion setup](https://www.fabriziodegni.com/AudioEnhancerMAX/companion.html)

## App Store release notes

- Mac 4.1.18 includes local C2PA verification, multitrack Studio, Review Desk, timed narration and Music brief. [English](https://www.fabriziodegni.com/AudioEnhancerMAX/changelog-mac-app-store-4-1-18.html) · [Italiano](https://www.fabriziodegni.com/AudioEnhancerMAX/changelog-mac-app-store-4-1-18-it.html)
- Companion 1.0 includes waveform selection editing, on-device verification and caption, chapter and clip review. [English](https://www.fabriziodegni.com/AudioEnhancerMAX/changelog-companion-ios-1-0.html) · [Italiano](https://www.fabriziodegni.com/AudioEnhancerMAX/changelog-companion-ios-1-0-it.html)

## Review Desk workflow

1. Import an SRT or WebVTT file and review timing, overlaps and readability flags.
2. Draft chapter headings or choose a range for a WAV and caption excerpt.
3. Audition both versions under anonymous A/B labels before recording a preference.
4. Export the JSON handoff with the selected evidence and its SHA-256 digest. WAV and SRT are separate files.

[Documentation](https://github.com/sev7enITA/AudioEnhancerMAX/tree/main/docs) · [Roadmap](https://www.fabriziodegni.com/AudioEnhancerMAX/roadmap.html) · [Report an issue](https://github.com/sev7enITA/AudioEnhancerMAX/issues)

## Timed Mac narration

Paste a table with tab-separated Time, Scene and Text columns into Text to Speech. Use one start-to-end range per scene. The exported WAV places each spoken line at the corresponding timestamp. The app identifies a line that would need more than twice the selected speed.
