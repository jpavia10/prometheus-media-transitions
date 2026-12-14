# Integration candidate screenshots (Grok, 14 Dec 2026)

These are EMULATED screenshots: headless Chrome 157 with SwiftShader GL on the build box, with the viewports emulated. They are not from physical devices.

Each one was captured by `lab/transitions/test/integration.mjs` in jpavia10/prometheus-hub, on branch grok/transition-evidence-4vp. The run went through the real Hub navigation on the isolated candidate page `lab/integration/`: directory, then district, then exterior, then entrance, then a real Enter link. The frame is taken about 320 ms into the arrival on the real app page.
- `<viewport>-arrive-<id>.jpg` is mid-arrival over the app page.
- `<viewport>-return-<id>.jpg` is a return journey frame over the city as the Hub reloads.

All frames are original captures of this project's own pages, JPEG quality 82, at the native emulated viewport size with DPR 3 for the phones (the file is the browser's CSS-pixel screenshot). Nothing was upscaled. The SHA-256 of each file is in SHA256SUMS. The licence is the same as the repository.
