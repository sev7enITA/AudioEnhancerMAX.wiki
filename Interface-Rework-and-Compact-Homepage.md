# Interface rework and compact homepage

The Mac, iPhone, iPad and Android interface rework is available as Development source. The compact homepage is live on the official site. The [December Experimental Labs assessment](Experimental-Labs-Assessment-2026-12-18) records the preceding feature freeze and its governance evidence.

| Surface | Version and availability | What changed | Verified checks |
| --- | --- | --- | --- |
| Mac Direct | **4.2.60, build 4.2.61** · Development | Home brings Clean, Edit and Verify into view, with a clear import action, recent projects and an editable example. | Signed Development build, WAV import and drop, keyboard and reduced motion, and layout checks from 320 to 1440 px in Chromium and WebKit. [Source commit](https://github.com/sev7enITA/AudioEnhancerMAX/commit/8bc7cdf90a8612bdbec84151d05c310a9604f916) |
| iPhone and iPad Companion | **4.1.7, build 18** · Development | Files import, an iPad Studio layout, Dynamic Type and a Verify view that separates fingerprint, C2PA and signer trust results. | 49 core tests passed, with five fixture-dependent cases skipped. Two iPhone and one iPad simulator UI tests passed. [Source commit](https://github.com/sev7enITA/AudioEnhancerMAX/commit/e82a8c0e41834d3502c0a8787d48b1abcfc364d4) |
| Android Companion | **4.1.11, build 25** · Development | New Studio and Verify screens, layouts for narrow and wide displays, and a manual pairing code alongside QR. | Debug build and lint passed. 46 JVM tests passed, with two skipped. The emulator imported a synthetic WAV without starting playback. [Source commit](https://github.com/sev7enITA/AudioEnhancerMAX/commit/a2fa1804dd1f453d3ae17602bfa22c03e5554cc2) |
| Official homepage | Live | Product entry points remain visible while detailed material moves into three groups covering platforms and releases, guides and support, and governance and research. | Homepage height fell from 13,815 to 1,249 px at 1440 × 900 and from 24,006 to 1,573 px at 390 × 844. Live WebKit checks covered four viewport sizes. [Live homepage](https://www.fabriziodegni.com/AudioEnhancerMAX/) · [Source commit](https://github.com/sev7enITA/AudioEnhancerMAX/commit/b0cdbf0) |

Gemini 4 Carbon, shown as Gemini Carbon Medium in the reviewer interface, reviewed the Mac experience for the controlled Development pilot. GLM-5.3 High reviewed accessibility, permission prompts and visible status. Physical iOS and Android pairing with a Mac remains a pilot check.

The public Mac download is **4.2.7 Stable, build 4.2.8**. [Stable release](https://github.com/sev7enITA/AudioEnhancerMAX/releases/tag/v4.2.7) · [Frozen source tag](https://github.com/sev7enITA/AudioEnhancerMAX/tree/labs-freeze-2026-12-18)
