# Project Studio 4.2.7 Stable

The direct Mac release is **4.2.7, build 4.2.8**, for Apple Silicon and macOS 13 or later. [Notarized DMG and SHA-256](https://github.com/sev7enITA/AudioEnhancerMAX/releases/tag/v4.2.7) · [Official downloads](https://www.fabriziodegni.com/AudioEnhancerMAX/download.html#mac-direct-stable) · [Release history](https://github.com/sev7enITA/AudioEnhancerMAX/blob/v4.2.7/CHANGELOG.md)

## What changes in daily work

| In Studio or Finder | What you can do | Practical impact |
| --- | --- | --- |
| Subtitles beside the timeline | Generate cues locally with bundled Whisper, or import SRT and WebVTT. Review cue text and word timing next to the tracks. Open an affected cue or word and listen at the relevant point. Source-linked timings follow clip edits. | Review speech in context and spend less time realigning subtitle files after a cut. |
| Preflight and unified Export | Check the selected subtitle format for overlap, reading speed, media bounds, rounding, word-timing loss and cues awaiting review. Find audio, SRT, WebVTT, reports and portable projects in one panel. | Work from an actionable list. The report ties the result, format and revision to the SHA-256 of the exported file. |
| Previous results after edits | See which revision and format produced earlier findings. Rerun the check before downloading subtitles from a changed revision. | Make the age and scope of each check visible before handoff. |
| Reversible edits and context menus | Use persistent undo and redo. Open clip and cue actions with a secondary click or Shift+F10. Toggle contextual tips from **Panels → Contextual tips**. | Try corrections safely, keep the timeline in view and choose how much guidance appears. |
| Native Finder Quick Actions | In the direct Mac edition, use **Audio SHA-256** or **Inspect audio** from Finder. Inspect format, duration, sample rate and channels, with optional JSON copy. Both actions read the selected local file with the main app closed. | Inspect or fingerprint an asset before it enters the project, without altering the source. |
| File Identity and signer trust | Share the source and its signed activity register in a File Identity package. Studio verifies Ed25519 signatures offline and distinguishes trusted, unknown and changed keys. Inspect embedded C2PA credentials when available. | Reuse the same source with a common, inspectable history, and make trust decisions explicit at reimport. |
| Signed approvals | Approve exact media, subtitle and report bytes. Retain parent links, concurrent branches and the continuity of the work across intentional source replacements. | A reviewer can tell which revision was approved and inspect competing decisions before selecting an official revision. |

## From a cut to a verifiable handoff

```mermaid
flowchart LR
  A[Import media and generate or import subtitles] --> B[Cut the clip and review cues beside the timeline]
  B --> C[Run preflight for SRT or WebVTT]
  C --> D[Export the selected format and its report]
  D --> E[Sign the approved revision]
  E --> F[Share the package and verify it offline]
  C -->|Editing leaves previous findings visible| B
```

1. Add a recording to Project Studio. Generate captions locally, or import an existing SRT or WebVTT track.
2. Trim a clip. Open **Subtitles** and check the timing of the words retained after the cut. Use the context menu on a cue to listen or edit.
3. Open **Export** and run the subtitle check for the format you need. Open findings from the report, make corrections and rerun the check.
4. Save the subtitle file and its JSON report. Use SRT for cue intervals and WebVTT when the workflow needs representable word timings.
5. Approve the exact revision and share the File Identity package. On reimport, check the source checksum, signature and signer state. If the expected key differs, Studio blocks that import so the mismatch can be reviewed.

## Evidence and limits

- Offline checks on synthetic Italian and English speech verified word timings, alignment after a 0.4-second cut, and matching SHA-256 values for the exported SRT, WebVTT and WAV. Human review remains part of the workflow for wording, timing and readability.
- A valid signature ties the evidence to a signing key. Identity assurance for a person and certified time require separate evidence. The report records the local review outcome and file integrity.
- Pod synchronization remains a pilot. Two local processes exchanged signed incremental batches over mutual TLS and converged at 151 approvals after rotating the relay key. Portable ZIPs retain their 128-approval cap. Deployment on separate hosts remains to be qualified. [Pilot protocol and diagrams](Studio-4.2-Development)
- The public Mac App Store listing is on 4.1.18. Apple received 4.2.7, build 4.2.8, and reported it ready for internal testing. The 4.2.7 stable installer linked above is the direct Mac edition.

## In italiano

**La 4.2.7 stabile per Mac** porta la revisione dei sottotitoli accanto alla timeline. Puoi controllare testo e timestamp parola per parola, mantenere la sincronizzazione dopo i tagli e ritrovare gli esiti precedenti con revisione e formato. Un unico pannello riunisce audio, SRT, WebVTT, report e progetto portabile.

L'impatto di governance è concreto. Il report identifica il file esportato con SHA-256 e registra gli esiti del controllo. Il registro attività firmato accompagna il file e può essere verificato offline quando viene reimportato. Le approvazioni firmate conservano la storia delle revisioni, incluse le decisioni concorrenti.

Per il lavoro quotidiano ci sono undo e redo persistenti, menu contestuali per clip e cue, suggerimenti disattivabili e due azioni rapide nel Finder. Puoi ispezionare un audio o calcolarne l'impronta in sola lettura, con Studio chiuso. La sincronizzazione tra pod resta in fase pilota.

[Scarica la versione stabile e verifica il checksum](https://github.com/sev7enITA/AudioEnhancerMAX/releases/tag/v4.2.7)
