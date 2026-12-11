## Run from source

Start with Python and FFmpeg, then install the project dependencies and run the local FastAPI service on loopback. [Getting started](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/getting-started.md) · [Developer onboarding](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/developer-onboarding.md) · [API](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/api.md)

## Connect a standalone worker

The standalone Android worker offloads supported audio processing on a trusted LAN. Current source uses certificate-verified HTTPS for processing on port 8877 and UDP discovery. For a test or migration, use the worker and desktop instructions together and verify the certificate on the desktop before pairing. [Provisioning and migration](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/edge-computing.md)

## Data flow

Core processing runs locally. Choosing an optional worker sends audio chunks to that device, and selecting Edge Neural TTS sends the entered text to Microsoft. [Data flow and AI governance](https://github.com/sev7enITA/AudioEnhancerMAX/blob/main/docs/ai-governance.md)
