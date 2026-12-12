## Run from source

Start with Python and FFmpeg, then install the project dependencies and run the local FastAPI service on loopback. [Getting started](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/getting-started.md) · [Developer onboarding](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/developer-onboarding.md) · [API](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/api.md)

## Run a remote job on a paired Mac

Use a compatible direct Mac beta and pair on the same trusted Wi-Fi. Companion can send selected audio, follow a processing job and retrieve the audio and report. [Pairing and update channels](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/companion-remote-and-updates.md)

## Connect a standalone worker

The standalone Android worker offloads supported audio processing on a trusted LAN. Current source uses certificate-verified HTTPS for processing on port 8877 and UDP discovery. For a test or migration, use the worker and desktop instructions together and verify the certificate on the desktop before pairing. [Provisioning and migration](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/edge-computing.md)

## Data flow

Core processing runs locally. Choosing an optional worker sends audio chunks to that device. When you generate speech with an Edge Neural voice, AudioEnhancerMAX sends the text to be spoken and voice settings to Microsoft's online speech service, which returns synthesized audio. Kokoro runs locally where installed. [Data flow and AI governance](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/ai-governance.md)
